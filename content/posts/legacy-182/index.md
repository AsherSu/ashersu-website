---
title: "Arthas 命令详解"
date: 2025-01-19T00:15:12+08:00
lastmod: 2025-04-24T10:04:13+08:00
description: "一、基础命令 | 命令 | 作用 | 语法示例 | |------------|------------------------------|-----------------------------| | help | 列出所有可用命令及简要说明 | help | | version | 查看 Arthas 版本号 | version | | qui..."
categories: ["开发"]
tags: []
draft: false
toc: true
legacyId: 182
legacyFeatured: false
legacyTop: false
---
## 一、基础命令

| 命令       | 作用                         | 语法示例                    |
|------------|------------------------------|-----------------------------|
| `help`     | 列出所有可用命令及简要说明   | `help`                      |
| `version`  | 查看 Arthas 版本号           | `version`                   |
| `quit` / `exit` | 退出 Arthas               | `quit`                      |

- **示例**  
  ```bash
  $ help
  ```


## 二、目标进程管理

| 命令       | 作用                                   | 语法示例                    |
|------------|----------------------------------------|-----------------------------|
| `jps`      | 列出当前 JVM 进程列表                   | `jps`                       |
| `attach <pid>` | 手动 attach 到指定进程              | `attach 12345`              |
| `session`  | 查看当前会话信息                       | `session`                   |
| `cls`      | 清屏                                   | `cls`                       |

- **示例**  
  ```bash
  # 列出 JVM 进程
  $ jps
  12345 MyApp
  67890 Jps
  
  # attach 到进程 12345
  $ attach 12345
  ```


## 三、类与方法定位

| 命令   | 作用                             | 语法示例                         |
|--------|----------------------------------|----------------------------------|
| `sc`   | 搜索类（支持通配符与正则）       | `sc -d com.example.*Service`     |
| `sm`   | 搜索方法（可根据方法名或签名）   | `sm org.example.UserService.*`    |
| `jad`  | 反编译某个类                      | `jad com.example.UserService`     |
| `jc`   | 打印某个类的字节码                 | `jclassloader` or `jb `           |
| `cls`  | 切换 ClassLoader（调试多 ClassLoader 场景） | `cls <classloaderId>` |

- **示例**  
  ```bash
  # 查找所有名字包含 Service 的类
  sc -d *Service
  
  # 反编译 UserService 类
  jad com.example.UserService
  ```


## 四、方法调用探查（Trace / Watch / Monitor）

### 1. trace

跟踪某方法执行过程，打印入参、出参、异常等。  
```
trace <class> <method> [--parameter-types <types>] [--lines] [--condition <expr>]
```
- `--lines`：打印方法内部执行到的行号。  
- `--condition`：仅在满足条件时打印。  

**示例**  
```bash
# 跟踪 UserService.login 方法，打印入参、出参
trace com.example.UserService login

# 跟踪带有两个参数的方法，并打印行号
trace com.example.UserService login --parameter-types java.lang.String,int --lines
```

### 2. watch

在方法执行前后分别打印通知信息，可查看入参、返回值、异常。  
```
watch <class> <method> [--parameter-types <types>] [--interval] [--condition <expr>]
```
- `--interval`：打印调用间隔时间。  

**示例**  
```bash
# watch UserService.process(int) 方法
watch com.example.UserService process --parameter-types int --interval
```

### 3. monitor

监控方法执行的调用次数、平均耗时、最大/最小耗时等指标。  
```
monitor <class> <method> [--threshold <ms>] [--interval <sec>]
```
- `--threshold`：超过阈值时打印警告。  
- `--interval`：统计输出间隔（秒）。  

**示例**  
```bash
# 每 3 秒打印一次监控数据，阈值 100ms
monitor com.example.UserService login --threshold 100 --interval 3
```


## 五、线程诊断

| 命令      | 作用                       | 语法示例          |
|-----------|----------------------------|-------------------|
| `thread`  | 打印所有线程及状态         | `thread`          |
| `thread -n <name>` | 根据线程名过滤         | `thread -n http`  |
| `tt`      | 跟踪某线程执行情况         | `tt <threadId>`   |
| `stack`   | 打印当前线程栈              | `stack`           |

- **示例**  
  ```bash
  # 查看所有线程
  thread
  
  # 查看名字包含 http 的线程
  thread -n http
  
  # 跟踪线程 5 的执行
  tt 5
  ```

## 六、内存与 GC

| 命令        | 作用                                | 语法示例                |
|-------------|-------------------------------------|-------------------------|
| `heapdump`  | 导出堆快照到本地文件                | `heapdump /tmp/heap.bin`|
| `jmap`      | 打印堆使用情况                      | `jmap -heap 12345`      |
| `gc`        | 触发一次 GC                         | `gc`                    |
| `monitor -c`| 监控对象创建情况（创建次数 & 大小） | `monitor -c com.example.User` |

- **示例**  
  ```bash
  # 导出当前进程堆到 /tmp
  heapdump /tmp/app-heap.bin
  
  # 查看指定 JVM 的堆信息
  jmap -heap 12345
  ```


## 七、JVM 信息查看

| 命令        | 作用                           | 语法示例           |
|-------------|--------------------------------|--------------------|
| `jps`       | 列出 Java 进程                  | `jps -l`           |
| `sysenv`    | 查看系统环境变量                | `sysenv`           |
| `vmoption`  | 查看 JVM 启动参数               | `vmoption`         |
| `sc`        | 搜索 SysClassLoader 下的类      | 已在“类定位”中介绍 |

- **示例**  
  ```bash
  # 查看 JVM 启动参数和环境变量
  vmoption
  sysenv
  ```

---

## 八、会话脚本与导出

| 功能            | 命令                                   | 示例                                  |
|-----------------|----------------------------------------|---------------------------------------|
| 保存当前会话    | `history` + `script`                   | `history; script /tmp/arthas.log`     |
| 回放会话脚本    | `tt /tmp/arthas.log`                   | `tt /tmp/arthas.log`                  |

- **示例**  
  ```bash
  # 查看执行过的命令并保存
  history
  script /tmp/arthas-session.log
  
  # 回放脚本
  tt /tmp/arthas-session.log
  ```


> **Tips**  
> - 在生产环境中使用 `monitor`、`trace`、`watch` 时，注意对性能的影响，可结合 `--condition` 或 `--threshold` 限制输出。  
> - 利用 `jad` 或 `jad -d <dir>` 将反编译结果保存到本地，便于离线分析。  
> - 可通过 `help <command>` 查看命令的所有可选参数及详细用法，例如 `help trace`。  

以上即为 Arthas 常用命令的详细分类与示例，帮助快速定位问题并进行在线诊断。若有更多高级用法，可参考官方文档或执行 `help <command>` 深入了解。
