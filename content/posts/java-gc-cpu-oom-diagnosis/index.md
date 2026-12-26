---
title: "Java 线上排障与 GC 优化手册"
date: 2026-12-13T21:54:00+08:00
description: "GC 优化、CPU 过高、OOM、线程池、接口变慢与线上故障排查。"
categories:
  - Java
tags:
  - JVM
  - GC
  - OOM
  - 线程池
draft: false
---

结合你当前的 Java 支付项目，我整理了一份完整的线上排障手册，包含底层原理、Linux 命令、JVM 参数、排查流程以及实际项目中的代码案例。

**[查看完整 Java 线上排障与 GC 优化手册（约 1.1 万字）](#jvm-guide)**

项目多个模块使用 Java 8 编译，所以下面以 JDK 8 为主，兼顾 JDK 17。具体生产环境使用的收集器和 JVM 参数需要以运行实例为准。

## 一、线上排障的整体思路

遇到线上问题，首先要建立一套系统性的排查思维。

```text
                线上告警
                   │
          确认影响范围、近期变更
                   │
          限流、降级、回滚、摘流
                   │
              收集现场信息
                   │
     ┌─────────────┼─────────────┐
     ↓             ↓             ↓
   CPU异常       内存异常       响应缓慢
     │             │             │
   热点线程       GC情况        线程阻塞
   死循环         内存泄漏       数据库
   频繁GC         堆外内存       连接池
   线程竞争       大对象         外部依赖
     │             │             │
     └─────────────┼─────────────┘
                   ↓
              定位根因
                   ↓
           修复、压测、灰度验证
                   ↓
              监控与复盘
```

### 常见现象与排查方向

| 线上现象 | 优先怀疑 | 排查工具 |
|---|---|---|
| CPU 持续 100% | 死循环、计算密集、频繁 GC | top、jstack、Arthas |
| 内存持续上涨 | 内存泄漏、缓存、任务积压 | jstat、MAT |
| Full GC 频繁 | 老年代不足、对象无法释放 | GC 日志、jstat |
| CPU 不高但接口很慢 | 锁竞争、数据库、远程调用 | jstack、链路追踪 |
| 服务突然重启 | JVM OOM、容器 OOMKilled | 应用日志、系统日志 |
| 线程数量持续增加 | 线程池失控、任务阻塞 | ps、jstack |
| 数据库连接池耗尽 | 慢 SQL、长事务、连接泄漏 | 数据库监控、线程栈 |
| MQ 消息积压 | 消费速度不足、下游异常 | MQ 监控、线程池指标 |
| 堆内存正常但进程内存很高 | 堆外内存、线程栈、JNI | NMT、pmap |
| 接口周期性卡顿 | GC 停顿、定时任务 | GC 日志、监控 |

---

## 二、CPU 过高如何排查

这是 Java 线上排障中最经典的问题之一。

### 1. 排查步骤

#### 第一步：找到 CPU 占用最高的进程

```bash
top
```

假设发现 Java 进程 PID 为 `12345`。

#### 第二步：找到消耗 CPU 的线程

```bash
top -H -p 12345
```

假设发现线程 ID 为 `3456`，持续占用大量 CPU。

#### 第三步：将线程 ID 转成十六进制

```bash
printf "%x\n" 3456
```

输出：

```text
d80
```

#### 第四步：查看 Java 线程堆栈

```bash
jstack -l 12345 | grep -i -A 30 0xd80
```

假设得到以下示例结果：

```java
"pool-1-thread-3" nid=0xd80 runnable

java.lang.Thread.State: RUNNABLE

at OrderService.calculate(OrderService.java:128)
at OrderService.process(OrderService.java:85)
```

这样就定位到了具体方法和代码行。

建议间隔 3 秒采集 3～5 次线程栈，判断是否持续执行相同代码。

### 2. 为什么这样能定位？

在 Linux HotSpot 的普通平台线程模型下，Java 线程与操作系统原生线程存在对应关系。

```text
Java Thread
     ↓
JVM Native Thread
     ↓
Linux Thread
     ↓
CPU 调度执行
```

`top` 展示操作系统线程 ID，`jstack` 中的 `nid` 是对应的原生线程 ID，通常以十六进制展示。

因此可以将操作系统的 CPU 消耗定位到 Java 方法。

### 3. 常见根因

| 根因 | 原理 | 优化方案 |
|---|---|---|
| 死循环 | 线程持续执行指令 | 修复退出条件 |
| 无限重试 | 失败后立即重复执行 | 限制次数、退避重试 |
| 正则表达式回溯 | 特定输入导致大量重复匹配 | 优化正则、限制输入 |
| 频繁 GC | 回收线程大量消耗 CPU | 排查对象分配和存活 |
| 线程过多 | 上下文切换成本增加 | 控制线程池规模 |
| 大量 JSON 转换 | 重复序列化产生计算和分配开销 | 减少转换和数据量 |
| 自旋锁竞争 | 获取锁失败后持续循环 | 降低竞争、调整同步策略 |

#### 特别注意

如果高 CPU 线程是以下类型：

```text
GC Thread
G1 Conc
Concurrent Mark-Sweep GC Thread
```

就需要继续排查 GC。

CPU 高可能只是内存问题表现出来的症状。

---

## 三、GC 优化与底层原理

### 1. JVM 为什么需要 GC？

Java 对象主要分配在堆内存中。

以传统分代收集器为例：

```text
                  JVM Heap
                     │
        ┌────────────┴────────────┐
        ↓                         ↓
      新生代                     老年代
        │                         │
   ┌────┼────┐               长期存活对象
   ↓    ↓    ↓               部分大对象
 Eden  S0   S1
```

对象的一般生命周期：

```text
创建对象
   ↓
Eden 区分配
   ↓
Eden 空间不足
   ↓
Young GC
   ↓
存活对象进入 Survivor
   ↓
经过多次垃圾回收
   ↓
满足晋升条件
   ↓
进入老年代
```

实际晋升还受到 Survivor 空间、动态年龄判断和收集器实现的影响。

### 2. JVM 如何判断一个对象可以回收？

主要采用可达性分析算法。

从 GC Roots 开始搜索引用关系。

常见 GC Roots 包括：

- 线程栈中引用的对象。
- 活跃类的静态字段关联对象。
- JNI 引用的对象。
- JVM 内部持有的对象。

```text
GC Roots
   │
   ├── Object A
   │      └── Object B
   │
   └── Object C

Object D ── Object E
```

假设 D、E 与 GC Roots 不存在可达路径，即使它们相互引用，也可以被回收。

**这也是理解 Java 内存泄漏的关键。业务已经不需要某个对象，但仍存在有效的强引用链，GC 就无法释放它。**

### 3. 什么是 STW？

STW 即 Stop The World。

GC 的某些阶段需要暂停应用线程，以保证对象引用关系的正确性。

例如：

```text
正常请求   ████████████████████
GC暂停                         ░░░░░░░
恢复执行                              █████████
```

假设系统每秒收到 2000 个请求，一次 GC 暂停 200ms。

暂停期间可能新增：

```text
2000 × 0.2 = 400 个等待请求
```

如果恢复后系统每秒只能处理 2200 个请求，那么每秒只能额外消化 200 个积压请求，需要约 2 秒才能恢复。

这就是为什么一次 200ms 的 GC 可能造成数秒的业务延迟。

### 4. 如何查看 GC 情况？

```bash
jstat -gcutil 12345 1000 10
```

每秒采样一次，连续采样 10 次。

示例输出：

```text
 S0   S1    E      O      M     YGC   YGCT  FGC  FGCT
 0   65.2  83.1   95.2   90.1  1200  24.5  35   18.2
```

| 字段 | 含义 |
|---|---|
| S0、S1 | Survivor 使用率 |
| E | Eden 使用率 |
| O | 老年代使用率 |
| M | 元空间当前容量使用率 |
| YGC | Young GC 累计次数 |
| YGCT | Young GC 累计耗时，秒 |
| FGC | Full GC 累计次数 |
| FGCT | Full GC 累计耗时，秒 |

需要关注连续采样的变化量，结合 GC 日志确认具体回收类型和原因。

### 5. 如何判断 GC 是否存在问题？

#### 情况一：Young GC 频繁，但回收效果很好

```text
内存
 ↑
 │    /\    /\    /\    /\
 │   /  \  /  \  /  \  /  \
 │__/    \/    \/    \/    \__
 └────────────────────────────→ 时间
```

可能原因：

- 短生命周期对象创建过多。
- 新生代相对较小。
- 大量 JSON 序列化。
- 批量查询数据过多。

优化方向：

- 减少临时对象创建。
- 分页查询。
- 流式处理。
- 根据收集器和压测结果调整年轻代。

如果停顿和 CPU 成本都很低，业务指标正常，也可以保持现状。

#### 情况二：老年代回收后占用持续上升

```text
内存
 ↑
 │                      /\
 │                /\   /  \__
 │          /\   /  \_/
 │    /\   /  \_/
 │___/  \_/
 └────────────────────────────→ 时间
```

高度怀疑：

- 内存泄漏。
- 无限增长的缓存。
- ThreadLocal 未释放。
- MQ 消息堆积。
- 线程池任务积压。
- 静态集合持有大量对象。

此时应该分析 Heap Dump，找到对象持有关系。

#### 情况三：Full GC 后内存仍然很高

例如：

```text
Full GC 前：3900MB
Full GC 后：3800MB
最大堆内存：4096MB
```

说明大量对象仍然存活，或者堆容量无法满足当前业务需求。

需要进一步判断这些对象是否应该继续存活。

单纯增加堆内存可能只会延迟下一次 OOM。

---

## 四、GC 参数如何优化

### 1. 常用 JVM 参数

| 参数 | 作用 |
|---|---|
| `-Xms` | 初始堆大小 |
| `-Xmx` | 最大堆大小 |
| `-Xmn` | 新生代大小，传统分代收集器常用 |
| `-Xss` | 单个线程栈大小 |
| `-XX:MaxMetaspaceSize` | 元空间上限 |
| `-XX:MaxDirectMemorySize` | NIO 直接内存额度 |
| `-XX:SurvivorRatio` | Eden 与单个 Survivor 的比例 |
| `-XX:MaxTenuringThreshold` | 最大晋升年龄阈值 |
| `-XX:MaxGCPauseMillis` | GC 暂停时间目标 |
| `-XX:+UseG1GC` | 使用 G1 收集器 |

### 2. 常见垃圾收集器区别

| 收集器 | 核心原理 | 特点 |
|---|---|---|
| Serial | 单线程回收 | 资源需求小 |
| Parallel | 多线程并行回收 | 注重吞吐量 |
| CMS | 并发标记清除 | 降低部分停顿，存在碎片问题 |
| G1 | Region 分区、并发标记、复制整理 | 兼顾吞吐和暂停目标 |
| ZGC | 大量阶段并发执行 | 适合较新 JDK 的低延迟场景 |

### 3. G1 为什么可以控制停顿时间？

G1 将堆划分为多个 Region。

```text
┌─────┬─────┬─────┬─────┐
│ Eden│ Old │ Free│ Eden│
├─────┼─────┼─────┼─────┤
│ Old │ Old │  S  │ Free│
├─────┼─────┼─────┼─────┤
│ Free│ Eden│ Old │ Old │
└─────┴─────┴─────┴─────┘
```

G1 根据历史回收耗时、存活对象数量、可回收空间等信息预测回收成本。

在 Mixed GC 中，会选择年轻代以及部分具有回收价值的老年代 Region。

```bash
-XX:+UseG1GC
-XX:MaxGCPauseMillis=200
```

这里的 200ms 是暂停时间目标，JVM 无法保证每次都能达到。

### 4. 生产环境建议提前开启的参数

JDK 8 示例：

```bash
-XX:+HeapDumpOnOutOfMemoryError
-XX:HeapDumpPath=/secure/diag/

-Xloggc:/secure/diag/gc-%t.log
-XX:+PrintGCDetails
-XX:+PrintGCDateStamps
-XX:+PrintGCApplicationStoppedTime

-XX:+UseGCLogFileRotation
-XX:NumberOfGCLogFiles=5
-XX:GCLogFileSize=20M
```

目录需要提前创建，保证权限、磁盘容量和持久化。

**GC 优化的优先顺序建议如下。**

1. 优化业务代码中的对象创建。
2. 解决内存泄漏和任务积压。
3. 控制批处理规模与并发量。
4. 根据存活对象和峰值计算内存容量。
5. 选择合适的垃圾收集器。
6. 调整 JVM 参数并压测验证。

---

## 五、OOM 如何排查

OOM 有多种类型，不能看到 OOM 就直接增加 `-Xmx`。

### 1. 常见 OOM 类型

| 异常信息 | 根本原因 | 排查方向 |
|---|---|---|
| Java heap space | Java 堆分配失败 | 大对象、泄漏、缓存 |
| GC overhead limit exceeded | GC 耗时过高且回收很少 | 存活对象过多 |
| Metaspace | 类元数据空间不足 | 动态代理、类加载器泄漏 |
| Direct buffer memory | 直接内存不足 | Netty、NIO |
| Unable to create new native thread | 无法创建原生线程 | 线程过多、系统限制 |
| Requested array size exceeds VM limit | 数组长度超过 JVM 限制 | 超大数组、长度计算错误 |
| OOMKilled | 容器或系统内存压力 | 容器限制、进程整体内存 |

### 2. 堆内存 OOM 排查流程

```text
发现 OOM
   ↓
确认具体异常类型
   ↓
检查 GC 日志
   ↓
获取 Heap Dump
   ↓
使用 MAT 分析
   ↓
寻找内存占用最大的持有者
   ↓
分析 GC Roots 引用链
   ↓
定位对应业务代码
```

手动生成堆转储：

```bash
jcmd 12345 GC.heap_dump /secure/diag/heap.hprof
```

**注意，Heap Dump 可能造成较长的 STW，并触发 Full GC 和大量磁盘写入。生产环境优先摘流后采集，已有 OOM 自动转储时优先使用已有文件。**

### 3. MAT 重点看什么？

| 功能 | 作用 |
|---|---|
| Histogram | 查看对象数量及自身内存占用 |
| Dominator Tree | 找到支配大量内存的对象 |
| Leak Suspects | 自动分析疑似泄漏点 |
| Path to GC Roots | 找到对象无法释放的引用链 |
| Retained Heap | 判断对象间接保留了多少内存 |

例如定位到：

```text
GC Roots
   ↓
ThreadPoolExecutor
   ↓
BlockingQueue
   ↓
Runnable × 100000
   ↓
OrderDTO
   ↓
byte[]
```

这说明大量内存可能被线程池等待执行的任务持有。

真正应该继续排查的是任务为什么积压。

### 4. ThreadLocal 为什么会导致内存泄漏？

```java
private static final ThreadLocal<User> USER =
        new ThreadLocal<>();
```

引用关系如下：

```text
Thread
  ↓
ThreadLocalMap
  ↓
Entry
  ├── weak reference → ThreadLocal
  └── strong reference → User
```

ThreadLocalMap 中的 Key 是弱引用，但 Value 仍然是强引用。

如果线程池中的线程长期存活，且没有及时清理，Value 就可能长期占用内存。

正确使用方式：

```java
try {
    USER.set(user);
    executeBusiness();
} finally {
    USER.remove();
}
```

### 5. 为什么堆内存正常，容器还是 OOM？

因为 JVM 进程的内存组成远比 Java 堆复杂。

```text
JVM 进程内存
├── Java Heap
├── Metaspace
├── Direct Memory
├── Thread Stack
├── Code Cache
├── GC 辅助结构
├── JNI / Native Memory
└── 其他原生内存
```

假设容器限制为 4GB，同时设置：

```bash
-Xmx4g
```

一旦堆实际使用接近上限，再叠加其他内存开销，就可能触发容器 OOMKilled。

可以提前开启 NMT：

```bash
-XX:NativeMemoryTracking=summary
```

查看 JVM 原生内存：

```bash
jcmd 12345 VM.native_memory summary
```

建立基准：

```bash
jcmd 12345 VM.native_memory baseline
```

一段时间后对比：

```bash
jcmd 12345 VM.native_memory summary.diff
```

NMT 无法完整覆盖第三方原生库的全部内存分配，需要结合操作系统指标分析。

---

## 六、CPU 不高，但是接口特别慢

这种问题在微服务系统中非常常见。

### 1. 查看线程状态

```bash
jstack -l 12345
```

| 线程状态 | 含义 | 常见原因 |
|---|---|---|
| RUNNABLE | 可运行或正在执行，也可能处于原生调用 | 计算、部分网络 I/O |
| BLOCKED | 等待进入 synchronized 区域 | 锁竞争 |
| WAITING | 无限期等待 | Future.get、线程池等待、锁 |
| TIMED_WAITING | 有时间限制的等待 | sleep、超时等待 |
| TERMINATED | 已结束 | 线程执行完毕 |

### 2. 常见线程栈对应的问题

| 线程栈关键字 | 可能原因 |
|---|---|
| `SocketInputStream.socketRead0` | 等待网络响应 |
| `HikariPool.getConnection` | 等待数据库连接 |
| `FutureTask.get` | 等待异步任务 |
| `ReentrantLock.lock` | 锁竞争 |
| `CountDownLatch.await` | 等待其他线程完成 |
| `LinkedBlockingQueue.take` | 可能是正常空闲线程 |
| `waiting to lock` | 等待 synchronized 锁 |

重点关注大量业务线程持续停留在同一调用位置的情况。

### 3. 数据库连接池为什么会耗尽？

假设：

- QPS 为 500。
- 每个请求占用数据库连接 20ms。

根据 Little 定律，平均需要的连接数约为：

```text
500 × 0.02 = 10
```

如果慢 SQL 导致连接占用时间变为 500ms：

```text
500 × 0.5 = 250
```

原本 30 个连接足够，现在就会出现严重排队。

```text
慢 SQL
   ↓
连接持有时间增加
   ↓
连接池耗尽
   ↓
Tomcat 工作线程等待
   ↓
接口超时
   ↓
上游重试
   ↓
系统雪崩
```

这种情况下，盲目扩大数据库连接池可能进一步压垮数据库。

---

## 七、结合你当前支付项目的实际案例

我检查了你项目中的订单消费者代码。

查看 RabbitMqApiComsumer.java 第 27 行

其中存在如下线程池：

```java
new ThreadPoolExecutor(
    10,
    Runtime.getRuntime().availableProcessors() + 10,
    5,
    TimeUnit.SECONDS,
    new ArrayBlockingQueue<>(10000),
    Executors.defaultThreadFactory(),
    new ThreadPoolExecutor.DiscardOldestPolicy()
);
```

这个案例可以同时串联线程池、GC、OOM、MQ 消息可靠性四类问题。

### 1. 线程池执行原理

```text
提交任务
   ↓
核心线程是否已满？
   ├── 否 → 创建核心线程
   ↓ 是
等待队列是否已满？
   ├── 否 → 放入队列
   ↓ 是
是否达到最大线程数？
   ├── 否 → 创建非核心线程
   ↓ 是
执行拒绝策略
```

这里队列容量是 10000。

核心线程达到 10 个后，任务会优先进入队列，直到队列满了才会继续扩充线程。

### 2. 下游变慢如何引起内存上涨？

假设下游接口出现异常。

| 指标 | 正常情况 | 异常情况 |
|---|---:|---:|
| 核心线程 | 10 | 10 |
| 单次执行耗时 | 50ms | 500ms |
| 理论处理能力 | 200/s | 20/s |
| 消息提交速度 | 150/s | 150/s |
| 每秒积压 | 0 | 130 |

那么队列填满大约需要：

```text
10000 ÷ 130 ≈ 77 秒
```

如果每个任务独占保留 32KiB 内存：

```text
10000 × 32KiB ≈ 312.5MiB
```

可能出现以下连锁反应。

```text
下游接口变慢
      ↓
线程池处理能力下降
      ↓
大量 Runnable 积压
      ↓
对象被队列强引用
      ↓
Young GC 后仍然存活
      ↓
逐渐晋升老年代
      ↓
老年代压力增加
      ↓
Full GC 增多
      ↓
CPU 升高、接口超时
      ↓
内存不足时发生 OOM
```

这就是典型的业务性能问题逐渐演变成 JVM 问题。

### 3. 还有一个消息可靠性风险

该消费者使用：

```java
new ThreadPoolExecutor.DiscardOldestPolicy()
```

并且在异步提交任务之后，于 `finally` 中执行：

```java
channel.basicAck(
    message.getMessageProperties().getDeliveryTag(),
    false
);
```

这意味着：

- 消息提交线程池后，业务可能还没有执行完成就已经 ACK。
- 线程池饱和后，拒绝策略可能丢弃队列中最早的等待任务。
- 服务意外退出时，尚未执行的本地任务可能丢失。
- RabbitMQ 中看不到积压，业务实际上却可能没有处理完成。

对于支付系统，建议重点检查：

- 消费成功或者可靠持久化交接后再 ACK。
- 消费并发和 prefetch 控制。
- 业务幂等。
- 有限重试和死信队列。
- 线程池拒绝告警。
- 订单对账与补偿机制。

以上是根据现有源码推演出来的风险，示例数字为假设数据，尚未通过实际生产监控确认存在这些故障。

---

## 八、常用线上排障工具速查表

| 工具 | 用途 |
|---|---|
| `top` | 查看 CPU、内存 |
| `top -H` | 查看线程 CPU |
| `jps` | 查看 Java 进程 |
| `jstack` | 查看线程堆栈、死锁 |
| `jstat` | 查看 GC 统计 |
| `jmap` | 查看对象分布、导出堆 |
| `jcmd` | JVM 综合诊断 |
| `vmstat` | CPU 调度、内存、上下文切换 |
| `iostat` | 磁盘 I/O |
| `pidstat` | 进程及线程资源消耗 |
| `Arthas` | 在线方法和线程诊断 |
| `MAT` | 内存泄漏分析 |
| `JFR` | JVM 性能事件采集 |
| `async-profiler` | CPU、分配、锁等性能采样 |
| `SkyWalking` | 分布式调用链分析 |
| `Prometheus + Grafana` | 指标监控、趋势分析 |

---

## 九、面试时如何回答线上排障问题

如果面试官问你：

**“线上服务突然 CPU 飙高、频繁 Full GC，你是怎么处理的？”**

可以按照下面的逻辑回答。

> 首先我会通过监控确认故障影响范围、发生时间、QPS、接口响应时间、错误率以及近期发布情况。
>
> 如果已经影响核心交易，我会优先通过限流、降级、摘除异常实例或者回滚进行止损，同时保留必要的故障现场。
>
> 接着使用 top 和 top -H 定位 CPU 消耗较高的进程和线程，将线程 ID 转换为十六进制，通过 jstack 定位具体方法，并多次采样确认热点。
>
> 如果发现 CPU 主要被 GC 线程占用，就通过 jstat 和 GC 日志查看垃圾回收频率、耗时、老年代使用情况以及回收前后的内存变化。
>
> 如果老年代在多次有效回收后占用仍持续上涨，我会进一步使用 MAT 分析 Heap Dump，通过 Dominator Tree 和 GC Roots 引用链定位长期持有对象的业务代码，重点检查缓存、线程池队列、ThreadLocal 和批量查询。
>
> 找到根因后进行代码优化或者 JVM 参数调整，通过压测和灰度发布，对比优化前后的 CPU、GC 停顿、请求 P99、吞吐量和内存变化，最终验证问题是否解决。

---

**最后记住四条最核心的排障逻辑：**

- **CPU 高，查谁在执行。**
- **内存高，查谁在持有。**
- **接口慢，查谁在等待。**
- **GC 频繁，查谁在创建对象，以及为什么对象无法释放。**

---

## Java 线上排障手册 {#jvm-guide}

适用于 Linux 上的 HotSpot，优先覆盖 JDK 8，补充 JDK 9+ 的日志与 JDK 11+ 的 JFR。项目订单和支付模块按 Java 8 编译。运行版本、收集器、容器限额以故障实例为准。下文数字为教学示例，未对生产环境做采集。

### 1　接警后先做什么

**先判断用户影响，保障核心交易，再决定取证成本。** 记录第一条异常的时间、时区、实例、发布版本、变更、成功率、吞吐、P99、超时率。把异常实例与同版本健康实例对比，再与自身正常时段对比。关注实际完成量，超时或被拒的请求有时不会进入延迟统计。

| 现场现象 | 第一份证据 | 如何决定下一步 |
| --- | --- | --- |
| CPU 高 | 进程、线程 CPU 增量，容器限流计数，GC 时间线 | 业务热点查方法，GC 热点查分配与存活，系统态高查 I/O 与调度 |
| 延迟高、CPU 低 | 同时段多份线程栈，连接池等待，调用链 | 区分锁、连接、网络、数据库和定时停顿 |
| 堆呈锯齿状 | GC 类型、回收后占用、暂停分位数 | 谷底稳定且业务正常常属正常现象，谷底持续抬升查持有者 |
| RSS 增长但堆稳定 | 线程数、直接内存、NMT、内存映射 | 区分堆已提交页、原生分配、文件映射 |
| 进程消失、Pod 重启 | 上次退出原因、前一实例日志、内核或 cgroup 事件 | 区分 Java OOM、内核杀进程、探针或人工终止 |
| MQ 积压或订单状态落后 | 发布、投递、确认、业务成功四组速率，本地队列、重试 | 区分消息还在 Broker、进入本地等待、已确认但未处理 |

**止损选择**。仅新版本异常就评估回滚，单实例异常且其余容量够就摘流保留现场。全局过载优先限流非核心请求、暂停大批量任务、降低重试和消费者并发。下游有余量时才扩上游。支付超时先查单和对账，按业务幂等键补偿，避免重复扣款。严重故障不要为了等大文件写完而推迟恢复。

#### 低开销起步

使用与 JVM 相同的系统用户，在相同 PID 命名空间中执行。选对进程，优先用匹配版本的 JDK 工具。容器缺少工具或禁用 Attach 时，先查现有监控、日志和平台诊断。以下为分步示例。

```bash
date -Is
jcmd -l
PID=12345                 # 改成目标 Java 进程号
jcmd "$PID" VM.version
jcmd "$PID" VM.flags
ps -p "$PID" -o pid,etime,nlwp,pcpu,rss,vsz,comm
vmstat 1 6
jstat -gcutil "$PID" 1000 10
```

看 vmstat 后续采样，首行通常是开机以来平均值。r 是可运行任务数，b 是不可中断睡眠任务数，us、sy、wa 分别提示用户态、内核态和 I/O 等待。宿主机指标不能直接代表容器额度。VSZ 是虚拟地址空间，RSS 是驻留物理内存，二者都不同于 Java 堆使用量。

**现场保护**。线程栈也有开销，数千线程时控制频次。直方图、堆转储和主动 GC 可能引发长暂停，避免同时在多台繁忙实例执行。日志、栈、JFR、HPROF 可能包含支付信息、凭据或个人数据，存放在受限目录，限制转发并按期清理。

### 2　CPU 过载怎样查到具体方法

先看进程，再找线程，最后定位反复执行的调用路径。Linux top 常见模式下 100% 约为占满一颗逻辑核。2 核额度下进程 180% 已接近上限。监控如果按配额归一化，读数又不同。负载均值也包括不可中断睡眠的任务。

```bash
top -H -p "$PID"                 # 查看多次刷新，记录高 CPU 的十进制 TID，按 q 退出
pidstat -t -u -p "$PID" 1 5     # 安装了 sysstat 时可定时采样
TID=3456
printf 'nid=0x%x\n' "$TID"      # 3456 -> 0xd80
umask 077
DIR=$(mktemp -d)
echo "$DIR"
for n in 1 2 3; do
  date -Is
  jcmd "$PID" Thread.print -l > "$DIR/threads-$n.txt"
  sleep 3
done
grep -i -A 25 "nid=$(printf '0x%x' "$TID") " "$DIR"/threads-*.txt
```

可用 `jstack -l "$PID"` 代替 Thread.print。HotSpot 平台线程的 nid 对应操作系统线程号，tid 字段含义不同。线程可能已经退出，注意十六进制前导零和 PID 命名空间。某些 VM 或 GC 工作线程没有普通 Java 调用栈。

| 采样结果 | 推断和验证 |
| --- | --- |
| 同一高 CPU 线程多次停在同一业务循环 | 检查退出条件、分页游标是否推进、异常重试有没有上限。用 CPU 采样确认累计占比，避免把一次快照当根因 |
| 多个业务线程都在正则、JSON、压缩、加密或日志格式化 | 按请求类型、输入大小和版本划分，计算每笔成功请求的 CPU 时间。排查异常输入与重复计算 |
| GC 工作线程占用高 | 对齐回收频率、并发标记周期、分配速率、回收后占用。并发 GC 可以消耗 CPU 而暂停很短 |
| 编译线程占用高 | 结合刚发布、冷启动、动态生成类及持续时间，区分预热与持续编译 |
| 系统态高，线程切换多 | 用 pidstat -w -t 和 vmstat 看切换，查线程膨胀、高频小 I/O、日志写入，必要时看系统采样 |
| 宿主机空闲但容器变慢 | 查 cpu.max、cpu.stat 中 nr_throttled 和 throttled_usec 的区间增量，与请求延迟对齐 |

**RUNNABLE 只描述 JVM 状态。** 线程可能正在 native socketRead 中等数据。反过来，很多短任务轮流消耗 CPU，单个线程可能并不突出。此时用按 CPU 时间采样的火焰图看聚合热点。墙钟时间采样更适合追踪等待，二者不要混读。

JDK 11+ 可在允许采样且有余量的单实例上短时使用 JFR。先检查命令支持和目标 JVM 可写的受限目录。JDK 8 需核实发行版、更新版本和使用条件。

```bash
jcmd "$PID" help JFR.start
jcmd "$PID" JFR.start name=incident settings=profile duration=60s filename="$DIR/cpu.jfr"
```

录制结束后用 JDK Mission Control 查看方法采样、对象分配、锁等待、Socket I/O 与 GC 事件。事件是否可见取决于录制配置。方法采样看谁在执行，分配采样看谁在创建，堆转储看谁在长期持有。

### 3　GC 为什么会拖慢接口

GC 从线程栈、静态字段关联的对象、JNI 引用等根出发分析可达性。业务已经用完、仍被长期强引用的对象不会被回收。分代回收利用多数对象寿命很短的特点。年轻代回收时复制存活对象，一部分留在 Survivor，一部分晋升到老年代。存活对象越多、跨代引用越复杂，扫描与复制成本通常越高。

**STW** 指应用线程被暂停。请求仍可能从上游到达。若每秒到达 2,000 个请求，暂停 200 ms，约有 400 个新请求需要等待。恢复后每秒能处理 2,200 个，扣去新增负载只剩 200 个的余量，理想情况下还需约 2 秒才能清空积压。由此可以解释一次短暂停顿为何引发更长的超时和重试。

#### 如何读数据

- `jstat -gcutil` 中 E、O、M 通常是 Eden、老年代、元空间相对于当前容量的使用百分比，M 高不等于已达上限。用 `jstat -gc "$PID" 1000 10` 看容量与已用量，用 GC 日志确认实际事件。
- YGC、FGC 是累计次数，YGCT、FGCT 为对应累计耗时，单位秒。按同一进程两次读数做差。60 秒内 YGC 增加 120、YGCT 增加 2.4 秒，则每秒约 2 次，平均每次 20 ms，计数器对应时间占窗口 4%。**无法据此推断 P99 暂停或 GC 的 CPU 占比。**
- 看 GC 日志中的原因、回收前后绝对值、阶段和停顿时间。不同收集器的计数口径有差异，CMS 并发阶段、G1 Mixed 与 Full 要按日志区分。用同负载、同回收阶段的谷底比较存活量。Young GC 后的老年代仍可能包含尚未回收的垃圾。
- 对齐交易 P99 和停顿时间。若延迟明显长于 GC，查排队放大、到达安全点耗时、CPU 限流、数据库和下游。GC 频率本身没有通用合格线。

#### 从证据选择优化动作

| 证据 | 原理与下一步 |
| --- | --- |
| Young GC 频繁，回收后低且稳定 | 短命对象多或年轻代相对小。查每请求分配字节，针对大查询、重复序列化、日志拼接做分页、流式处理。业务指标正常时可不调 |
| Young GC 暂停长，晋升快 | 请求积压使对象跨过多次回收。查复制、根扫描、Survivor 年龄分布、下游耗时。先控制并发和对象存活时间 |
| 老年代回收后下降明显但很快又满 | 查突发批处理、晋升、大对象、堆余量和触发原因。若日志明确显示 System.gc()，再定位显式调用方 |
| 多次老年代有效回收后谷底持续升高 | 查缓存、任务队列、ThreadLocal、监听器和类加载器。降低流量后看能否消退，再用引用链判断 |
| CMS 出现 concurrent mode failure 或 promotion failed | 并发回收赶不上分配，或晋升遇到空间不足、碎片。区分总量、连续空间、CPU 余量，再评估提前启动回收 |
| G1 出现大量 Humongous、to-space exhausted 或 Full GC | 大对象可能需要连续 Region，疏散还需要空闲 Region。查大数组、并发标记启动时机和可用空间，优先分块、降低峰值 |

#### 参数如何取舍

- **Parallel GC** 偏重吞吐，年轻代和老年代主要回收阶段会暂停应用。**CMS** 并发标记、清扫老年代，初始标记与重新标记仍会暂停，通常不做常规压缩，有碎片风险。CMS 在 JDK 14 已移除。
- **G1** 按 Region 组织堆，在并发标记后通过 Mixed GC 回收年轻代和部分老年代区域。Mixed GC 不等于 Full GC。JDK 8 和较新版本的 G1 行为有差异，注意实际更新版本。
- `-Xmx` 按高峰存活量、分配突发和回收余量估算，同时给非堆与系统开销留空间。`-Xms` 与最大堆设成相同可减少堆伸缩，需验证内存预算。泄漏会耗尽加大的堆。
- 传统分代收集器调大年轻代可能降低频率，同时可能拉长单次停顿、挤压老年代。G1 通常先保留自适应年轻代，不随意固定 `-Xmn`。G1 的 `-XX:MaxGCPauseMillis` 是软目标，压得过低可能增加回收频率和 CPU 成本。
- 若日志证实并发标记来不及完成，再评估提前启动或增加回收余量。现代 G1 可能自适应计算 IHOP。不要照搬其他版本的触发阈值、GC 线程数或 Region 大小。

### 4　OOM 与容器重启

第一步保留完整错误后缀、首个异常栈、发生前的日志和上次退出状态。报错栈经常只代表最后一次申请内存失败的位置。查长期持有者时要看对象引用关系。

| 报错或现象 | 耗尽的资源 | 核实与处理 |
| --- | --- | --- |
| Java heap space | Java 堆分配失败 | 看同负载下存活量、批量查询、超大响应、缓存和任务队列。区分瞬时峰值、容量不足与泄漏 |
| GC overhead limit exceeded | 适用收集器检测到 GC 耗时过高且回收极少 | 看老年代有效回收前后差值与分配压力。关闭保护会延长服务停滞 |
| Requested array size exceeds VM limit | 单个数组请求超出 VM 可表示的大小 | 检查长度计算、文件大小、集合扩容和一次性读入。改为分块处理 |
| Metaspace / Compressed class space | 类元数据或压缩类空间 | jstat -class、VM.classloader_stats、NMT Class。查重复创建类加载器、动态代理、脚本编译、热部署残留，结合类卸载趋势 |
| Direct buffer memory 或 Cannot reserve … direct buffer memory | NIO 直接缓冲区额度或可用原生内存 | 查 BufferPoolMXBean 的 direct 数量、容量和占用，核对 MaxDirectMemorySize、Netty 分配器及引用计数。部分框架分配不计入该 MXBean |
| unable to create new native thread | 线程数限制、PID 配额或原生内存不足 | 对比线程数、/proc/PID/limits、pids.current、pids.max、线程栈和可用内存。查重复建池、无界扩容和阻塞。贸然减小 Xss 会增加栈溢出风险 |
| OOMKilled、退出 137 | 外部 SIGKILL 的可能性 | 137 通常表示 SIGKILL，单凭退出码无法证明 OOM。交叉验证容器终止原因、memory.events 的 oom_kill 增量、节点内核日志及时间 |

#### Java 堆的证据链

1. 先看回收后谷底是否随负载消退。流量下降、队列排空后回落，优先查突发和排队。持续增长还可能是缓存预热，检查是否在容量上限附近稳定。
2. 优先分析已经存在的 OOM 转储。确需手动采集时，先确认实例可摘流、目标 JVM 能写入持久化受限目录、磁盘有足够余量、文件名未占用。大堆转储会暂停应用并带来大量 I/O，默认可能触发 Full GC。直方图也可能执行 Full GC，不能作为无风险轮询。
3. 在隔离环境用 Eclipse MAT 打开 HPROF。Histogram 看实例数与浅堆大小，Dominator Tree 按 Retained Heap 找支配大量对象的持有者，再用 Path to GC Roots 查强引用路径，按需排除弱、软和虚引用。
4. 浅堆是对象自身大小，保留堆近似表示该对象不可达后可一并释放的内存。看到大量 byte[] 时，继续找上层缓存、集合、任务和业务字段。对比同负载不同时点的对象数、所属键和存活周期，核对业务释放条件。单份快照不能证明泄漏。

```bash
# 仅在具备上述条件后，按需选用。目录应提前准备
jcmd "$PID" help GC.heap_dump
jcmd "$PID" GC.heap_dump "/secure/diag/heap-$PID-$(date +%s).hprof"
```

典型路径为工作线程 → ThreadLocalMap → Entry.value → 请求上下文 → 大数组。ThreadLocal 的键是弱引用，值仍可能被长寿命线程持有。验证请求结束时是否在 finally 中清理本次设置的值。对共享缓存则核对过期策略、最大权重、键基数和淘汰是否真的生效。

#### RSS 高、堆稳定或没有 HPROF

容器预算需要覆盖实际驻留的堆、元空间、Code Cache、线程栈、直接内存、GC 辅助结构、JNI、分配器开销和计入同一 cgroup 的其他内存。预留地址空间、已提交内存、实际驻留量和 cgroup 计费是四种口径，避免直接相加或相减。堆已用下降后，JVM 可能保留已提交的页。

```bash
grep -E 'VmRSS|RssAnon|RssFile|Threads' "/proc/$PID/status"
cat "/proc/$PID/limits"
cat "/proc/$PID/cgroup"
# 若启动时已开启 -XX:NativeMemoryTracking=summary 或 detail
jcmd "$PID" VM.native_memory summary scale=MB
jcmd "$PID" VM.native_memory baseline
# 经过一个有代表性的负载窗口后再执行
jcmd "$PID" VM.native_memory summary.diff scale=MB
```

NMT 有性能成本，需预先开启。它跟踪 HotSpot 管理的原生内存，无法完整覆盖第三方 native 库。若 NMT 稳定但 RSS 增长，对比 /proc/PID/smaps_rollup 和映射分布、分配器及 JNI。cgroup v2 在目标进程所属控制组下查 memory.current、memory.max、memory.events、memory.stat。容器重建后计数可能重置，查平台历史监控。内核直接终止进程时 JVM 通常没有机会生成 HPROF。

Kubernetes 中有权限时检查对应命名空间和容器，保存上次退出记录和上一实例日志。

```bash
kubectl describe pod "$POD" -n "$NS"
kubectl logs "$POD" -n "$NS" -c "$CONTAINER" --previous --tail=200
```

### 5　CPU 不高，接口仍然超时

用链路追踪拆分入口排队、拿连接、执行 SQL、网络等待、结果映射和响应写出。看同一条慢请求各段耗时，不要直接相加各段的 P99。把三份线程栈按重复调用路径分组，重点看持续占用资源的线程。

| 线程或指标 | 如何验证 | 常见修复 |
| --- | --- | --- |
| 大量 BLOCKED 等同一 monitor | 根据 waiting to lock 的对象地址找同一份栈中 locked 的持有者，检查是否持锁调外部服务 | 缩小锁范围，移出慢 I/O，保持临界区一致性 |
| park 或 WAITING | 空闲线程在队列 take 通常正常。若工作线程全在 Future.get 且子任务排在同一饱和线程池，可能发生线程饥饿死锁 | 避免同池同步等待，分开资源或改异步组合，设置超时 |
| 死锁 | 查看 Thread.print 末尾 Java-level deadlock 及等待环。无报告仍可能有业务等待环、数据库死锁 | 统一加锁顺序，缩短事务，查数据库锁等待与死锁记录 |
| 连接池 active 到顶、pending 增多 | 分开量连接获取和持有时间，查长事务、慢 SQL、锁等待、忘记归还及事务中远程调用 | 及时关闭，缩短持有时间，核对数据库承载量后再调池 |
| socketRead 持续出现 | 从上层栈区分 JDBC、HTTP、Redis，查对端延迟、连接与读取超时、重试数、网络重传 | 按总耗时预算设置各段超时，限制并发、退避重试、隔离慢依赖 |
| 线程池拒绝和积压 | 监控 active、当前线程数、队列长度、最老任务等待时间、完成速率和拒绝数 | 有界队列、背压、业务可恢复的拒绝处理，避免无条件扩线程 |
| 磁盘慢、文件打不开 | iostat -xz 1 5 看延迟和队列，df -h、df -i 看空间和 inode，比较 /proc/PID/fd 数量与 limits | 查日志暴增、文件句柄泄漏、连接未关闭、转储挤满磁盘 |

**用容量关系解释等待。** 稳态下平均并发约等于平均到达率乘平均停留时间。每秒 500 次数据库访问，平均持有连接 20 ms，平均需要 10 个连接。若持有时间变为 200 ms，维持同样吞吐约需 100 个。此时池满可能由慢 SQL 引发。扩池前先确认数据库还有余量，平均值也不能直接用作峰值配置。

### 6　订单消费者案例

项目中订单模块的 `RabbitMqApiComsumer.java` 第 27–44 行创建了核心线程数 10、最大线程数为可见处理器数加 10、队列容量 10,000 的线程池。监听方法把包含 param 的任务交给线程池，工作线程调用 sendApiOrder，监听线程在 finally 中调用 basicAck。application-main.properties 第 54–55 行声明手动确认。以下是根据代码推演的风险，实际运行需确认生效配置和指标。

1. **下游变慢。** ThreadPoolExecutor 达到核心线程数后优先入队，队列满了才继续扩到最大线程数。假设每个任务平均耗时从 50 ms 增至 500 ms，10 个工作线程的理论处理能力从约 200 降到 20 个每秒。
2. **本地积压。** 若每秒仍提交 150 个任务，按每秒净增 130 个估算，约 77 秒就能占满初始空队列。若每个任务独占保留 32 KiB，10,000 个任务约占 312.5 MiB。实际大小要用转储核实。队列有界，是否 OOM 取决于整体余量。
3. **内存与延迟。** 队列强引用任务和参数，等待越久越容易跨过多轮 Young GC 并晋升。依赖恢复、队列排空、老年代回收后若谷底下降，支持积压假设。若仍上升，继续找持有者。
4. **可靠性。** ACK 没有等待业务成功。若确认已到 Broker，之后任务失败或进程退出，Broker 不能凭该条消息自动重投。队列和线程均饱和时 DiscardOldestPolicy 可能丢弃队首等待任务并重试提交。Broker 积压低也可能伴随业务大量未完成。
5. **如何验证。** 在同一时间轴看下游耗时、本地提交与完成速率、队列深度和最老等待时间、丢弃计数、ACK 量、订单成功落库和回收后老年代。用业务唯一键对账，区分重试、在途和最终未完成。
6. **如何修复。** 可让监听容器控制并发和 prefetch，在处理成功或可靠持久化交接后确认。若需要异步确认，核实框架版本和 Channel 线程安全约束。配合幂等、有限重试、死信处理、告警与补偿。压测中注入下游变慢与进程中断，验证可恢复、无重复业务效果。只降低 prefetch 在提前 ACK 的实现下可能仍挡不住本地积压。

### 7　提前准备与验证

以下是启动选项示例，按版本选择一组日志参数。先在测试实例确认支持、路径、权限、轮转和持久化，按实例隔离目录，防止容器重建或 PID 复用导致文件丢失、覆盖或无法生成。日志滚动大小按故障回溯窗口调整。

**HotSpot JDK 8**

```text
-Xloggc:/secure/diag/gc-%t.log
-XX:+PrintGCDetails
-XX:+PrintGCDateStamps
-XX:+PrintGCApplicationStoppedTime
-XX:+UseGCLogFileRotation
-XX:NumberOfGCLogFiles=5
-XX:GCLogFileSize=20M
```

**HotSpot JDK 9+**

```text
-Xlog:gc*,safepoint:file=/secure/diag/gc-%t.log:time,uptime,level,tags:filecount=5,filesize=20M
```

**自动保存适用的 JVM OOM 现场**

```text
-XX:+HeapDumpOnOutOfMemoryError
-XX:HeapDumpPath=/secure/diag/
```

该配置无法覆盖所有原生内存错误或系统强杀。使用独立、受控的持久化存储，避免连续崩溃填满业务磁盘。

#### 怎样证明修复有效

- 对照组和灰度组保持相近的实例规格、请求组成、负载、数据规模和预热状态。一次优先改变一个关键因素，覆盖高峰、回落和多个相关回收周期。
- 同时记录成功吞吐、错误率、P99、GC 暂停 P99 与最大值、分配速率、晋升量、回收后存活量、CPU 限流、RSS、队列等待和丢弃数。若延迟下降却伴随请求丢失，不能认定优化成功。
- 做出可被推翻的预测。例如“若内存上涨来自排队，下游恢复后队列应先下降，下一次有效老年代回收后存活量也应回落”。若未发生，核对是否另有持有者。
- 上线前按服务原有目标定义回滚条件。支付场景还需核对每个业务唯一键对应的最终状态、漏处理和重复处理。复盘保留时间线、证据、已排除的假设、止损效果、根因、回归测试及新增告警。

#### 官方参考

- [JDK 8 故障排查指南](https://docs.oracle.com/javase/8/docs/technotes/guides/troubleshoot/)
- [JDK 8 jstat 字段](https://docs.oracle.com/javase/8/docs/technotes/tools/unix/jstat.html)
- [JDK 17 jcmd 命令及影响级别](https://docs.oracle.com/en/java/javase/17/docs/specs/man/jcmd.html)
- [JDK 17 G1 调优](https://docs.oracle.com/en/java/javase/17/gctuning/garbage-first-garbage-collector-tuning.html)
- [ThreadPoolExecutor 队列与拒绝策略](https://docs.oracle.com/javase/8/docs/api/java/util/concurrent/ThreadPoolExecutor.html)
- [Linux cgroup v2](https://docs.kernel.org/admin-guide/cgroup-v2.html)
