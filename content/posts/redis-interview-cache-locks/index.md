---
title: "Redis 实战面试题详解（结合业务场景与底层原理）"
date: 2026-12-13T21:51:00+08:00
description: "围绕热点商品和秒杀库存，解释 Redis 数据结构、过期淘汰、锁、持久化与集群故障的边界。"
categories:
  - Redis
tags:
  - Redis
  - 缓存
  - Redisson
  - 面试
draft: false
---

下面以 **Java 后端开发、Spring Boot、MySQL、Redis、Redisson** 技术栈为背景，按照中高级 Java 开发面试的方式讲解。

每道题尽量包含以下内容。

- **面试场景** —— 实际业务中遇到了什么问题
- **解决方案** —— 项目中应该怎么做
- **底层原理** —— 为什么这样做能够解决问题
- **面试追问** —— 方案还有哪些缺陷
- **代码实现** —— 如何落地到项目中

主要以 Redis 7.x 为例。

### 一、面试知识体系

| 模块 | 面试题 | 重要程度 |
|---|---|---|
| 缓存设计 | 缓存穿透、击穿、雪崩 | ⭐⭐⭐⭐⭐ |
| 数据一致性 | Redis 和 MySQL 双写一致性 | ⭐⭐⭐⭐⭐ |
| 分布式锁 | SET NX、Lua、Redisson、看门狗 | ⭐⭐⭐⭐⭐ |
| 高并发 | 秒杀、超卖、一人一单 | ⭐⭐⭐⭐⭐ |
| 接口限流 | 滑动窗口、令牌桶 | ⭐⭐⭐⭐⭐ |
| 性能优化 | Redis 为什么快、慢查询 | ⭐⭐⭐⭐⭐ |
| 数据结构 | 排行榜、点赞、签到、统计 | ⭐⭐⭐⭐⭐ |
| 内存管理 | 过期删除、LRU、LFU | ⭐⭐⭐⭐⭐ |
| 持久化 | RDB、AOF、混合持久化 | ⭐⭐⭐⭐ |
| 高可用 | 主从复制、哨兵、Cluster | ⭐⭐⭐⭐⭐ |
| 线上问题 | 大 Key、热 Key | ⭐⭐⭐⭐⭐ |
| 消息队列 | Stream、消息丢失、重复消费 | ⭐⭐⭐⭐ |
| 事务机制 | MULTI、EXEC、WATCH、Lua | ⭐⭐⭐⭐ |

---

## 第一部分：缓存实战

### 1. 项目中为什么要使用 Redis？Redis 为什么这么快？

#### 面试场景

假设你负责一个商品详情接口。

- 商品数量 100 万
- 接口 QPS 10000
- MySQL 能稳定承受的查询 QPS 2000
- 商品信息读多写少

如何优化？

#### 解决方案

引入 Redis 缓存，采用 Cache Aside（旁路缓存）模式。

```text
                     用户请求
                        │
                        ▼
                   查询 Redis
                   /        \
                命中        未命中
                 │            │
                 ▼            ▼
              返回数据      查询 MySQL
                              │
                              ▼
                           写入 Redis
                              │
                              ▼
                           返回数据
```

假设缓存命中率达到 98%。

```text
总请求量       = 10000 QPS

Redis 命中量   = 10000 × 98% = 9800

MySQL 查询量   = 10000 × 2%  = 200
```

在这个简化模型下，MySQL 查询压力降低了 98%。

#### Java 实现

```java
public Product getProduct(Long id) {

    String key = "product:detail:" + id;

    String json = stringRedisTemplate
            .opsForValue()
            .get(key);

    if (StringUtils.hasText(json)) {
        return JSON.parseObject(json, Product.class);
    }

    Product product = productMapper.selectById(id);

    if (product == null) {
        return null;
    }

    stringRedisTemplate.opsForValue().set(
            key,
            JSON.toJSONString(product),
            30,
            TimeUnit.MINUTES
    );

    return product;
}
```

这是基础缓存实现，后面还需要解决缓存穿透、击穿等问题。

#### 底层原理：Redis 为什么快？

主要有五个原因。

##### ① 基于内存操作

Redis 的主要数据存储在内存中，正常的数据访问无需等待磁盘读取。

MySQL 也有 Buffer Pool，但还需要处理 SQL 解析、执行计划、事务、索引访问等工作。

##### ② 高效的数据结构

| Redis 类型 | 主要底层实现 | 常见操作复杂度 |
|---|---|---|
| String | SDS、整数编码 | GET 通常 O(1) |
| Hash | Listpack、哈希表 | 哈希表 HGET 平均 O(1) |
| List | Quicklist、Listpack | 两端插入通常 O(1) |
| Set | Intset、哈希表等 | 哈希表查询平均 O(1) |
| ZSet | Listpack、跳表和哈希表 | 跳表插入 O(logN) |

具体编码会受到 Redis 版本、元素数量和元素大小影响。

##### ③ 单线程执行主要命令

Redis 的主要命令执行由主线程串行完成。

减少了以下开销。

- 多线程上下文切换
- 数据结构上的锁竞争
- 线程之间的同步成本

##### ④ IO 多路复用

Linux 环境下 Redis 通常使用 epoll。

```text
客户端1 ──┐
客户端2 ──┤
客户端3 ──┼──► epoll ──► 事件循环 ──► 执行命令
客户端4 ──┤
客户端5 ──┘
```

一个线程可以管理大量网络连接，只处理已经就绪的网络事件。

##### ⑤ 通信协议比较简单

Redis 使用 RESP 协议，解析成本相对较低。

#### 面试追问：Redis 到底是不是单线程？

Redis 的主要命令执行通常是单线程的，整个 Redis 进程存在多个线程。

Redis 6.0 开始支持多线程网络 IO。

| 工作内容 | 执行方式 |
|---|---|
| 主要数据命令执行 | 主线程 |
| 网络数据读写 | 可以使用多线程 |
| AOF 后台刷盘 | 后台线程 |
| 大对象异步释放 | 后台线程 |
| RDB 后台快照 | 子进程 |
| AOF 重写 | 通常由子进程完成 |

这也解释了为什么一个耗时很长的 Redis 命令可能影响其他请求。

---

### 2. 缓存穿透如何解决？布隆过滤器的原理是什么？

#### 面试场景

有人不断请求不存在的商品。

```text
/product/99999991
/product/99999992
/product/99999993
```

Redis 查询不到，MySQL 也查询不到。

每次请求都会访问数据库。

```text
请求
 │
 ▼
Redis 查询不到
 │
 ▼
MySQL 查询不到
 │
 ▼
返回 null
```

这就是**缓存穿透**。

#### 方案一：缓存空值

将数据库查询不到的数据也进行缓存，并设置较短的过期时间。

```java
public Product getProduct(Long id) {

    String key = "product:" + id;

    String value = stringRedisTemplate
            .opsForValue()
            .get(key);

    if (value != null) {

        if ("NULL".equals(value)) {
            return null;
        }

        return JSON.parseObject(value, Product.class);
    }

    Product product = productMapper.selectById(id);

    if (product == null) {

        stringRedisTemplate.opsForValue().set(
                key,
                "NULL",
                2,
                TimeUnit.MINUTES
        );

        return null;
    }

    stringRedisTemplate.opsForValue().set(
            key,
            JSON.toJSONString(product),
            30,
            TimeUnit.MINUTES
    );

    return product;
}
```

存在两个问题。

- 大量随机不存在的 ID 会占用 Redis 内存。
- 新增商品后，之前缓存的空值可能导致短时间内查询不到商品。

新增数据时应主动清理对应的空值缓存。

#### 方案二：布隆过滤器 Bloom Filter

适合大量随机 ID 查询的场景。

```text
                  用户请求
                     │
                     ▼
                布隆过滤器
                 /       \
           一定不存在    可能存在
               │            │
               ▼            ▼
            直接返回      查询 Redis
                            │
                            ▼
                         查询 MySQL
```

#### 底层原理

布隆过滤器由两个部分组成。

- 一个二进制位数组
- 多个哈希函数

假设有一个长度为 10 的位数组。

```text
下标   0 1 2 3 4 5 6 7 8 9
初始   0 0 0 0 0 0 0 0 0 0
```

现在添加商品 ID 1001。

经过三个哈希函数计算。

```text
hash1(1001) = 2
hash2(1001) = 5
hash3(1001) = 8
```

将对应位置设置为 1。

```text
下标   0 1 2 3 4 5 6 7 8 9
结果   0 0 1 0 0 1 0 0 1 0
```

再次查询 1001，检查这三个位置。

- 只要存在一个 0，就一定不存在。
- 如果全部为 1，就可能存在。

#### 面试追问：为什么会误判？

不同数据经过哈希计算，可能映射到相同位置。

某个从未加入的数据，其对应位置可能恰好全部被其他数据设置为 1。

这就是误判。

#### Java 使用 Redisson 实现

```java
RBloomFilter<Long> bloomFilter =
        redissonClient.getBloomFilter("product:bloom");

// 预计100万个元素，误判率1%
bloomFilter.tryInit(1_000_000L, 0.01);

// 添加商品
bloomFilter.add(1001L);

// 判断商品是否可能存在
boolean exists = bloomFilter.contains(1001L);
```

在理想参数下，100 万条数据、1% 误判率，大约需要 1.14 MiB 位数组空间。

#### 面试追问：布隆过滤器为什么不能直接删除？

多个商品可能共用同一个二进制位。

直接将该位置设置为 0，可能导致其他实际存在的商品被错误过滤。

可以采用以下方案。

- 定期重建布隆过滤器
- Counting Bloom Filter
- 布谷鸟过滤器

还要注意新增商品及时同步，否则过滤器自身的数据缺失会导致正常请求被拦截。

---

### 3. 缓存击穿如何解决？为什么要使用双重检查？

#### 面试场景

某个热门商品每秒有 10000 次查询。

突然这个商品缓存过期了。

```text
              热点商品缓存过期
                      │
        ┌─────────────┼─────────────┐
        ▼             ▼             ▼
      线程1          线程2         线程10000
        │             │             │
        └─────────────┼─────────────┘
                      ▼
                    MySQL
                      │
                   压力暴增
```

单个热点 Key 失效，导致大量请求同时访问数据库，这就是**缓存击穿**。

#### 方案一：分布式互斥锁

只允许一个线程重建缓存。

```text
                  查询 Redis
                      │
                    未命中
                      │
                  获取互斥锁
                  /       \
                成功       失败
                 │          │
           再次查询缓存    等待或降级
                 │
              仍未命中
                 │
              查询数据库
                 │
              重建缓存
                 │
               释放锁
```

#### Java 实现

```java
public Product getProduct(Long id)
        throws InterruptedException {

    String key = "product:" + id;

    String json = stringRedisTemplate
            .opsForValue().get(key);

    if (json != null) {
        return "NULL".equals(json)
                ? null
                : JSON.parseObject(json, Product.class);
    }

    RLock lock = redissonClient
            .getLock("lock:product:" + id);

    boolean acquired = lock.tryLock(
            2, TimeUnit.SECONDS
    );

    if (!acquired) {
        throw new RuntimeException("系统繁忙，请稍后重试");
    }

    try {
        // 双重检查
        json = stringRedisTemplate
                .opsForValue().get(key);

        if (json != null) {
            return "NULL".equals(json)
                    ? null
                    : JSON.parseObject(json, Product.class);
        }

        Product product = productMapper.selectById(id);

        if (product == null) {
            stringRedisTemplate.opsForValue().set(
                    key, "NULL", 2, TimeUnit.MINUTES
            );
            return null;
        }

        stringRedisTemplate.opsForValue().set(
                key,
                JSON.toJSONString(product),
                30,
                TimeUnit.MINUTES
        );

        return product;

    } finally {
        if (lock.isHeldByCurrentThread()) {
            lock.unlock();
        }
    }
}
```

#### 面试追问：已经加锁了，为什么还要查询一次 Redis？

假设有三个线程同时到达。

| 时间 | 线程 A | 线程 B | 线程 C |
|---|---|---|---|
| T1 | 缓存未命中 | 缓存未命中 | 缓存未命中 |
| T2 | 获取锁 | 等待 | 等待 |
| T3 | 查询数据库 | 等待 | 等待 |
| T4 | 写入缓存 | 等待 | 等待 |
| T5 | 释放锁 | 获取锁 | 等待 |
| T6 | | 再次检查缓存，直接返回 | 获取锁后检查 |

如果没有双重检查，即使缓存已经重建，后续获得锁的线程仍然会重复查询数据库。

**互斥锁解决并发重建，双重检查解决重复重建。**

#### 方案二：逻辑过期

适合热门商品、首页数据等允许短时间返回旧数据的场景。

Redis 中存储以下结构。

```json
{
  "data": {
    "id": 1001,
    "name": "手机",
    "price": 3999
  },
  "expireTime": "2026-12-13T12:00:00"
}
```

业务代码自己判断过期时间。

```text
                   查询 Redis
                       │
                判断逻辑过期时间
                  /          \
               未过期         已过期
                 │              │
              返回数据       尝试获取锁
                              /       \
                            成功       失败
                             │          │
                        异步重建缓存    │
                             │          │
                             └────┬─────┘
                                  ▼
                              返回旧数据
```

#### 两种方案对比

| 对比项目 | 互斥锁 | 逻辑过期 |
|---|---|---|
| 数据新鲜度 | 较高 | 允许旧数据 |
| 请求等待 | 可能等待 | 通常无需等待 |
| 实现复杂度 | 较低 | 较高 |
| 内存占用 | 相对较少 | 相对较多 |
| 适用场景 | 普通业务查询 | 高并发热点数据 |

逻辑过期还需要考虑缓存预热、首次查询、异步重建失败、线程池过载等问题。

---

### 4. 缓存雪崩如何解决？

#### 面试场景

系统凌晨预热了 100 万个商品缓存，全部设置为 30 分钟过期。

30 分钟后，大量缓存集中失效，数据库连接池被耗尽。

或者 Redis 集群发生故障，大量请求直接进入 MySQL。

这就是缓存雪崩。

#### 解决方案

##### ① 过期时间增加随机值

```java
long timeout = 1800L
        + ThreadLocalRandom.current().nextInt(600);

stringRedisTemplate.opsForValue().set(
        key,
        value,
        timeout,
        TimeUnit.SECONDS
);
```

将过期时间分散在 30～40 分钟。

##### ② 多级缓存

```text
                  用户请求
                     │
                     ▼
             Caffeine 本地缓存
                     │
                   未命中
                     ▼
                  Redis
                     │
                   未命中
                     ▼
                  MySQL
```

本地缓存可以减少网络开销和 Redis 压力，但是需要考虑多个应用实例之间的数据一致性。

##### ③ 限流、熔断、降级

当 Redis 故障时，必须限制回源数据库的请求数量。

例如数据库只能稳定承受 2000 QPS，就需要结合其他业务负载，为缓存回源分配一个更低的安全额度。

超出部分可以返回兜底数据、旧数据或者系统繁忙。

##### ④ Redis 高可用

- 主从复制
- Sentinel 哨兵
- Redis Cluster

#### 三种缓存问题总结

| 问题 | 本质 | 典型解决方案 |
|---|---|---|
| 缓存穿透 | 查询不存在的数据 | 空值缓存、布隆过滤器 |
| 缓存击穿 | 单个热点 Key 失效 | 互斥锁、逻辑过期 |
| 缓存雪崩 | 大量 Key 失效或 Redis 故障 | 随机过期、多级缓存、限流降级、高可用 |

---

## 第二部分：Redis 和 MySQL 数据一致性

### 5. 更新数据库时，如何保证 Redis 和 MySQL 数据一致？

这道题是 Redis 面试的核心题，面试官经常连续追问。

#### 面试场景

商品价格原来是 100 元。

```text
MySQL = 100
Redis = 100
```

管理员将商品价格修改为 200 元。

应该先操作 Redis，还是先操作 MySQL？

#### 常见的四种方案

| 方案 | 存在的问题 |
|---|---|
| 先更新缓存，再更新数据库 | 数据库更新失败 |
| 先更新数据库，再更新缓存 | 并发写导致缓存覆盖 |
| 先删除缓存，再更新数据库 | 并发读可能写回旧数据 |
| 先更新数据库，再删除缓存 | 有一致性窗口，需要补偿机制 |

一般读多写少的业务，优先采用**先更新数据库，事务提交后再删除缓存**。

---

#### 追问一：为什么不能先更新数据库，再更新缓存？

假设两个线程同时修改商品价格。

```text
线程 A                         线程 B

更新 MySQL = 200
    │
    │                         更新 MySQL = 300
    │                              │
    │                         更新 Redis = 300
    │
更新 Redis = 200
```

最终结果。

```text
MySQL = 300
Redis = 200
```

由于两个线程写入 Redis 的顺序与数据库最终提交顺序不同，导致缓存被旧数据覆盖。

---

#### 追问二：为什么不能先删除缓存，再更新数据库？

```text
线程 A（修改商品）                线程 B（查询商品）

删除 Redis
    │
    │                           查询 Redis，未命中
    │                                  │
    │                           查询 MySQL = 100
    │                                  │
    │                           写入 Redis = 100
    │
更新 MySQL = 200
```

最终结果。

```text
MySQL = 200
Redis = 100
```

旧数据可能一直存在，直到缓存过期或者再次被删除。

---

#### 追问三：先更新数据库，再删除缓存就一定安全吗？

仍然可能出现问题。

```text
线程 A（查询商品）                线程 B（修改商品）

Redis 未命中
     │
查询 MySQL = 100
     │
     │                           更新 MySQL = 200
     │                                  │
     │                           删除 Redis
     │
写入 Redis = 100
```

线程 A 在读取数据库后，由于网络延迟、GC 等原因，较晚才将旧数据写入 Redis。

最终仍然可能不一致。

#### 为什么通常推荐这种方案？

在普通缓存场景下，这种异常需要旧数据回填恰好跨过数据库更新和缓存删除过程。

同时，删除缓存具有以下优点。

- 删除操作天然具有幂等性。
- 避免并发更新缓存造成的覆盖。
- 避免频繁更新没人访问的缓存。
- 适合多个数据库表共同组成缓存数据的场景。

---

### 6. 数据库更新成功，Redis 删除失败怎么办？

#### 方案一：事务提交后删除缓存

Spring 项目中要注意事务提交时机。

下面的代码存在隐患。

```java
@Transactional
public void updateProduct(Product product) {

    productMapper.updateById(product);

    stringRedisTemplate.delete(
            "product:" + product.getId()
    );
}
```

方法内部执行删除缓存时，数据库事务可能还没有提交。

其他线程此时查询数据库，仍然可能读到旧数据。

可以使用 Spring 事务事件。

```java
@Transactional
public void updateProduct(Product product) {

    productMapper.updateById(product);

    publisher.publishEvent(
            new ProductUpdatedEvent(product.getId())
    );
}
```

监听事务提交事件。

```java
@TransactionalEventListener(
        phase = TransactionPhase.AFTER_COMMIT
)
public void clearCache(ProductUpdatedEvent event) {

    stringRedisTemplate.delete(
            "product:" + event.productId()
    );
}
```

这解决了事务提交时机的问题，但是应用宕机或者 Redis 故障仍然可能导致删除失败。

#### 方案二：本地消息表 + MQ 重试

```text
                更新商品
                   │
                   ▼
            MySQL 本地事务
            ┌──────────────┐
            │ 更新商品表    │
            │ 写入消息表    │
            └──────────────┘
                   │
                事务提交
                   │
                   ▼
             后台投递消息
                   │
                   ▼
                  MQ
                   │
                   ▼
              删除 Redis
               /       \
             成功       失败
              │          │
             完成       重试
```

商品更新和消息记录处于同一个数据库事务中。

即使服务突然宕机，后台任务仍然可以根据消息表继续执行缓存删除。

#### 方案三：Canal 监听 MySQL Binlog

```text
Java 服务
    │
    ▼
  MySQL
    │
    ▼
  Binlog
    │
    ▼
  Canal
    │
    ▼
    MQ
    │
    ▼
缓存失效消费者
    │
    ▼
删除 Redis
```

#### 底层原理

Canal 模拟 MySQL 的从库复制客户端，接收并解析 Binlog 中的数据变更事件。

从而实现数据库变更与缓存失效之间的解耦。

#### 方案四：延迟双删

```text
第一次删除缓存
       │
更新数据库并提交
       │
等待一段时间
       │
第二次删除缓存
```

第二次删除用于清理并发读请求可能回填的旧数据。

但是延迟多久取决于业务查询耗时、网络延迟、数据库复制延迟等因素，无法提供严格的一致性保证。

生产环境可以通过延迟消息完成第二次删除，避免业务线程直接休眠。

#### 面试高分回答

> 我们采用 Cache Aside 模式，读请求优先查询 Redis，缓存未命中再查询 MySQL 并回填。写请求在数据库事务提交后删除缓存。
>
> 对于缓存删除失败的问题，通过本地消息表结合 MQ 重试，或者 Canal 订阅 Binlog 进行补偿，同时设置合理的 TTL。
>
> 这种方案提供最终一致性。对于余额扣减、库存扣减等要求严格正确性的业务，以数据库事务、条件更新等机制作为最终保障。

---

## 第三部分：Redis 分布式锁

### 7. 为什么已经使用 synchronized，还需要 Redis 分布式锁？

#### 面试场景

系统部署了三个 Spring Boot 服务实例。

```text
                   Nginx
                     │
         ┌───────────┼───────────┐
         ▼           ▼           ▼
       JVM 1       JVM 2       JVM 3
         │           │           │
     synchronized synchronized synchronized
         │           │           │
         └───────────┼───────────┘
                     ▼
                   MySQL
```

`synchronized` 只能控制同一个 JVM 内竞争同一把锁的线程。

多个 JVM 中各自持有独立的锁对象，因此无法实现跨进程互斥。

Redis 分布式锁通过共享的 Redis Key，让多个服务实例竞争同一个资源。

```text
       JVM 1       JVM 2       JVM 3
         │           │           │
         └───────────┼───────────┘
                     ▼
              Redis 分布式锁
                     │
                 获得锁的线程
                     │
                     ▼
                   MySQL
```

---

### 8. 如何自己实现一个 Redis 分布式锁？

#### 第一版：SETNX

```redis
SETNX lock:order:1001 requestId
```

返回结果。

```text
1  获取锁成功
0  获取锁失败
```

#### 存在什么问题？

如果获取锁的线程突然宕机，没有执行释放锁操作，就可能导致死锁。

#### 第二版：增加过期时间

```redis
SETNX lock:order:1001 requestId

EXPIRE lock:order:1001 30
```

仍然存在问题。

如果执行完 SETNX 后应用宕机，EXPIRE 没有执行，锁仍然无法自动释放。

#### 第三版：原子加锁

```redis
SET lock:order:1001 uuid-001 NX PX 30000
```

| 参数 | 含义 |
|---|---|
| NX | Key 不存在时才设置 |
| PX | 毫秒级过期时间 |
| 30000 | 30 秒 |
| uuid-001 | 本次加锁的唯一标识 |

设置锁和过期时间由同一条命令完成。

#### Java 实现

```java
String lockKey = "lock:order:" + orderId;

String token = UUID.randomUUID().toString();

Boolean success = stringRedisTemplate
        .opsForValue()
        .setIfAbsent(
                lockKey,
                token,
                30,
                TimeUnit.SECONDS
        );

if (Boolean.TRUE.equals(success)) {

    try {
        // 执行业务逻辑
        createOrder();

    } finally {
        // 使用Lua安全释放锁
        unlock(lockKey, token);
    }
}
```

---

### 9. Redis 分布式锁为什么不能直接 DEL？

#### 面试场景

线程 A 获取了一把锁，过期时间为 30 秒。

但是业务实际执行了 40 秒。

```text
时间       线程 A                   线程 B

0秒        获取锁成功

30秒       锁自动过期

31秒                               获取锁成功

40秒       业务执行完成
           DEL 删除锁
                                   B 的锁被误删
```

此时线程 C 也可能获取锁，导致多个线程同时执行业务。

#### 解决方案：唯一标识 + Lua

释放锁前检查锁是否属于自己。

```lua
if redis.call('get', KEYS[1]) == ARGV[1] then
    return redis.call('del', KEYS[1])
else
    return 0
end
```

Java 实现。

```java
private void unlock(String key, String token) {

    String lua = """
        if redis.call('get', KEYS[1]) == ARGV[1] then
            return redis.call('del', KEYS[1])
        else
            return 0
        end
        """;

    DefaultRedisScript<Long> script =
            new DefaultRedisScript<>(lua, Long.class);

    stringRedisTemplate.execute(
            script,
            Collections.singletonList(key),
            token
    );
}
```

#### 面试追问：为什么不能先 GET 判断，再 DEL？

```java
if (token.equals(redisTemplate.opsForValue().get(key))) {
    redisTemplate.delete(key);
}
```

因为 GET 和 DEL 是两条独立命令。

```text
线程 A 执行 GET，确认是自己的锁
              │
          发生线程暂停
              │
           锁自动过期
              │
       线程 B 获取新的锁
              │
线程 A 恢复执行 DEL
              │
        误删线程 B 的锁
```

#### Lua 为什么能够保证原子性？

Redis 在执行 Lua 脚本期间，不会穿插执行其他客户端的普通命令。

因此检查锁标识和删除锁可以作为一个不可被其他命令打断的操作执行。

**注意，Lua 的原子执行不代表发生运行时异常后会自动回滚之前的写操作。**

---

### 10. Redis 锁过期了，业务还没执行完怎么办？

这是 Redisson 看门狗机制的核心问题。

#### Redisson 使用方式

```java
RLock lock = redissonClient.getLock(
        "lock:order:" + orderId
);

lock.lock();

try {
    createOrder();
} finally {
    if (lock.isHeldByCurrentThread()) {
        lock.unlock();
    }
}
```

#### Watchdog 看门狗原理

Redisson 在未显式指定租期的常规加锁方式下，会自动启动续期机制。

默认参数通常为以下数值。

```text
锁超时时间     30秒
续期间隔       约10秒
```

```text
时间轴

0s        获取锁，TTL = 30s
│
10s       自动续期，TTL 恢复为 30s
│
20s       自动续期，TTL 恢复为 30s
│
30s       自动续期，TTL 恢复为 30s
│
40s       业务执行完成，释放锁
```

后台定时任务会检查当前客户端是否仍然持有锁，满足条件时延长锁的有效期。

如果应用宕机，续期停止，锁最终自动过期。

#### 面试追问：所有 Redisson 加锁方式都会自动续期吗？

| 加锁方式 | 看门狗自动续期 |
|---|---|
| `lock.lock()` | 会 |
| `lock.tryLock()` | 成功后会 |
| `lock.tryLock(5, TimeUnit.SECONDS)` | 成功后会 |
| `lock.lock(30, TimeUnit.SECONDS)` | 不会 |
| `lock.tryLock(3, 30, TimeUnit.SECONDS)` | 不会 |

显式指定固定租期时，锁按照指定的时间过期。

#### 面试追问：看门狗能完全保证锁安全吗？

不能。

仍然可能发生以下情况。

- JVM 长时间 Full GC，续期任务无法执行。
- 网络中断，续期失败。
- Redis 主从切换，尚未复制的锁丢失。
- 业务线程暂停超过有效租期后重新恢复。

所以在核心业务中，还要结合数据库唯一索引、乐观锁、条件更新，必要时使用由受保护资源校验的递增令牌（Fencing Token）。

---

### 11. Redisson 如何实现可重入锁？

#### 什么是可重入？

同一个线程获取一把锁后，可以再次获取这把锁。

```java
public void methodA() {

    lock.lock();

    try {
        methodB();
    } finally {
        lock.unlock();
    }
}

public void methodB() {

    lock.lock();

    try {
        // 业务代码
    } finally {
        lock.unlock();
    }
}
```

如果锁不支持重入，线程可能会等待自己释放锁。

#### 底层原理

Redisson 的常规 RLock 使用 Redis Hash 记录持有者和重入次数。

```text
Key = lock:order:1001

Hash
┌─────────────────────────────┬───────┐
│ Field                       │ Value │
├─────────────────────────────┼───────┤
│ 客户端UUID:线程ID            │   2   │
└─────────────────────────────┴───────┘
```

#### 加锁核心逻辑（简化版）

```lua
if redis.call('exists', KEYS[1]) == 0
   or redis.call('hexists', KEYS[1], ARGV[1]) == 1
then
    redis.call('hincrby', KEYS[1], ARGV[1], 1)
    redis.call('pexpire', KEYS[1], ARGV[2])
    return 1
end

return 0
```

#### 释放锁过程

```text
第一次加锁    重入次数 = 1
第二次加锁    重入次数 = 2

第一次解锁    重入次数 = 1
第二次解锁    重入次数 = 0

删除锁并通知等待线程
```

Redisson 的常规阻塞锁还会使用 Redis 发布订阅机制通知等待者，并结合剩余租期等信息重新尝试获取锁。

---

## 第四部分：高并发秒杀实战

### 12. 10 万人抢购 100 件商品，如何防止超卖？

#### 错误实现

```java
Product product = productMapper.selectById(id);

if (product.getStock() > 0) {

    product.setStock(product.getStock() - 1);

    productMapper.updateById(product);

    orderMapper.insert(order);
}
```

假设只剩一件商品。

```text
线程 A                     线程 B

查询库存 = 1                查询库存 = 1

判断库存 > 0                判断库存 > 0

更新库存 = 0                更新库存 = 0

创建订单                    创建订单
```

最终库存为 0，但是创建了两个订单。

原因是查询库存、判断库存、扣减库存没有作为一个并发安全的整体执行。

#### 方案一：数据库条件更新

```sql
UPDATE product
SET stock = stock - 1
WHERE id = 1001
  AND stock > 0;
```

Java 实现。

```java
@Transactional
public void createOrder(Long productId) {

    int rows = productMapper.deductStock(productId);

    if (rows == 0) {
        throw new RuntimeException("库存不足");
    }

    orderMapper.insert(order);
}
```

#### 底层原理

InnoDB 对相同库存记录的并发更新会通过行锁进行协调。

后续更新在获得锁后，需要根据可更新的当前记录重新判断库存条件。

因此库存不会被这条 SQL 扣成负数。

但是大量请求集中更新同一行时，会产生严重的行锁竞争。

---

#### 方案二：Redis + Lua + MQ 异步下单

```text
                    10万用户
                       │
                       ▼
                  网关限流
                       │
                       ▼
                 Redis + Lua
              ┌────────────────┐
              │ 判断是否重复购买 │
              │ 判断库存是否充足 │
              │ 扣减预留库存     │
              │ 记录购买用户     │
              │ 写入订单消息     │
              └────────────────┘
                       │
                       ▼
                 Redis Stream
                       │
                       ▼
                   消费者
                       │
                       ▼
               MySQL 本地事务
              ┌────────────────┐
              │ 条件扣减库存     │
              │ 创建订单         │
              └────────────────┘
```

#### Redis 数据结构设计

```redis
SET seckill:{1001}:stock 100
```

```text
seckill:{1001}:stock     String  活动剩余库存

seckill:{1001}:users     Set     已抢购用户

seckill:{1001}:orders    Stream  订单消息
```

这里使用 `{1001}` 是为了确保这些 Key 在 Redis Cluster 中落入同一个哈希槽。

#### Lua 脚本

```lua
local stockKey = KEYS[1]
local userKey = KEYS[2]
local streamKey = KEYS[3]

local userId = ARGV[1]
local productId = ARGV[2]
local orderId = ARGV[3]

-- 1. 判断是否重复购买
if redis.call('SISMEMBER', userKey, userId) == 1 then
    return 2
end

-- 2. 判断库存
local stock = tonumber(redis.call('GET', stockKey))

if not stock or stock <= 0 then
    return 1
end

-- 3. 扣减预留库存
redis.call('DECR', stockKey)

-- 4. 记录购买用户
redis.call('SADD', userKey, userId)

-- 5. 写入订单消息
redis.call('XADD', streamKey, '*',
    'userId', userId,
    'productId', productId,
    'orderId', orderId)

return 0
```

返回值。

| 返回值 | 含义 |
|---|---|
| 0 | 抢购资格预留成功，等待创建订单 |
| 1 | 库存不足 |
| 2 | 重复购买 |

#### 为什么 Lua 能防止并发超卖？

假设库存只剩 1 件。

```text
线程 A                         线程 B

执行 Lua
  判断库存 = 1
  扣减库存 = 0
  记录用户
  添加消息
执行结束
                               执行 Lua
                                 判断库存 = 0
                                 返回库存不足
```

Redis 将脚本串行执行，其他请求不能在判断库存与扣减库存之间插入。

#### 面试追问：既然 DECR 是原子操作，为什么还要 Lua？

```java
Integer stock = getStock();

if (stock > 0) {
    redisTemplate.opsForValue().decrement(key);
}
```

DECR 自身具有原子性，但判断库存和扣减库存是多个操作。

多个线程仍然可能同时判断库存大于 0，然后分别扣减。

Lua 能够将判断、扣减、用户去重等操作放在一次脚本执行中。

---

### 13. Redis 扣减库存成功，MySQL 创建订单失败怎么办？

这是秒杀系统面试中非常重要的追问。

#### 可能出现的问题

| 异常情况 | 后果 |
|---|---|
| Redis 扣减成功，消息发送失败 | 库存被错误占用 |
| 消费者创建订单失败 | 用户抢购成功却没有订单 |
| MQ 重复投递 | 重复下单 |
| 用户一直不支付 | 库存长期被占用 |
| Redis 主从切换丢数据 | 库存、用户记录和消息可能丢失 |

#### 解决方案一：消息可靠消费

Redis Stream 使用消费者组。

消息处理成功并提交数据库事务后，再执行 XACK。

如果消费者宕机，消息会保留在 Pending 列表中，可以通过其他消费者重新认领处理。

#### 解决方案二：数据库唯一索引保证幂等

```sql
CREATE UNIQUE INDEX uk_activity_user
ON seckill_order(activity_id, user_id);
```

订单 ID 也需要唯一约束。

即使消息被重复消费，同一个用户在同一活动中也只能成功创建一个订单。

#### 解决方案三：库存补偿

```text
预扣库存成功
      │
创建订单失败
      │
   可以重试？
   /        \
  是         否
  │          │
重试创建     确认订单未创建
             │
          补偿库存
             │
          恢复购买资格
```

补偿本身也必须保证幂等，避免重复增加库存。

#### 解决方案四：订单超时关闭

订单创建后 15 分钟未支付，通过延迟消息或定时扫描触发关闭订单。

```sql
UPDATE orders
SET status = 'CLOSED'
WHERE id = ?
  AND status = 'UNPAID';
```

只有状态更新成功的请求才能继续执行对应的库存恢复流程。

#### 需要特别注意

前面的 Lua 脚本是核心逻辑示例。Redis 脚本发生运行时错误时不会自动回滚，例如 XADD 执行失败，之前的库存扣减仍可能保留。

生产环境还需要进行 Key 类型检查、容量管理、消息持久化、数据库兜底以及库存对账。

**Redis 负责高并发流量过滤与库存预留，数据库负责最终业务正确性。**

---

## 第五部分：Redis 数据结构业务实战

### 14. 如何使用 Redis 实现排行榜？ZSet 为什么使用跳表？

#### 面试场景

实现一个游戏积分排行榜。

要求支持以下操作。

- 增加用户积分
- 查询排行榜前 10 名
- 查询用户个人排名
- 查询用户当前积分

#### Redis 实现

```redis
ZADD game:rank 100 user1
ZADD game:rank 300 user2
ZADD game:rank 200 user3
```

增加积分。

```redis
ZINCRBY game:rank 50 user1
```

查询前 10 名。

```redis
ZREVRANGE game:rank 0 9 WITHSCORES
```

查询个人排名。

```redis
ZREVRANK game:rank user1
```

排名从 0 开始，业务展示时通常加 1。

查询积分。

```redis
ZSCORE game:rank user1
```

#### Java 实现

```java
stringRedisTemplate.opsForZSet()
        .incrementScore("game:rank", "user1", 50);
```

```java
Set<ZSetOperations.TypedTuple<String>> ranking =
        stringRedisTemplate.opsForZSet()
                .reverseRangeWithScores(
                        "game:rank", 0, 9
                );
```

#### 底层原理

规模较大的 ZSet 通常由两种结构共同实现。

```text
                    ZSet
                     │
          ┌──────────┴──────────┐
          ▼                     ▼
       哈希表                  跳表
          │                     │
    根据用户查积分           按积分排序
       O(1)                O(logN)
```

##### 跳表结构

```text
第3层   10 ----------------------------> 90
        │                                │
第2层   10 ----------> 40 -------------> 90
        │              │                 │
第1层   10 ---> 20 --> 40 ---> 60 -----> 90
        │       │      │       │         │
第0层   10 ---> 20 --> 40 ---> 60 --> 80 --> 90
```

查找 80 时，可以从高层开始向右跳跃，无法继续前进时再下降一层。

通过多层索引减少遍历次数。

#### 面试追问：为什么使用跳表，不使用红黑树？

| 对比项 | 跳表 | 红黑树 |
|---|---|---|
| 查询 | 平均 O(logN) | O(logN) |
| 插入删除 | 平均 O(logN) | O(logN) |
| 范围查询 | 沿底层链表遍历 | 可以通过中序遍历实现 |
| 维护方式 | 随机层高 | 旋转、重新着色 |
| 实现复杂度 | 相对简单 | 相对复杂 |

Redis 排行榜业务需要大量范围查询、排名查询和有序遍历，跳表比较适合这些需求。

Redis 跳表还维护了 span（跨度），可以在查找过程中累计跨越的节点数量，从而计算排名。

---

### 15. 如何使用 Redis 实现用户点赞、取消点赞、共同关注？

使用 Set。

#### 点赞

```redis
SADD article:like:1001 2001
```

#### 取消点赞

```redis
SREM article:like:1001 2001
```

#### 判断是否点赞

```redis
SISMEMBER article:like:1001 2001
```

#### 获取点赞数量

```redis
SCARD article:like:1001
```

#### 获取共同关注

```redis
SADD follow:1001 1 2 3 4

SADD follow:1002 3 4 5 6

SINTER follow:1001 follow:1002
```

结果为 3、4。

#### 底层原理

Set 的特点是元素具有唯一性。

相同用户重复点赞，不会在 Set 中出现两条相同记录。

#### 面试追问：一篇文章有 1000 万点赞怎么办？

单个 Set 可能变成大 Key 和热 Key。

可以按照用户 ID 进行分桶。

```java
int bucket = Math.floorMod(userId, 128);

String key = "article:like:" + articleId
        + ":" + bucket;
```

```text
article:like:1001:0
article:like:1001:1
article:like:1001:2
...
article:like:1001:127
```

每次判断用户是否点赞，只查询对应的分桶。

点赞总量可以异步聚合，也可以单独维护计数器并定期校准。

---

### 16. 如何使用 Redis 实现用户连续签到？

使用 Bitmap。

#### 业务场景

记录用户每个月的签到情况。

```text
日期   1 2 3 4 5 6 7 8 9 10

签到   1 1 1 0 1 1 1 1 0 1
```

每一天使用一个二进制位表示。

#### Redis 命令

12 月 1 日签到。

```redis
SETBIT sign:1001:202612 0 1
```

12 月 2 日签到。

```redis
SETBIT sign:1001:202612 1 1
```

查询是否签到。

```redis
GETBIT sign:1001:202612 0
```

统计签到天数。

```redis
BITCOUNT sign:1001:202612
```

#### Java 实现

```java
LocalDate now = LocalDate.now();

String key = "sign:" + userId + ":"
        + now.format(DateTimeFormatter.ofPattern("yyyyMM"));

int offset = now.getDayOfMonth() - 1;

stringRedisTemplate.opsForValue()
        .setBit(key, offset, true);
```

#### 如何统计连续签到天数？

假设今天是 10 号。

```redis
BITFIELD sign:1001:202612 GET u10 0
```

读取从月初到今天的签到位。

```text
1110111101
```

最低位对应今天，从低位向高位统计连续的 1。

```java
int count = 0;

while ((num & 1L) == 1L) {
    count++;
    num >>>= 1;
}
```

如果需要跨月计算，还需要继续读取上个月的数据。

#### 底层原理

Bitmap 基于 Redis String 实现，通过二进制位操作压缩存储空间。

一个用户一年 365 天签到记录，理论位数据仅需要约 46 字节。

实际使用还要计算 Key、Redis 对象以及内存分配等额外开销。

---

### 17. 如何统计网站一天有多少独立访客 UV？

如果有 1 亿个用户，使用 Set 存储全部用户 ID，可能消耗大量内存。

如果允许一定的统计误差，可以使用 HyperLogLog。

```redis
PFADD uv:20261213 user1

PFADD uv:20261213 user2

PFADD uv:20261213 user1
```

统计去重人数。

```redis
PFCOUNT uv:20261213
```

合并多天 UV。

```redis
PFMERGE uv:week uv:20261212 uv:20261213
```

#### 底层原理

HyperLogLog 通过哈希值中连续零位等概率特征，估算集合中不同元素的数量。

它无需保存每一个用户 ID。

Redis HyperLogLog 的主要特点。

- 单个密集表示约 12 KB。
- 标准误差约 0.81%。
- 支持基数统计和合并。
- 无法查询某个具体用户是否存在。

#### 如何选择数据结构？

| 业务需求 | Redis 数据结构 |
|---|---|
| 精确统计人数 | Set |
| 海量 UV 近似统计 | HyperLogLog |
| 用户签到 | Bitmap |
| 判断数据是否可能存在 | Bloom Filter |
| 积分排行榜 | ZSet |
| 点赞、共同好友 | Set |
| 商品缓存 | String、Hash |
| 消息队列 | Stream |

---

## 第六部分：Redis 接口限流实战

### 18. 如何限制一个用户一分钟只能请求 100 次接口？

#### 方案一：固定窗口计数器

使用 INCR 和 EXPIRE。

```lua
local count = redis.call('INCR', KEYS[1])

if count == 1 then
    redis.call('EXPIRE', KEYS[1], 60)
end

if count > 100 then
    return 0
end

return 1
```

#### 底层原理

Redis INCR 是原子操作。

每次请求将计数器加 1，第一次请求设置 60 秒过期。

通过 Lua 保证计数与首次设置过期时间不会被其他命令打断。

#### 面试追问：固定窗口有什么问题？

存在临界时间突发问题。

假设两个连续窗口的分界点位于 12:01:00。

```text
12:00:59   请求100次
12:01:00   请求100次
```

短短两秒内可能通过 200 个请求。

---

#### 方案二：ZSet 滑动窗口

每次请求都记录请求时间。

```text
当前时间 12:01:30

有效窗口

12:00:30 ├──────────────────────────┤ 12:01:30
              ↑    ↑    ↑    ↑
             请求1 请求2 请求3 请求4
```

每次请求执行以下操作。

1. 删除窗口之外的请求记录。
2. 统计当前窗口内请求数量。
3. 判断是否超过限流阈值。
4. 未超过则添加当前请求。

#### Lua 实现

```lua
local key = KEYS[1]

local now = tonumber(ARGV[1])
local window = tonumber(ARGV[2])
local limit = tonumber(ARGV[3])
local requestId = ARGV[4]

-- 删除窗口之外的数据
redis.call(
    'ZREMRANGEBYSCORE',
    key,
    '-inf',
    now - window
)

-- 获取当前窗口数量
local count = redis.call('ZCARD', key)

if count >= limit then
    return 0
end

-- 添加当前请求
redis.call('ZADD', key, now, requestId)

-- 设置过期时间
redis.call('PEXPIRE', key, window)

return 1
```

这里时间单位为毫秒，requestId 应保证唯一，多实例环境还要保证时间来源一致。

#### 为什么不能直接使用时间戳作为 member？

同一毫秒内可能有多个请求。

如果 member 相同，ZSet 会更新已有元素，导致请求数量统计偏少。

因此应使用唯一请求 ID 作为 member，时间戳作为 score。

---

#### 方案三：令牌桶算法

```text
            每秒产生10个令牌
                    │
                    ▼
             ┌────────────┐
             │  ● ● ● ●   │
             │  ● ● ● ●   │
             │  ● ●       │
             └────────────┘
                    │
                 获取令牌
                 /      \
               成功      失败
                │         │
             允许访问    拒绝请求
```

令牌按照固定速率产生，桶有最大容量。

允许系统在短时间内处理一定数量的突发请求。

#### 三种算法对比

| 算法 | 优点 | 缺点 | 适用场景 |
|---|---|---|---|
| 固定窗口 | 简单、内存小 | 临界突发 | 普通接口 |
| 滑动窗口 | 时间范围控制精确 | 需要保存请求记录 | 短信、验证码 |
| 令牌桶 | 允许合理突发 | 实现稍复杂 | 网关、开放 API |
| 漏桶 | 输出速率平稳 | 突发请求需要排队或拒绝 | 下游流量整形 |

---

## 第七部分：Redis 内存管理与线上优化

### 19. Redis 设置了过期时间，到时间一定会被立即删除吗？

不会。

Redis 主要通过两种机制清理过期 Key。

#### ① 惰性删除

访问 Key 时，判断 Key 是否过期。

```text
GET product:1001
        │
        ▼
    是否已过期
     /       \
    是        否
    │         │
删除并返回空   返回数据
```

优点是减少不必要的 CPU 消耗。

缺点是长期没有被访问的过期 Key 可能暂时占用内存。

#### ② 定期删除

Redis 周期性地从设置了过期时间的 Key 中进行抽样，检查并清理已过期的数据。

当过期比例较高时，可能继续清理，同时受到时间预算限制。

#### 为什么不为每一个 Key 单独创建定时器？

如果存在几千万个带过期时间的 Key，维护和触发大量独立定时任务会带来较高的时间和空间开销。

尤其是大量 Key 同时过期时，容易增加延迟。

---

### 20. Redis 内存满了怎么办？LRU 和 LFU 有什么区别？

过期删除和内存淘汰是两套不同机制。

- 过期删除处理已经达到过期时间的数据。
- 内存淘汰处理达到 `maxmemory` 限制时的内存压力。

#### Redis 常见的八种内存淘汰策略

| 策略 | 含义 |
|---|---|
| noeviction | 不主动淘汰，可能增加内存的写命令报错 |
| allkeys-lru | 从所有 Key 中淘汰最近较少使用的数据 |
| allkeys-lfu | 从所有 Key 中淘汰访问频率较低的数据 |
| allkeys-random | 从所有 Key 中随机淘汰 |
| volatile-lru | 从设置过期时间的 Key 中按 LRU 淘汰 |
| volatile-lfu | 从设置过期时间的 Key 中按 LFU 淘汰 |
| volatile-random | 从设置过期时间的 Key 中随机淘汰 |
| volatile-ttl | 优先淘汰剩余过期时间较短的 Key |

#### LRU 原理

Least Recently Used，最近最少使用。

```text
Key A    1秒前访问
Key B    10秒前访问
Key C    2小时前访问
```

LRU 更倾向于淘汰 C。

#### LFU 原理

Least Frequently Used，最不经常使用。

```text
Key A    访问10000次
Key B    访问500次
Key C    访问2次
```

LFU 更倾向于淘汰 C。

#### 面试追问：Redis 的 LRU 是标准 LRU 吗？

Redis 使用近似 LRU。

传统 LRU 通常使用 HashMap + 双向链表实现，需要持续维护全局访问顺序。

Redis 通过记录对象访问时间、随机抽样和维护候选淘汰池，选择近似最久未使用的数据，降低额外维护成本。

LFU 则使用概率计数和时间衰减机制，避免历史热点永久保留。

#### 项目中如何选择？

- 纯缓存业务可以考虑 `allkeys-lru` 或 `allkeys-lfu`。
- 热点长期稳定时，可以重点评估 LFU。
- 分布式锁、库存预留、消息队列等关键数据，建议与普通缓存隔离部署，并根据业务要求选择 `noeviction` 等策略。

否则锁可能在未到期时被内存淘汰。

---

### 21. 什么是大 Key？线上怎么排查和解决？

#### 业务场景

```text
一个 String 存储 50 MB JSON

一个 Hash 存储 100 万个商品

一个 Set 存储 1000 万个用户

一个 ZSet 存储 2000 万条排行榜数据
```

大 Key 的判断应结合对象大小、成员数量和实际操作耗时。

#### 大 Key 的危害

- 主线程执行命令耗时增加。
- 网络带宽被大量占用。
- 客户端反序列化耗时增加。
- 数据迁移和主从同步压力增加。
- 删除大型集合可能造成阻塞。
- 集群节点内存分布不均。

#### 如何排查？

```bash
redis-cli --bigkeys
```

```bash
redis-cli --memkeys
```

查看某个 Key 的内存占用。

```redis
MEMORY USAGE product:list
```

查看集合元素数量。

```redis
HLEN product:hash

SCARD user:set

ZCARD game:rank

LLEN order:list
```

生产环境扫描需要控制频率，避免给实例增加明显负载。

#### 解决方案

##### ① 拆分大 Key

```text
原来

product:all

拆分后

product:bucket:0
product:bucket:1
product:bucket:2
...
product:bucket:127
```

##### ② 分批查询

避免直接读取整个大型集合。

```redis
HSCAN product:hash 0 COUNT 100
```

```redis
SSCAN user:set 0 COUNT 100
```

##### ③ 使用 UNLINK 异步删除

```redis
UNLINK product:bigkey
```

#### DEL 和 UNLINK 的区别

```text
DEL 默认行为

主线程移除 Key
      │
主线程释放复杂对象内存
      │
可能阻塞后续请求
```

```text
UNLINK

主线程移除 Key
      │
复杂对象交给后台线程释放
      │
主线程继续处理请求
```

UNLINK 可以明显降低大型集合释放内存时对主线程的影响。

---

### 22. 什么是热 Key？Redis Cluster 能解决热 Key 吗？

#### 面试场景

Redis Cluster 有 6 个主节点。

某个热门商品的 Key 每秒访问 10 万次。

```text
Redis 节点1     1000 QPS
Redis 节点2     1200 QPS
Redis 节点3   100000 QPS
Redis 节点4      900 QPS
Redis 节点5     1100 QPS
Redis 节点6     1300 QPS
```

虽然集群整体资源充足，但是单个节点已经成为瓶颈。

#### 为什么 Cluster 无法直接解决单个热 Key？

Redis Cluster 按 Key 的哈希槽分配数据。

同一个 Key 通常只属于一个主节点。

增加节点能够分散不同 Key 的压力，单个热 Key 仍然集中在其所属节点上。

#### 解决方案一：本地缓存

```text
用户请求
    │
    ▼
Caffeine
    │
    ▼
 Redis
    │
    ▼
 MySQL
```

热点数据可以缓存在应用 JVM 中，设置较短的 TTL，并配合主动失效机制。

#### 解决方案二：热点 Key 多副本

```text
product:1001:0
product:1001:1
product:1001:2
product:1001:3
```

读取时随机选择副本。

```java
int index = ThreadLocalRandom.current().nextInt(4);

String key = "product:1001:" + index;
```

需要确保副本实际分布在不同节点，并处理多个副本之间的更新一致性。

适用于读多写少的热点缓存。

#### 解决方案三：从节点分担读请求

从节点可以承担允许一定复制延迟的读请求。

#### 大 Key 和热 Key 区别

| 对比 | 大 Key | 热 Key |
|---|---|---|
| 核心问题 | 数据量过大 | 访问量过高 |
| 主要影响 | 内存、网络、阻塞 | CPU、网络、单节点压力 |
| 解决方向 | 拆分、分页、异步删除 | 本地缓存、多副本、读扩展 |

---

## 第八部分：Redis 持久化与高可用

### 23. Redis 宕机后数据会丢失吗？RDB 和 AOF 有什么区别？

Redis 支持两种主要持久化机制。

#### RDB 快照

将某个时间点的内存数据生成快照文件。

```text
10:00    生成 RDB 快照
  │
10:01    写入数据 A
  │
10:02    写入数据 B
  │
10:03    Redis 宕机
```

如果只有 10:00 的快照，恢复时可能丢失之后的数据。

#### RDB 底层原理

执行 BGSAVE 时。

```text
                Redis 主进程
                     │
                    fork
                 /        \
                ▼          ▼
             主进程       子进程
                │          │
           继续处理请求    写入 RDB
```

#### 面试追问：fork 会直接复制全部内存吗？

主要使用操作系统的写时复制机制（Copy On Write，COW）。

```text
刚 fork 时

主进程 ──┐
         ├──► 共享物理内存页
子进程 ──┘
```

当主进程修改某个内存页时，操作系统才为修改创建独立副本。

```text
主进程 ─────► 修改后的内存页

子进程 ─────► 原来的内存页
```

这样子进程能够读取 fork 时刻的数据视图。

但 fork 本身需要复制页表，数据量大时可能造成停顿。快照期间大量写入也可能显著增加物理内存占用。

---

#### AOF 日志

AOF 通过记录写操作来恢复数据。

```redis
SET user:1 Tom

INCR stock

HSET product:1 price 100
```

Redis 重启时，可以通过加载 AOF 文件恢复数据。

#### AOF 三种刷盘策略

| 策略 | 原理 | 风险 |
|---|---|---|
| always | 每批写操作后执行同步刷盘 | 性能开销较高 |
| everysec | 通常每秒后台刷盘一次 | 正常情况下可能丢失约 1 秒数据 |
| no | 由操作系统负责刷盘时机 | 数据丢失窗口更大 |

#### 面试追问：AOF 文件越来越大怎么办？

通过 AOF Rewrite 重写。

例如历史写入记录。

```redis
SET count 1
INCR count
INCR count
INCR count
INCR count
```

当前最终结果为 5。

重写后只需要以等价方式保存当前状态，例如。

```redis
SET count 5
```

AOF 重写根据当前数据生成新的基础文件，无需逐条合并旧日志。

Redis 7 引入了多部件 AOF 管理机制，包括基础文件、增量文件和清单文件。

#### RDB 和 AOF 对比

| 对比 | RDB | AOF |
|---|---|---|
| 存储方式 | 数据快照 | 写操作日志等 |
| 恢复速度 | 通常较快 | 取决于日志量和基础文件格式 |
| 数据安全性 | 取决于快照周期 | 取决于刷盘策略 |
| 文件大小 | 通常较小 | 通常较大 |
| 适用场景 | 备份、快速恢复 | 降低数据丢失风险 |

生产中可以结合 AOF 和 RDB，并使用 AOF 的 RDB 格式基础文件实现混合持久化。

---

### 24. Redis 主从复制的底层原理是什么？

#### 架构

```text
                 Master
                /      \
               ▼        ▼
           Replica1   Replica2
```

主节点处理写入，从节点复制主节点的数据。

#### 全量同步

```text
主节点                           从节点

                PSYNC
        ◄──────────────────────

             FULLRESYNC
        ──────────────────────►

生成 RDB 快照或快照数据流

              发送快照
        ──────────────────────►

                              加载快照

        同步快照期间的增量命令
        ──────────────────────►

                              持续复制
```

#### 增量同步

如果从节点只是短暂断开连接，重新连接后可以尝试进行增量同步。

主要依赖三个信息。

- 复制 ID（Replication ID）
- 复制偏移量（Offset）
- 复制积压缓冲区（Replication Backlog）

```text
复制积压缓冲区

1000 ├──────────────────────────────┤ 2000

               ↑
         从节点已收到1500

需要补发1501～2000的数据
```

如果所需数据仍在复制积压缓冲区中，并且复制历史能够匹配，就能进行部分重同步。

否则需要重新进行全量同步。

#### 面试追问：Redis 主从复制是同步还是异步？

默认是异步复制。

```text
客户端写入
    │
    ▼
Master 写入成功
    │
    ├────► 返回客户端成功
    │
    └────► 异步复制到 Replica
```

如果主节点确认写入后，在复制完成之前发生故障，新主节点可能缺失刚才的数据。

这也是 Redis 分布式锁在主从切换时可能出现多个持有者的原因。

---

### 25. Redis 哨兵如何实现自动故障转移？

#### 架构

```text
        Sentinel1  Sentinel2  Sentinel3
             \        │        /
              \       │       /
                  Master
                 /      \
                ▼        ▼
            Replica1  Replica2
```

#### 第一步：主观下线

某个 Sentinel 在规定时间内无法从主节点获得有效响应，认为主节点已经故障。

称为 SDOWN。

#### 第二步：客观下线

多个 Sentinel 交换检测结果，达到配置的 quorum 数量。

主节点进入 ODOWN 状态。

#### 第三步：选举故障转移负责人

哨兵通过投票选举出负责执行本次故障转移的 Sentinel。

故障转移授权需要满足多数派等要求。

#### 第四步：选择新的主节点

优先过滤不适合提升的从节点，再综合以下因素进行选择。

1. replica-priority 优先级。
2. 复制偏移量，数据越新越优先。
3. Run ID 等条件用于最终选择。

#### 第五步：完成故障转移

```text
原来

          Master（故障）
           /        \
          ▼          ▼
      Replica1    Replica2


切换后

          Replica1
         （新Master）
              │
              ▼
           Replica2
```

旧主节点恢复后，通常会被重新配置为新主节点的从节点。

#### 面试追问：哨兵能解决什么问题？

哨兵主要解决主节点故障检测和自动故障转移问题。

如果单个主节点的内存容量或者写入能力已经达到瓶颈，就需要考虑 Redis Cluster。

---

### 26. Redis Cluster 为什么是 16384 个槽？

Redis Cluster 将整个键空间划分为 16384 个哈希槽。

```text
                 16384 个槽

Master A       0 ～ 5460

Master B    5461 ～ 10922

Master C   10923 ～ 16383
```

Key 的槽位计算公式。

```text
slot = CRC16(key) % 16384
```

如果存在有效的 Hash Tag，则使用对应的大括号内部内容计算槽位。

#### 为什么这样设计？

槽是数据迁移和分片的基本单位。

增加节点时可以迁移部分槽，无需让大量 Key 按新的节点数量重新计算归属。

选择 16384 个槽还考虑了集群通信开销。

每个节点可以用位图表示槽归属。

```text
16384 bit = 2048 Byte = 2 KB
```

如果使用 65536 个槽。

```text
65536 bit = 8192 Byte = 8 KB
```

16384 个槽在分片粒度和集群通信开销之间取得了平衡。

#### 面试追问：Cluster 为什么执行 Lua 会出现 CROSSSLOT？

例如。

```redis
stock:1001
users:1001
orders:1001
```

三个 Key 可能位于不同的哈希槽。

Redis Cluster 中，一个涉及多个 Key 的 Lua 脚本通常要求这些 Key 属于同一个槽。

可以使用 Hash Tag。

```redis
stock:{1001}
users:{1001}
orders:{1001}
```

Redis 根据 `1001` 计算槽位，因此它们会落入相同槽中。

#### MOVED 和 ASK 有什么区别？

| 重定向 | 含义 |
|---|---|
| MOVED | 客户端需要更新对应槽的路由信息 |
| ASK | 槽正在迁移，客户端临时向目标节点发送本次请求 |

---

## 第九部分：Redis 事务与消息队列

### 27. Redis 事务和 MySQL 事务有什么区别？支持回滚吗？

Redis 事务的常用命令。

```redis
MULTI

SET product:price 100

DECR product:stock

EXEC
```

执行 MULTI 后，命令进入事务队列。

执行 EXEC 时，事务内的命令按顺序集中执行，中间不会插入其他客户端的普通命令。

#### 面试追问：执行过程中出现异常怎么办？

```redis
MULTI

SET age abc

INCR age

SET name Tom

EXEC
```

执行结果。

```text
SET age abc    成功

INCR age       失败，因为abc不能转换为整数

SET name Tom   成功
```

之前成功的写入不会自动回滚。

如果是命令入队阶段发现语法等错误，则可能导致整个事务在 EXEC 时被拒绝执行。

#### WATCH 原理

WATCH 提供类似乐观锁的机制。

```redis
WATCH stock

GET stock

MULTI

DECR stock

EXEC
```

如果其他客户端在 WATCH 后、EXEC 前修改了被监视的 Key，那么本次 EXEC 会中止，客户端可以重新读取后重试。

#### Redis 事务与 Lua 对比

| 特性 | Redis 事务 | Lua | MySQL 事务 |
|---|---|---|---|
| 隔离其他命令插入 | 支持 | 支持 | 依赖隔离级别和锁 |
| 服务端条件判断 | 不方便 | 支持 | 支持 |
| 运行时错误自动整体回滚 | 不支持 | 不支持 | 支持事务回滚机制 |
| 适用场景 | 批量顺序执行 | 库存、限流、锁 | 核心业务数据变更 |

---

### 28. Redis 能做消息队列吗？为什么选择 Stream？

Redis 有三种常见消息实现方式。

| 特性 | List | Pub/Sub | Stream |
|---|---|---|---|
| 消息保存 | 支持 | 不保存历史消息 | 支持 |
| 消费者组 | 无原生消费者组 | 不支持 | 支持 |
| ACK 确认 | 需自行实现 | 不支持 | 支持 |
| 离线后消费历史消息 | 可以 | 不可以 | 可以 |
| 消息回溯 | 能力有限 | 不支持 | 支持 |

#### Stream 实现消息队列

创建消费者组。

```redis
XGROUP CREATE order:stream group1 0 MKSTREAM
```

发送消息。

```redis
XADD order:stream * orderId 1001 userId 2001
```

读取新消息。

```redis
XREADGROUP GROUP group1 consumer1 COUNT 10 BLOCK 2000 STREAMS order:stream >
```

消费成功后确认。

```redis
XACK order:stream group1 1730000000000-0
```

实际需要使用读取到的消息 ID。

#### 面试追问：消费者读取消息后突然宕机怎么办？

Stream 通过 PEL（Pending Entries List）记录已投递但尚未确认的消息。

```text
订单消息
    │
    ▼
消费者读取
    │
    ▼
进入 Pending 列表
    │
    ├── 消费成功 ──► XACK
    │
    └── 消费失败 ──► 重新认领并处理
```

可以通过以下命令查看和处理。

```redis
XPENDING order:stream group1
```

```redis
XAUTOCLAIM order:stream group1 consumer2 60000 0-0 COUNT 10
```

但是 Stream 仍然需要结合持久化、主从复制、消息保留策略以及业务幂等，才能构建可靠的消息处理流程。

---

## 第十部分：线上故障排查

### 29. 线上 Redis 突然变慢，你会如何排查？

这是中高级 Java 面试非常喜欢问的开放题。

建议按照下面的顺序进行排查。

```text
                 Redis 接口变慢
                       │
          ┌────────────┴────────────┐
          ▼                         ▼
      服务端执行慢              客户端访问慢
          │                         │
     ┌────┼────┐              ┌─────┼─────┐
     ▼    ▼    ▼              ▼     ▼     ▼
   慢命令 大Key 内存          网络 连接池 JVM GC
```

#### 第一步：查看慢查询

```redis
SLOWLOG GET 20
```

```redis
SLOWLOG LEN
```

重点检查下面这些命令。

```redis
KEYS *
HGETALL
SMEMBERS
LRANGE key 0 -1
ZRANGE key 0 -1
```

还有循环次数过多的 Lua 脚本。

注意，SLOWLOG 主要记录命令执行耗时，不包含完整的客户端网络往返时间。

#### 第二步：查看 Redis 运行状态

```redis
INFO memory

INFO stats

INFO clients

INFO cpu

INFO persistence

INFO replication

INFO commandstats
```

重点关注以下指标。

| 指标 | 含义 |
|---|---|
| used_memory | Redis 已使用内存 |
| used_memory_rss | 进程实际驻留内存 |
| mem_fragmentation_ratio | 内存碎片相关比率 |
| connected_clients | 客户端连接数 |
| blocked_clients | 阻塞等待的客户端数量 |
| evicted_keys | 被内存淘汰的 Key 数量 |
| expired_keys | 过期 Key 数量 |
| keyspace_hits | 命中次数 |
| keyspace_misses | 未命中次数 |
| instantaneous_ops_per_sec | 每秒处理命令数量 |
| latest_fork_usec | 最近一次 fork 耗时 |

缓存命中率计算公式。

```text
命中率 = hits / (hits + misses)
```

生产中通常使用一段时间内的指标增量进行计算。

#### 第三步：排查大 Key 和热 Key

```bash
redis-cli --bigkeys
```

```bash
redis-cli --hotkeys
```

`--hotkeys` 依赖 LFU 相关淘汰策略提供的访问频率信息。

#### 第四步：排查持久化

检查是否正在进行以下操作。

- BGSAVE
- AOF Rewrite
- 大量 AOF 刷盘
- 全量主从同步
- fork 引发的延迟
- 写时复制造成的内存压力

#### 第五步：排查应用与网络

Spring Boot 项目还需要查看。

- Redis 连接池等待时间
- Lettuce、Jedis 客户端配置
- 网络延迟与带宽
- JVM Full GC
- 序列化和反序列化耗时
- 请求超时和重试次数
- 是否存在大量串行 Redis 请求

#### 面试追问：Redis 命令执行很快，为什么接口还是很慢？

假设一次 Redis 网络往返耗时为 1ms。

```java
for (Long id : ids) {
    redisTemplate.opsForValue().get("product:" + id);
}
```

循环查询 1000 次，仅网络往返就可能累计到 1000ms。

可以使用批量查询或 Pipeline。

```java
List<String> keys = ids.stream()
        .map(id -> "product:" + id)
        .toList();

List<String> products =
        stringRedisTemplate.opsForValue()
                .multiGet(keys);
```

Cluster 环境下还需要考虑跨槽命令限制和客户端拆分能力。

---

### 30. Pipeline 为什么能够提高 Redis 性能？

普通请求模式。

```text
客户端                         Redis

GET A ───────────────────────►
      ◄─────────────────────── A

GET B ───────────────────────►
      ◄─────────────────────── B

GET C ───────────────────────►
      ◄─────────────────────── C
```

每次请求都需要等待响应。

Pipeline 模式。

```text
客户端                         Redis

GET A ───────────────────────►
GET B ───────────────────────►
GET C ───────────────────────►

      ◄─────────────────────── A
      ◄─────────────────────── B
      ◄─────────────────────── C
```

#### 底层原理

客户端连续发送多个命令，无需每发送一条命令都等待前一条命令返回。

主要减少以下开销。

- 网络往返等待
- 系统调用次数
- 网络数据包处理开销

#### 面试追问：Pipeline 和 Lua 有什么区别？

| 对比 | Pipeline | Lua |
|---|---|---|
| 主要目的 | 提升批量操作性能 | 实现服务端原子业务逻辑 |
| 原子执行 | 不保证 | 保证执行期间不被其他普通命令打断 |
| 条件判断 | 客户端处理 | 服务端处理 |
| 是否支持自动回滚 | 不支持 | 不支持 |
| 常见业务 | 批量缓存读写 | 秒杀、限流、分布式锁 |

Pipeline 应该合理分批，避免一次性发送过多命令导致客户端和 Redis 响应缓冲区占用过大。

---

## 十一、综合项目面试题

### 假如让你设计一个支持高并发的电商系统，Redis 会用在哪些地方？

可以按照下面的架构回答。

```text
                         用户请求
                            │
                            ▼
                     Gateway 网关
                     Redis 接口限流
                            │
            ┌───────────────┼───────────────┐
            ▼               ▼               ▼
         商品服务          订单服务          用户服务
            │               │               │
       Caffeine缓存      Redis分布式锁      登录Token
            │               │               │
       Redis商品缓存     Lua库存预扣        Bitmap签到
            │               │               │
       Bloom过滤器       Stream/MQ         Set关注关系
            │               │               │
            └───────────────┼───────────────┘
                            ▼
                          MySQL
                            │
                          Binlog
                            │
                           Canal
                            │
                            ▼
                       缓存失效处理
```

#### 业务与技术对应关系

| 业务 | Redis 技术 | 核心原理 |
|---|---|---|
| 商品详情 | String | Cache Aside |
| 热门商品 | Caffeine + Redis | 多级缓存 |
| 不存在商品查询 | Bloom Filter | 位数组与多哈希 |
| 缓存重建 | Redisson | 分布式互斥 |
| 商品价格修改 | 删除缓存 + MQ | 最终一致性 |
| 秒杀扣减 | Lua | 原子执行 |
| 一人一单 | Set + 唯一索引 | 去重与幂等 |
| 异步下单 | Stream | 消费者组与 ACK |
| 登录认证 | String + TTL | 会话管理 |
| 排行榜 | ZSet | 跳表与哈希表 |
| 用户签到 | Bitmap | 位运算 |
| 用户点赞 | Set | 元素唯一性 |
| UV 统计 | HyperLogLog | 概率基数估算 |
| 接口限流 | ZSet + Lua | 滑动窗口 |
| 高可用 | Sentinel | 故障检测与自动切换 |
| 水平扩展 | Cluster | 哈希槽分片 |

---

## 十二、面试官最喜欢的连续追问

面试准备时建议重点练习下面五条追问链，直到每一步都能解释清楚。

#### 第一条：缓存一致性

```text
项目中为什么使用 Redis？
    ↓
Redis 和 MySQL 如何保证一致性？
    ↓
为什么删除缓存，不直接更新缓存？
    ↓
为什么先更新数据库？
    ↓
删除缓存失败怎么办？
    ↓
事务未提交就删除缓存怎么办？
    ↓
并发查询把旧数据重新写回怎么办？
    ↓
Canal 如何监听 Binlog？
    ↓
如何保证消息不会重复处理？
    ↓
能不能保证强一致性？
```

#### 第二条：分布式锁

```text
为什么 synchronized 不够用？
    ↓
如何使用 Redis 实现分布式锁？
    ↓
为什么 SETNX 和 EXPIRE 不能分开？
    ↓
为什么释放锁需要 UUID？
    ↓
为什么释放锁需要 Lua？
    ↓
业务没执行完锁过期怎么办？
    ↓
Watchdog 如何自动续期？
    ↓
Redisson 如何实现可重入？
    ↓
Full GC 导致续期失败怎么办？
    ↓
Redis 主从切换导致锁丢失怎么办？
```

#### 第三条：秒杀系统

```text
10万人抢100件商品怎么设计？
    ↓
如何防止库存超卖？
    ↓
为什么不直接使用数据库行锁？
    ↓
为什么使用 Lua？
    ↓
如何做到一人一单？
    ↓
为什么需要异步下单？
    ↓
消息丢失怎么办？
    ↓
消息重复消费怎么办？
    ↓
库存扣减成功但订单创建失败怎么办？
    ↓
Redis 宕机导致库存数据丢失怎么办？
```

#### 第四条：Redis 底层原理

```text
Redis 为什么这么快？
    ↓
Redis 到底是不是单线程？
    ↓
什么是 IO 多路复用？
    ↓
为什么 Redis 6 引入多线程 IO？
    ↓
为什么大 Key 会阻塞 Redis？
    ↓
Redis 为什么使用跳表？
    ↓
Redis 如何删除过期 Key？
    ↓
Redis 内存满了怎么办？
    ↓
LRU 和 LFU 底层如何实现？
```

#### 第五条：高可用

```text
Redis 宕机数据会不会丢失？
    ↓
RDB 和 AOF 有什么区别？
    ↓
fork 为什么不会立即复制全部内存？
    ↓
什么是写时复制？
    ↓
主从复制如何进行增量同步？
    ↓
主节点宕机怎么办？
    ↓
哨兵如何判断主节点故障？
    ↓
哨兵和 Cluster 有什么区别？
    ↓
为什么 Cluster 是16384个槽？
    ↓
Cluster 能不能解决热 Key？
```

---

## 十三、建议学习优先级

如果你正在准备 **Java 中高级开发面试**，建议按以下顺序掌握。

| 阶段 | 学习内容 | 掌握要求 |
|---|---|---|
| 第一天 | 缓存穿透、击穿、雪崩 | 能画出请求流程，手写缓存代码 |
| 第二天 | Redis 与 MySQL 一致性 | 能画出并发时序图 |
| 第三天 | Redis 分布式锁、Redisson | 能手写 Lua，解释看门狗 |
| 第四天 | 秒杀、库存、MQ、幂等 | 能独立设计下单流程 |
| 第五天 | 数据结构与底层实现 | 能解释跳表、SDS、Listpack |
| 第六天 | 持久化、主从、哨兵、Cluster | 能说明故障恢复过程 |
| 第七天 | 大 Key、热 Key、性能排查 | 能给出线上排查命令及解决方案 |

**最值得深入掌握的三个专题是缓存一致性、分布式锁和高并发秒杀。** 这三个专题可以同时考察 Redis、MySQL、Java 并发、Spring 事务、MQ、分布式系统以及实际工程能力。面试时能够讲清业务问题、并发时序、解决原理和异常补偿，通常比单独背诵 Redis 命令更有说服力。
