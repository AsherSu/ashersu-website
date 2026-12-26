---
title: "微服务、分布式、高并发常见解决方案"
date: 2026-12-13T21:55:00+08:00
description: "以 Java 后端 + Spring Boot + Spring Cloud Alibaba + MySQL + Redis + RocketMQ 为技术栈，结合电商下单、库存扣减、支付等实际业务场景，梳理常见的技术方案、实现原理、优缺点及适用场景。"
categories:
  - 分布式系统
tags:
  - 微服务
  - 幂等
  - 限流
  - 分布式事务
draft: false
---

以 **Java 后端 + Spring Boot + Spring Cloud Alibaba + MySQL + Redis + RocketMQ** 为技术栈，结合电商下单、库存扣减、支付等实际业务场景，梳理常见的技术方案、实现原理、优缺点及适用场景。

可以将整个知识体系分成以下九个模块。

| 模块 | 核心问题 | 主流解决方案 |
|---|---|---|
| 微服务架构 | 服务如何拆分、调用、治理 | Nacos、Gateway、OpenFeign、Dubbo |
| 分布式 | 多实例之间如何协调 | Redis、Redisson、ZooKeeper、雪花算法 |
| 高并发 | 如何支撑大量请求 | 缓存、异步、削峰、集群、分库分表 |
| 接口幂等 | 如何避免重复执行 | 唯一索引、Token、状态机、幂等表 |
| 服务限流 | 如何控制请求流量 | Sentinel、Redis + Lua、令牌桶 |
| 熔断降级 | 如何防止服务雪崩 | Sentinel、Resilience4j、资源隔离 |
| 事务一致性 | 跨服务数据如何保持一致 | Seata、TCC、Saga、本地消息表 |
| 缓存一致性 | Redis 和 MySQL 如何保持一致 | Cache Aside、Canal、MQ |
| 消息可靠性 | 如何防止消息丢失、重复、乱序 | 发送确认、消费幂等、重试、死信队列 |

---

## 一、微服务架构

### 1.1 常见架构设计

```text
                 用户 / APP / Web
                         │
                    CDN / WAF
                         │
                  Nginx / SLB
                         │
               Spring Cloud Gateway
              鉴权、路由、限流、日志
                         │
        ┌────────┬───────┴────┬────────┐
        ↓        ↓            ↓        ↓
     用户服务   订单服务      库存服务   支付服务
        │        │            │        │
        └────────┴──────┬─────┴────────┘
                        │
              OpenFeign / Dubbo
                        │
       ┌────────┬───────┴─────┬────────┐
       ↓        ↓             ↓        ↓
     Redis    RocketMQ      MySQL     ES
     缓存      异步解耦       持久化    搜索

           ────── 基础设施 ──────

           Nacos        注册与配置中心
           Sentinel     限流熔断降级
           Seata        分布式事务
           XXL-JOB      分布式调度
           SkyWalking   链路追踪
           Prometheus   指标监控
           Grafana      可视化监控
           ELK          日志分析
           Kubernetes   容器编排
```

### 1.2 微服务常用组件选型

| 功能 | 常见组件 | 作用 |
|---|---|---|
| 注册中心 | Nacos、Consul、ZooKeeper | 服务注册与发现 |
| 配置中心 | Nacos、Apollo | 动态管理配置 |
| API 网关 | Spring Cloud Gateway、Kong | 路由、鉴权、限流 |
| 远程调用 | OpenFeign、Dubbo、gRPC | 服务间通信 |
| 负载均衡 | Spring Cloud LoadBalancer | 多实例请求分发 |
| 服务保护 | Sentinel、Resilience4j | 限流、熔断、降级 |
| 分布式事务 | Seata | 跨服务事务协调 |
| 消息队列 | RocketMQ、Kafka、RabbitMQ | 异步、解耦、削峰 |
| 分布式缓存 | Redis、Caffeine | 降低数据库压力 |
| 分布式任务 | XXL-JOB、PowerJob | 定时任务调度 |
| 服务认证 | OAuth2、JWT、Spring Security | 身份认证、权限控制 |
| 链路追踪 | SkyWalking、OpenTelemetry | 分析服务调用耗时 |
| 数据库中间件 | ShardingSphere | 分库分表、读写分离 |

### 1.3 微服务如何拆分

遵循高内聚、低耦合原则，优先按照业务领域拆分。

例如电商系统：

```text
mall
├── mall-gateway          网关服务
├── mall-auth             认证服务
├── mall-user             用户服务
├── mall-product          商品服务
├── mall-order            订单服务
├── mall-stock            库存服务
├── mall-payment          支付服务
├── mall-coupon           优惠券服务
├── mall-message          消息服务
├── mall-search           搜索服务
├── mall-common           公共组件
└── mall-api              服务接口定义
```

需要注意以下原则：

- 每个服务拥有自己的业务数据和写入权限。
- 避免跨服务直接修改其他服务的数据库。
- 强关联、强事务的业务尽量放在同一个服务。
- 非核心业务优先通过 MQ 异步解耦。
- 避免过长的同步调用链。
- 服务尽量无状态，方便水平扩容。

---

## 二、分布式常见问题

### 2.1 分布式锁

#### 为什么需要分布式锁？

单机环境下可以使用：

```java
synchronized (this) {
    // 扣减库存
}
```

但是在集群环境下，每个 JVM 都有自己的锁。

```text
           请求
            │
       负载均衡
       ┌────┴────┐
       ↓         ↓
    服务实例 A   服务实例 B
    JVM 锁 A    JVM 锁 B
       │         │
       └────┬────┘
            ↓
         同一库存
```

两个实例仍然可能同时修改同一份数据。

#### 常见解决方案

| 方案 | 实现原理 | 优点 | 缺点 |
|---|---|---|---|
| 数据库悲观锁 | SELECT FOR UPDATE | 简单、事务内可靠 | 锁竞争大 |
| 数据库乐观锁 | version、CAS | 无需提前持锁 | 高冲突时重试较多 |
| Redis 分布式锁 | SET NX PX | 性能高 | 需要处理过期和故障切换 |
| Redisson | Redis + Lua + 续期 | 使用方便 | 依赖 Redis |
| ZooKeeper | 临时顺序节点 | 协调能力强 | 延迟和运维成本较高 |

#### 方案一：Redisson 分布式锁

```java
RLock lock = redissonClient.getLock("stock:" + productId);

boolean locked = lock.tryLock(3, TimeUnit.SECONDS);

if (!locked) {
    throw new RuntimeException("系统繁忙，请稍后重试");
}

try {
    stockService.deduct(productId, quantity);
} finally {
    if (lock.isHeldByCurrentThread()) {
        lock.unlock();
    }
}
```

Redisson 常见特性：

- Lua 脚本保证锁操作原子性。
- 支持可重入锁。
- 未指定固定租约时可通过 WatchDog 自动续期。
- 支持等待超时。
- 校验锁持有者，避免误解锁。

**注意：** 即使使用 Redisson，也需要考虑 JVM 长时间暂停、Redis 主从切换、锁过期等问题。资金、库存等关键数据仍应通过数据库约束或条件更新保证正确性。

#### 方案二：数据库乐观锁

```sql
UPDATE product_stock
SET stock = stock - 1,
    version = version + 1
WHERE product_id = 1001
  AND stock > 0
  AND version = 5;
```

根据受影响行数判断是否成功。

#### 方案三：数据库原子扣减

对于单纯的库存扣减，通常可以直接使用：

```sql
UPDATE product_stock
SET stock = stock - #{quantity}
WHERE product_id = #{productId}
  AND stock >= #{quantity};
```

业务层提前校验 `quantity > 0`。

```java
int rows = stockMapper.deduct(productId, quantity);

if (rows == 0) {
    throw new RuntimeException("库存不足或商品不存在");
}
```

这种方式可以避免库存扣成负数。还需要结合订单号或扣减流水唯一索引，防止同一订单重复扣减。

---

### 2.2 分布式 ID

在分库分表、多服务部署环境下，需要保证业务 ID 全局唯一。

| 方案 | 性能 | 有序性 | 特点 |
|---|---|---|---|
| UUID v4 | 高 | 无序 | 简单，但索引空间较大 |
| MySQL 自增 ID | 一般 | 递增 | 依赖数据库 |
| Redis INCR | 高 | 单计数器递增 | 注意持久化和故障切换 |
| 雪花算法 | 高 | 趋势递增 | 需要解决时钟回拨 |
| 美团 Leaf | 高 | 趋势递增 | 支持号段和雪花模式 |
| 百度 UidGenerator | 高 | 趋势递增 | 需要管理工作节点 |

#### 雪花算法 Snowflake

经典结构为 64 位。

```text
┌──────┬──────────────┬───────────┬───────────┐
│ 1bit │    41bit     │   10bit   │   12bit   │
├──────┼──────────────┼───────────┼───────────┤
│符号位 │  毫秒时间戳   │  机器 ID  │  序列号    │
└──────┴──────────────┴───────────┴───────────┘
```

经典配置下：

- 支持约 69 年。
- 支持 1024 个工作节点。
- 单节点每毫秒最多生成 4096 个 ID。
- 理论上单节点每秒约生成 409 万个 ID。

需要重点解决机器 ID 冲突和时钟回拨。

---

### 2.3 分布式 Session

| 方案 | 原理 | 适用场景 |
|---|---|---|
| Session 复制 | 多节点同步 Session | 小规模集群 |
| Nginx IP Hash | 同一用户尽量访问同一节点 | 简单系统 |
| Redis + Spring Session | 集中存储 Session | 传统登录系统 |
| JWT | 客户端携带签名令牌 | 无状态认证 |
| JWT + Redis | 令牌认证结合服务端状态管理 | 多端登录、主动下线 |

常见实践是短有效期 Access Token 配合 Refresh Token，根据主动注销、权限变更等需求使用 Redis 管理令牌状态。

---

### 2.4 分布式定时任务

多实例环境中使用 `@Scheduled`，可能导致同一个任务执行多次。

常见方案：

| 方案 | 适用场景 |
|---|---|
| Redis 分布式锁 | 简单定时任务 |
| ShedLock | Spring 定时任务防并发执行 |
| XXL-JOB | 企业级任务调度 |
| PowerJob | 分布式任务和复杂计算 |
| Quartz 集群 | 传统持久化调度 |

即使使用调度平台，也需要保证任务自身幂等，避免故障重试导致重复执行。

---

## 三、高并发解决方案

高并发治理主要从以下几个层面入手。

```text
                    高并发请求
                        │
                  ① CDN 静态化
                        │
                  ② 负载均衡
                        │
                  ③ 网关限流
                        │
                  ④ 多级缓存
                        │
                  ⑤ 服务集群
                        │
                  ⑥ MQ 异步削峰
                        │
                  ⑦ SQL 优化
                        │
                  ⑧ 读写分离
                        │
                  ⑨ 分库分表
```

### 3.1 常见高并发技术方案

| 层级 | 解决方案 | 主要作用 |
|---|---|---|
| 前端 | 防重复点击、防抖、节流 | 减少无效请求 |
| 接入层 | CDN、Nginx、负载均衡 | 分散访问压力 |
| 网关层 | 限流、黑名单、鉴权 | 拦截异常流量 |
| 应用层 | 集群部署、线程池、异步处理 | 提升处理能力 |
| 缓存层 | Caffeine、Redis | 减少数据库访问 |
| 消息层 | RocketMQ、Kafka | 削峰填谷 |
| 数据库层 | 索引、批处理、读写分离 | 提升数据库吞吐 |
| 数据架构 | 分库分表、冷热分离 | 突破单库容量瓶颈 |
| 运维层 | K8s、自动扩缩容 | 动态调整资源 |

### 3.2 多级缓存

```text
             用户请求
                │
                ↓
         Caffeine 本地缓存
                │ 未命中
                ↓
           Redis 缓存
                │ 未命中
                ↓
             MySQL
                │
                ↓
          回填 Redis 缓存
                │
                ↓
         回填 Caffeine 缓存
```

| 缓存类型 | 优点 | 缺点 |
|---|---|---|
| Caffeine | JVM 内存访问，延迟低 | 多实例数据同步困难 |
| Redis | 多实例共享，支持丰富数据结构 | 存在网络开销 |
| 多级缓存 | 降低 Redis 和数据库压力 | 一致性维护更复杂 |

适用于商品详情、系统字典、热点配置、热门商品等读多写少的场景。

### 3.3 缓存穿透、击穿、雪崩

这是 Java 后端面试的高频问题。

| 问题 | 产生原因 | 解决方案 |
|---|---|---|
| 缓存穿透 | 查询不存在的数据 | 布隆过滤器、缓存空值、参数校验 |
| 缓存击穿 | 单个热点 Key 失效 | 互斥锁、逻辑过期、提前刷新 |
| 缓存雪崩 | 大量 Key 同时失效或 Redis 故障 | 随机 TTL、高可用集群、限流降级 |
| 热 Key | 大量请求访问同一个 Key | 本地缓存、热点副本、请求合并 |
| 大 Key | 单个 Key 数据量过大 | 拆分数据、分页获取、异步删除 |

#### 缓存穿透

```text
查询不存在的商品
       ↓
Redis 不存在
       ↓
MySQL 也不存在
       ↓
大量重复请求直接访问数据库
```

解决方式：

```java
if (product == null) {
    redisTemplate.opsForValue()
        .set(key, "NULL", 60, TimeUnit.SECONDS);
}
```

查询时识别空值标记，并在新增对应商品时及时清理。

#### 缓存击穿

热点商品缓存失效后，大量请求同时访问数据库。

```text
10000 个请求
      ↓
热点缓存过期
      ↓
只有一个线程重建缓存
      ↓
其他线程短暂等待或返回旧数据
      ↓
缓存重建完成
```

可选择：

- Redis 互斥锁 + 双重检查。
- 逻辑过期 + 异步刷新。
- 热点数据提前刷新。
- 请求合并。

#### 缓存雪崩

为缓存过期时间增加随机值。

```java
long ttl = 3600 + ThreadLocalRandom.current().nextInt(600);

redisTemplate.opsForValue()
    .set(key, value, ttl, TimeUnit.SECONDS);
```

同时结合 Redis 高可用、数据库限流和服务降级。

---

### 3.4 MQ 异步削峰

假设某次秒杀活动：

- 瞬时请求量为 100000 QPS。
- 数据库稳定处理能力为 2000 TPS。
- 应用直接访问数据库容易导致连接池耗尽。

引入消息队列：

```text
       100000 QPS
            │
       网关限流
            │
       Redis 预检查
            │
       Redis 预扣库存
            │
         RocketMQ
            │
      控制消费速率
            │
        2000 TPS
            │
          MySQL
```

MQ 的三大核心作用：

1. **异步**，缩短接口响应时间。
2. **解耦**，减少服务间直接依赖。
3. **削峰**，缓冲突发流量。

需要注意 MQ 无法无限承接持续超出消费能力的流量，还需要控制积压量、消费速率和最大等待时间。

---

### 3.5 数据库优化

推荐按照以下顺序逐步优化。

```text
SQL 优化
    ↓
索引优化
    ↓
慢 SQL 治理
    ↓
连接池优化
    ↓
缓存优化
    ↓
读写分离
    ↓
冷热数据分离
    ↓
分库分表
```

#### 读写分离

```text
             应用服务
                │
         ShardingSphere
          ┌─────┴─────┐
          ↓           ↓
       MySQL 主库    MySQL 从库
         写操作       读操作
          │           ↑
          └──主从复制──┘
```

主从延迟解决方案：

- 写入后短时间内读取主库。
- 强一致性查询主动路由到主库。
- 根据复制进度等待从库追平。
- 对延迟敏感的业务进行单独处理。

#### 分库分表

| 拆分方式 | 示例 |
|---|---|
| 垂直分库 | 用户库、订单库、商品库 |
| 垂直分表 | 用户基础表、用户扩展表 |
| 水平分库 | 按用户 ID 分散到多个数据库 |
| 水平分表 | order_0 到 order_15 |

常见分片算法：

```java
int tableIndex = Math.floorMod(userId, 16);
```

分库分表后需要解决：

- 全局唯一 ID。
- 跨库事务。
- 跨库 JOIN。
- 跨库分页。
- 数据倾斜。
- 扩容和数据迁移。

---

## 四、接口幂等性

### 4.1 什么是幂等性？

同一个业务请求执行一次和执行多次，对业务数据产生的最终效果一致。

例如：

```text
用户点击一次支付  → 扣款 100 元
用户重复点击支付  → 仍然只扣款 100 元
支付平台重复回调  → 订单只完成一次支付
MQ 重复投递消息   → 库存只扣减一次
```

常见产生重复请求的原因：

- 用户重复点击。
- 网络超时重试。
- 网关重试。
- RPC 调用重试。
- MQ 重复消费。
- 第三方支付重复回调。
- 定时任务重复执行。

### 4.2 幂等性解决方案对比

| 方案 | 核心原理 | 适用场景 | 推荐程度 |
|---|---|---|---|
| 前端防重复点击 | 按钮禁用、防抖 | 用户操作 | 辅助措施 |
| Token 机制 | 一次性令牌 | 表单提交 | ★★★★ |
| 数据库唯一索引 | 唯一约束 | 创建订单、业务流水 | ★★★★★ |
| Redis SET NX | 原子占位 | 短时间防重 | ★★★★ |
| 分布式锁 | 同一时间串行执行 | 并发业务操作 | ★★★ |
| 乐观锁 | version 条件更新 | 数据修改 | ★★★★ |
| 状态机 | 限制状态流转 | 支付、审核、订单 | ★★★★★ |
| 幂等记录表 | 记录请求及处理结果 | 通用接口、MQ 消费 | ★★★★★ |

---

### 4.3 方案一：数据库唯一索引

适用于创建订单、支付流水、退款记录。

```sql
CREATE TABLE t_order (
    id BIGINT PRIMARY KEY,
    order_no VARCHAR(64) NOT NULL,
    user_id BIGINT NOT NULL,
    request_id VARCHAR(64) NOT NULL,
    amount DECIMAL(10,2) NOT NULL,
    status TINYINT NOT NULL,
    UNIQUE KEY uk_order_no (order_no),
    UNIQUE KEY uk_user_request (user_id, request_id)
);
```

前端或调用方在发起同一次业务操作时使用相同的 `requestId`。

```java
try {
    orderMapper.insert(order);
    return order;
} catch (DuplicateKeyException e) {
    Order existing = orderMapper.selectByRequestId(
        userId, requestId
    );

    if (existing == null) {
        throw e;
    }

    return existing;
}
```

生产环境还应校验重复请求的业务参数是否一致，并妥善处理事务回滚与重新查询的边界。

**优点：** 数据库直接保证唯一性，避免先查询再插入带来的并发问题。

---

### 4.4 方案二：Redis + Token

适用于表单提交、创建订单等场景。

```text
客户端                       服务端
  │                            │
  │────── 申请 Token ─────────→│
  │                            │ 写入 Redis
  │←───── 返回 Token ──────────│
  │                            │
  │──── 提交数据 + Token ─────→│
  │                            │ 原子校验并删除
  │                            │
  │←───── 返回处理结果 ─────────│
```

通过 Lua 脚本保证校验和删除的原子性。

```lua
if redis.call('get', KEYS[1]) == ARGV[1] then
    return redis.call('del', KEYS[1])
else
    return 0
end
```

Redis 6.2 及以上版本在适合的场景也可以使用 `GETDEL`。

需要注意 Token 删除后如果业务执行失败，用户可能无法正常重试，因此核心业务还应结合请求 ID 和持久化幂等记录。

---

### 4.5 方案三：Redis SET NX

```java
String key = "idempotent:" + userId + ":" + requestId;

Boolean success = redisTemplate.opsForValue()
    .setIfAbsent(key, "PROCESSING", 5, TimeUnit.MINUTES);

if (!Boolean.TRUE.equals(success)) {
    throw new RuntimeException("请求正在处理，请勿重复提交");
}
```

对应 Redis 命令：

```redis
SET idempotent:1001:abc PROCESSING NX EX 300
```

适合短时间防重复提交。

生产环境需要考虑：

- 业务执行时间超过 Redis 过期时间。
- 业务执行失败后的重试。
- Redis 数据丢失。
- 请求成功但响应丢失。
- 重复请求能否获取上一次执行结果。

---

### 4.6 方案四：状态机幂等

这是支付回调、订单状态变更中非常常用的方案。

```text
待支付 ────→ 已支付 ────→ 已发货 ────→ 已完成
  │
  └────────→ 已取消
```

支付成功时：

```sql
UPDATE t_order
SET status = 1,
    pay_time = NOW()
WHERE order_no = #{orderNo}
  AND status = 0;
```

```java
int rows = orderMapper.updatePayStatus(orderNo);

if (rows == 1) {
    // 首次完成支付状态变更
}
```

再次收到相同支付回调时，由于订单状态已经发生变化，不会重复执行状态更新。

如果影响行数为 0，需要查询订单状态，区分已支付、已取消、订单不存在等情况。

支付回调还需要验证签名、金额、商户号和支付流水号。

---

### 4.7 方案五：通用幂等表

适用于资金业务、开放平台接口、MQ 消费。

```sql
CREATE TABLE t_idempotent (
    id BIGINT PRIMARY KEY,
    biz_type VARCHAR(64) NOT NULL,
    biz_no VARCHAR(128) NOT NULL,
    request_hash VARCHAR(64),
    status TINYINT NOT NULL,
    result TEXT,
    create_time DATETIME NOT NULL,
    update_time DATETIME NOT NULL,
    UNIQUE KEY uk_biz (biz_type, biz_no)
);
```

状态设计：

| 状态 | 含义 | 重复请求处理 |
|---|---|---|
| PROCESSING | 处理中 | 返回处理中或者稍后查询 |
| SUCCESS | 执行成功 | 返回历史结果 |
| FAILED | 执行失败 | 根据业务决定是否允许重试 |

对于同库业务，幂等记录与业务数据尽量在同一个本地事务中提交。涉及远程调用时，需要增加超时恢复及业务结果查询机制。

#### 幂等性选型总结

| 业务场景 | 推荐方案 |
|---|---|
| 创建订单 | 请求 ID + 唯一索引 |
| 重复提交表单 | Token + Redis |
| 支付回调 | 状态机 + 支付流水唯一索引 |
| 库存扣减 | 扣减流水唯一索引 + 条件更新 |
| 账户扣款 | 交易流水唯一索引 + 本地事务 |
| MQ 消费 | 消费记录表 + 本地事务 |
| 定时任务 | 任务业务唯一键 + 幂等处理 |
| 通用接口防重 | AOP + Redis + 持久化幂等记录 |

**分布式锁解决并发执行问题，幂等性解决重复执行问题。**

即使两个重复请求先后获得了锁，也仍有可能执行两次业务。

---

## 五、限流解决方案

### 5.1 常见限流算法

| 算法 | 原理 | 优点 | 缺点 |
|---|---|---|---|
| 固定窗口 | 固定周期内进行计数 | 实现简单 | 存在临界突发问题 |
| 滑动窗口 | 动态统计最近一段时间 | 控制更精确 | 存储和计算开销较大 |
| 漏桶算法 | 按固定速率处理请求 | 流量平滑 | 突发流量容易排队 |
| 令牌桶算法 | 固定速率生成令牌 | 允许一定突发流量 | 参数需要合理设计 |
| 并发数限流 | 限制同时执行请求数 | 保护线程和连接资源 | 不能直接限制 QPS |

### 5.2 固定窗口

例如每秒最多允许 100 个请求。

```text
第 1 秒                   第 2 秒
───────────────│────────────────
           100 │ 100
               │
```

如果第 1 秒最后 10ms 进入 100 个请求，第 2 秒最开始 10ms 又进入 100 个请求，20ms 内就可能通过 200 个请求。

### 5.3 滑动窗口

```text
时间轴
────────────────────────────────→

       [──── 最近 1 秒 ────]
              [──── 最近 1 秒 ────]
                     [──── 最近 1 秒 ────]
```

始终统计最近一段时间内的请求数量，可以使用 Redis ZSet + Lua 实现。

### 5.4 漏桶算法

```text
   大量不规则请求
     ↓ ↓ ↓ ↓
    ┌───────┐
    │       │
    │ 漏 桶 │ ← 超出容量则拒绝
    │       │
    └───┬───┘
        ↓
        ↓ 固定速率
        ↓
      业务服务
```

适合需要稳定处理速率的场景。

### 5.5 令牌桶算法

```text
      每秒生成 100 个令牌
               ↓
       ┌─────────────┐
       │ ● ● ● ● ● ● │
       │ ● ● ● ● ● ● │
       └─────────────┘
               ↑
请求 ────── 获取令牌
               │
          ┌────┴────┐
          ↓         ↓
        有令牌     无令牌
        放行       拒绝/等待
```

假设：

- 每秒生成 100 个令牌。
- 令牌桶容量为 500。
- 每个请求消耗一个令牌。

当令牌桶存满时，可以瞬间放行 500 个请求，长期平均速率受令牌生成速度限制。

实际项目中比较常用。

---

### 5.6 单机限流：Guava RateLimiter

```java
private final RateLimiter rateLimiter =
        RateLimiter.create(100);

public void createOrder() {

    if (!rateLimiter.tryAcquire()) {
        throw new RuntimeException("访问过于频繁");
    }

    // 执行业务
}
```

注意这是单 JVM 限流。

如果部署 10 个实例，每个实例限制 100 QPS，集群稳态总放行量可能达到约 1000 QPS。

---

### 5.7 分布式限流：Redis + Lua

固定窗口限流示例，按照首次请求开始计时。

```lua
local key = KEYS[1]
local limit = tonumber(ARGV[1])
local expire = tonumber(ARGV[2])

local count = redis.call('incr', key)

if count == 1 then
    redis.call('expire', key, expire)
end

if count > limit then
    return 0
end

return 1
```

限流 Key 可以根据不同维度进行设计。

```text
rate:ip:192.168.1.1
rate:user:10001
rate:api:createOrder
rate:tenant:20001
rate:product:8888
```

#### 常见限流维度

| 限流维度 | 示例 |
|---|---|
| IP 限流 | 每个 IP 每秒 20 次 |
| 用户限流 | 每个用户每秒 5 次 |
| 接口限流 | 下单接口每秒 1000 次 |
| 租户限流 | 每个租户每秒 500 次 |
| 商品限流 | 单个秒杀商品每秒 2000 次 |
| 全局限流 | 整个系统每秒 10000 次 |
| 并发数限流 | 同时最多执行 100 个请求 |

以上数值仅用于示例，实际阈值需要根据压测结果确定。

---

### 5.8 Sentinel 限流

```java
@SentinelResource(
    value = "createOrder",
    blockHandler = "handleBlock",
    fallback = "handleFallback"
)
public String createOrder(Long userId) {
    return orderService.create(userId);
}

public String handleBlock(Long userId, BlockException e) {
    return "系统繁忙，请稍后重试";
}

public String handleFallback(Long userId, Throwable e) {
    return "服务暂时不可用";
}
```

Sentinel 支持：

- QPS 限流。
- 并发线程数控制。
- 热点参数限流。
- 关联流控。
- 链路流控。
- Warm Up 预热。
- 匀速排队。
- 集群流控。
- 熔断降级。

需要配置相应流控规则，并保证规则持久化。普通单机规则在多实例下分别生效。

---

## 六、熔断、降级、隔离

### 6.1 什么是服务雪崩？

```text
用户请求
   ↓
订单服务
   ↓
库存服务
   ↓
商品服务
   ↓
数据库故障
```

当数据库响应变慢时，可能发生：

```text
数据库响应变慢
       ↓
商品服务线程耗尽
       ↓
库存服务大量请求阻塞
       ↓
订单服务连接池耗尽
       ↓
网关请求堆积
       ↓
整个系统不可用
```

这就是典型的服务雪崩。

### 6.2 限流、熔断、降级、隔离的区别

| 机制 | 解决问题 | 典型案例 |
|---|---|---|
| 限流 | 流量过大 | 每秒只允许 1000 个请求 |
| 熔断 | 下游服务异常 | 支付服务持续超时，暂停调用 |
| 降级 | 部分功能不可用 | 推荐服务异常，返回默认商品 |
| 隔离 | 防止资源互相影响 | 支付和短信使用独立线程池 |
| 超时 | 防止长时间等待 | RPC 超过指定时间停止等待 |
| 重试 | 短暂网络或服务异常 | 查询接口失败后有限重试 |

---

### 6.3 熔断器三种状态

```text
            请求正常
         ┌───────────┐
         │   CLOSED  │
         │   关闭状态 │
         └─────┬─────┘
               │ 异常率达到阈值
               ↓
         ┌───────────┐
         │    OPEN   │
         │   打开状态 │
         └─────┬─────┘
               │ 等待恢复时间
               ↓
         ┌───────────┐
         │ HALF_OPEN │
         │  半开状态  │
         └─────┬─────┘
               │
         ┌─────┴─────┐
         ↓           ↓
      探测成功     探测失败
         ↓           ↓
       CLOSED       OPEN
```

| 状态 | 行为 |
|---|---|
| CLOSED | 正常调用下游服务 |
| OPEN | 快速失败，暂时停止调用 |
| HALF_OPEN | 放行少量请求探测恢复情况 |

例如配置：

- 统计窗口为 10 秒。
- 最小请求数为 100。
- 异常比例达到 50% 触发熔断。
- 熔断持续 30 秒。
- 随后进入半开状态进行探测。

### 6.4 Sentinel 熔断策略

| 策略 | 触发条件 |
|---|---|
| 慢调用比例 | 慢请求比例达到阈值 |
| 异常比例 | 异常请求占比达到阈值 |
| 异常数 | 时间窗口内异常数达到阈值 |

---

### 6.5 服务降级

例如查询商品详情：

```text
商品详情
├── 商品基本信息   核心功能
├── 商品价格       核心功能
├── 商品库存       核心功能
├── 商品评价       非核心功能
├── 猜你喜欢       非核心功能
└── 广告推荐       非核心功能
```

系统压力过大时，可以关闭推荐、评价、广告等非核心功能。

| 服务 | 降级策略 |
|---|---|
| 推荐服务 | 返回热门商品 |
| 评论服务 | 返回空列表或缓存 |
| 广告服务 | 暂停展示 |
| 短信服务 | MQ 异步重试 |
| 商品服务 | 返回允许短暂过期的缓存 |
| 支付服务 | 返回处理中，并主动查询支付结果 |
| 库存服务 | 暂停下单或进入可靠排队流程 |

支付、扣款、库存等核心业务不能通过降级直接返回虚假成功。

---

### 6.6 线程池隔离

```text
                应用服务
                    │
       ┌────────────┼────────────┐
       ↓            ↓            ↓
   订单线程池     支付线程池     短信线程池
     50线程        30线程        10线程
       │            │            │
       ↓            ↓            ↓
    订单服务      支付服务       短信服务
```

短信服务发生故障时，独立线程池可以减少对订单和支付业务的影响。

```java
ThreadPoolExecutor executor = new ThreadPoolExecutor(
        10,
        30,
        60L,
        TimeUnit.SECONDS,
        new ArrayBlockingQueue<>(500),
        new ThreadPoolExecutor.AbortPolicy()
);
```

需要重点关注：

- 使用有界队列。
- 设置合理的拒绝策略。
- 不同业务进行资源隔离。
- 监控活跃线程数、队列长度、拒绝次数。
- 配合 RPC 超时和连接池限制。
- 线程池参数通过压测确定。

---

### 6.7 超时与重试

假设调用链如下：

```text
Gateway → 订单服务 → 库存服务 → 商品服务
```

可以参考以下超时预算：

```text
Gateway       3000ms
订单服务       2500ms
库存服务       1500ms
商品服务        800ms
```

下游调用需要给上游预留结果处理时间，并将重试耗时计算在整体预算内。

重试原则：

- 优先重试短暂网络异常。
- 使用指数退避和随机抖动。
- 限制重试次数。
- 避免每一层都重试。
- 写操作需要具备幂等性。
- 支付超时优先查询原交易结果。

如果三层服务每层最多尝试 3 次，最底层一次业务请求最多可能触发：

```text
3 × 3 × 3 = 27 次调用
```

容易造成重试风暴。

---

## 七、分布式事务与事务一致性

### 7.1 为什么会出现分布式事务？

以用户下单为例：

```text
订单服务 → 创建订单
库存服务 → 扣减库存
账户服务 → 扣减余额
优惠服务 → 使用优惠券
```

每个服务拥有独立数据库。

```text
创建订单     成功
扣减库存     成功
扣减余额     失败
使用优惠券   未执行
```

此时可能出现订单已经生成、库存已经扣减，但账户没有扣款的问题。

传统 Spring 本地事务：

```java
@Transactional
public void createOrder() {

    orderMapper.insert(order);

    stockFeign.deduct(productId);

    accountFeign.deduct(userId);
}
```

普通的 `@Transactional` 只能控制当前事务管理器管理的资源，无法自动回滚通过 Feign 调用的其他服务数据库事务。

---

### 7.2 CAP 和 BASE 理论

#### CAP

| 特性 | 含义 |
|---|---|
| C：Consistency | 一致性 |
| A：Availability | 可用性 |
| P：Partition Tolerance | 分区容错性 |

分布式系统发生网络分区时，需要在强一致性和可用性之间进行取舍。

#### BASE

| 特性 | 含义 |
|---|---|
| Basically Available | 基本可用 |
| Soft State | 软状态，允许中间状态 |
| Eventually Consistent | 最终一致性 |

例如用户支付成功后，积分可以稍后到账，只要通过可靠机制最终完成即可。

---

### 7.3 分布式事务解决方案对比

| 方案 | 一致性特点 | 性能 | 开发复杂度 | 适用场景 |
|---|---|---|---|---|
| XA / 2PC | 强事务原子性 | 较低 | 中等 | 短事务、支持 XA 的数据库 |
| Seata AT | 全局事务协调、补偿回滚 | 中等 | 较低 | JDBC 数据库跨服务事务 |
| TCC | 业务资源预留与确认 | 较高 | 高 | 余额冻结、库存预留 |
| Saga | 最终一致性 | 较高 | 高 | 长流程、跨系统业务 |
| 本地消息表 | 最终一致性 | 高 | 中等 | 订单、物流、积分 |
| MQ 事务消息 | 最终一致性 | 高 | 中等 | 业务操作与消息发送 |
| 最大努力通知 | 尽力通知、主动查询 | 高 | 较低 | 支付回调、第三方通知 |

---

### 7.4 方案一：XA 两阶段提交

#### 第一阶段 Prepare

```text
             事务协调器
            /    │    \
           ↓     ↓     ↓
        订单库  库存库  账户库
        Prepare Prepare Prepare
           ↓     ↓     ↓
          OK    OK    OK
```

#### 第二阶段 Commit / Rollback

```text
所有参与者准备成功
          ↓
       全部提交

任一参与者准备失败
          ↓
       全部回滚
```

优点：

- 事务原子性强。
- 业务代码侵入相对较小。

缺点：

- 资源锁定时间较长。
- 协调成本高。
- 故障恢复期间可能阻塞。
- 不适合高竞争、长时间运行的事务。

---

### 7.5 方案二：Seata AT 模式

Seata 中常见的三个角色：

| 角色 | 全称 | 作用 |
|---|---|---|
| TC | Transaction Coordinator | 事务协调器 |
| TM | Transaction Manager | 定义和发起全局事务 |
| RM | Resource Manager | 管理分支事务资源 |

```text
                Seata Server
                     TC
                /    │    \
               /     │     \
              ↓      ↓      ↓
          订单服务  库存服务  账户服务
           TM/RM     RM      RM
              │      │      │
              ↓      ↓      ↓
           订单库   库存库   账户库
         undo_log undo_log undo_log
```

#### Java 实现

```java
@GlobalTransactional(rollbackFor = Exception.class)
public void createOrder(OrderDTO dto) {

    orderService.saveOrder(dto);

    stockFeign.deduct(dto.getProductId());

    accountFeign.deduct(dto.getUserId());
}
```

前提是各参与服务正确接入 Seata，完成数据源代理、全局事务上下文传递和 `undo_log` 表配置。

#### 执行原理

第一阶段：

1. 解析业务 SQL。
2. 查询修改前的数据，生成前镜像。
3. 执行业务 SQL。
4. 查询修改后的数据，生成后镜像。
5. 保存 undo_log。
6. 提交本地事务并释放本地锁。

第二阶段：

- 全局提交时清理 undo_log。
- 全局回滚时根据 undo_log 校验并恢复数据。

优点：

- 对业务侵入较小。
- 接入相对方便。
- 支持自动补偿。

缺点：

- 依赖关系型数据库及支持的 SQL。
- 热点数据存在全局锁竞争。
- 需要维护事务协调器。
- 存在中间状态可见性和隔离级别方面的限制。

---

### 7.6 方案三：TCC

TCC 包含三个阶段。

| 阶段 | 含义 | 库存案例 |
|---|---|---|
| Try | 尝试执行，预留资源 | 冻结库存 |
| Confirm | 确认执行 | 消耗冻结库存 |
| Cancel | 取消执行 | 释放冻结库存 |

假设商品总库存为 100，用户购买 10 件。

| 阶段 | 可用库存 | 冻结库存 | 已售数量 |
|---|---:|---:|---:|
| 初始 | 100 | 0 | 0 |
| Try | 90 | 10 | 0 |
| Confirm 成功 | 90 | 0 | 10 |
| 从 Try 执行 Cancel | 100 | 0 | 0 |

#### Try

```sql
UPDATE stock
SET available = available - 10,
    frozen = frozen + 10
WHERE product_id = 1001
  AND available >= 10;
```

#### Confirm

```sql
UPDATE stock
SET frozen = frozen - 10,
    sold = sold + 10
WHERE product_id = 1001
  AND frozen >= 10;
```

#### Cancel

```sql
UPDATE stock
SET available = available + 10,
    frozen = frozen - 10
WHERE product_id = 1001
  AND frozen >= 10;
```

这些 SQL 仅展示资源变化。实际实现必须结合全局事务 ID、分支事务 ID、冻结明细和状态机，保证每次操作只处理属于本次事务的资源。

#### TCC 三大经典问题

| 问题 | 含义 | 解决方案 |
|---|---|---|
| 幂等 | Confirm、Cancel 重复执行 | 事务记录表、唯一索引 |
| 空回滚 | Try 没执行，Cancel 先执行 | 记录取消状态 |
| 悬挂 | Cancel 执行后，迟到的 Try 又执行 | Try 检查事务取消记录并拒绝 |

TCC 特别适合库存冻结、余额冻结、优惠券锁定等能够明确预留资源的业务。

---

### 7.7 方案四：Saga 长事务

Saga 将一个长事务拆成多个本地事务，每个步骤配置对应的补偿操作。

```text
创建订单 → 扣减库存 → 扣减余额 → 创建物流
   T1        T2         T3         T4
```

假设创建物流失败：

```text
创建物流失败
      ↓
退还余额 C3
      ↓
恢复库存 C2
      ↓
取消订单 C1
```

| 正向操作 | 补偿操作 |
|---|---|
| 创建订单 | 取消订单 |
| 扣减库存 | 恢复库存 |
| 扣减余额 | 退还余额 |
| 使用优惠券 | 返还优惠券 |
| 预订酒店 | 取消预订 |

适用场景：

- 电商订单履约。
- 旅游酒店预订。
- 跨组织业务流程。
- 大量调用第三方接口。
- 审批流程和长事务。

Saga 需要解决补偿失败、重复补偿、并发隔离和不可逆操作等问题。

---

### 7.8 方案五：本地消息表 Outbox

**这是高并发微服务中非常值得掌握的最终一致性方案。**

例如创建订单后通知库存服务扣减库存。

#### 核心原理

将业务数据和消息记录放在同一个数据库本地事务中。

```text
              订单服务
                  │
          开启本地事务
                  │
          ┌───────┴───────┐
          ↓               ↓
       写入订单表       写入消息表
          │               │
          └───────┬───────┘
                  ↓
              提交事务
                  │
           消息投递程序
                  ↓
               RocketMQ
                  ↓
               库存服务
                  ↓
          幂等消费并扣减库存
```

#### 消息表设计

```sql
CREATE TABLE t_outbox (
    id BIGINT PRIMARY KEY,
    message_id VARCHAR(64) NOT NULL,
    biz_id VARCHAR(64) NOT NULL,
    topic VARCHAR(128) NOT NULL,
    content TEXT NOT NULL,
    status TINYINT NOT NULL DEFAULT 0,
    retry_count INT NOT NULL DEFAULT 0,
    next_retry_time DATETIME NOT NULL,
    create_time DATETIME NOT NULL,
    UNIQUE KEY uk_message_id (message_id),
    KEY idx_retry (status, next_retry_time)
);
```

#### 创建订单

```java
@Transactional(rollbackFor = Exception.class)
public void createOrder(Order order) {

    // 1. 创建订单
    orderMapper.insert(order);

    // 2. 保存本地消息
    OutboxMessage message = new OutboxMessage();

    message.setMessageId(UUID.randomUUID().toString());
    message.setBizId(order.getOrderNo());
    message.setTopic("ORDER_CREATED");
    message.setContent(JSON.toJSONString(order));
    message.setStatus(0);
    message.setNextRetryTime(LocalDateTime.now());
    message.setCreateTime(LocalDateTime.now());

    outboxMapper.insert(message);
}
```

#### 定时投递

```java
@Scheduled(fixedDelay = 5000)
public void sendMessage() {

    List<OutboxMessage> messages =
            outboxMapper.selectPendingMessages();

    for (OutboxMessage message : messages) {
        try {
            SendResult result = rocketMQTemplate.syncSend(
                    message.getTopic(),
                    message.getContent()
            );

            if (result.getSendStatus() == SendStatus.SEND_OK) {
                outboxMapper.markSuccess(message.getId());
            } else {
                outboxMapper.markRetry(message.getId());
            }

        } catch (Exception e) {
            outboxMapper.markRetry(message.getId());
        }
    }
}
```

实际项目需要将稳定的消息 ID 或业务 ID 传递给消费者，并处理多实例抢占、批量扫描、重试退避和异常告警。

#### 消费端

```java
@Transactional(rollbackFor = Exception.class)
public void consume(OrderMessage message) {

    // 消费记录表通过唯一索引保证只处理一次
    int inserted = consumeMapper.tryInsert(
            message.getMessageId()
    );

    if (inserted == 0) {
        return;
    }

    int rows = stockMapper.deduct(
            message.getProductId(),
            message.getQuantity()
    );

    if (rows == 0) {
        throw new RuntimeException("库存扣减失败");
    }
}
```

其中 `tryInsert` 需要准确识别唯一键重复，消费记录和库存扣减必须使用同一个本地事务。

库存不足等永久业务失败，还应触发订单取消、资源释放等业务补偿。

#### 为什么能保证最终一致性？

| 异常场景 | 处理方式 |
|---|---|
| 订单插入失败 | 本地事务回滚 |
| 消息表插入失败 | 订单一起回滚 |
| MQ 暂时不可用 | 扫描消息表重新发送 |
| MQ 发送成功但更新状态失败 | 允许重复发送，消费端幂等 |
| 库存服务宕机 | MQ 保留消息，恢复后消费 |
| 消费重复 | 消费记录唯一约束 |
| 消费持续失败 | 死信队列、告警、补偿、对账 |

---

### 7.9 方案六：RocketMQ 事务消息

```text
订单服务                     RocketMQ
   │                            │
   │──── 1. 发送半消息 ─────────→│
   │←─── 2. 返回发送结果 ────────│
   │                            │
   │ 3. 执行本地事务             │
   │                            │
   │──── 4. Commit / Rollback ─→│
   │                            │
   │                      5. 投递消费者
   │                            │
   │←── 6. 状态未知时事务回查 ───│
```

事务消息状态：

| 状态 | 作用 |
|---|---|
| COMMIT_MESSAGE | 提交消息，允许消费者消费 |
| ROLLBACK_MESSAGE | 回滚消息 |
| UNKNOW | 状态未知，等待后续事务回查 |

事务回查需要根据持久化业务数据判断本地事务是否成功。

RocketMQ 事务消息主要解决生产者本地事务与消息发送的一致性。消费者仍然需要幂等、消费重试和失败补偿。

---

### 7.10 方案七：最大努力通知

常见于支付宝、微信支付等第三方支付回调。

```text
            支付平台
                │
          支付成功通知
                ↓
            业务系统
                │
        ┌───────┴───────┐
        ↓               ↓
      处理成功         处理失败
        │               │
      返回成功          间隔重试
                        │
                   多次失败后
                        ↓
                  主动查询和对账
```

完整方案包括：

- 异步回调。
- 多次重试。
- 回调验签。
- 幂等处理。
- 主动查询。
- 定时对账。
- 异常补偿。

---

## 八、Redis 与 MySQL 数据一致性

### 8.1 常见更新方案

| 方案 | 存在的问题 | 推荐程度 |
|---|---|---|
| 先更新缓存，再更新数据库 | 数据库失败导致缓存错误 | 不推荐 |
| 先更新数据库，再更新缓存 | 并发更新可能导致旧值覆盖新值 | 谨慎使用 |
| 先删除缓存，再更新数据库 | 并发读取可能回填旧值 | 谨慎使用 |
| 先更新数据库，再删除缓存 | 删除失败、旧读回填风险 | 推荐 |
| 延迟双删 | 降低旧值回填概率 | 按需使用 |
| Binlog + Canal + MQ | 异步失效，支持可靠重试 | 大型系统适用 |

### 8.2 Cache Aside 旁路缓存模式

#### 读流程

```text
查询 Redis
    │
    ├── 命中 → 返回数据
    │
    └── 未命中
          ↓
       查询 MySQL
          ↓
       写入 Redis
          ↓
        返回数据
```

#### 写流程

```text
更新 MySQL
    ↓
提交数据库事务
    ↓
删除 Redis 缓存
```

为什么通常选择删除缓存？

- 避免多个线程并发更新缓存产生乱序。
- 减少没有被读取的数据更新成本。
- 避免复杂缓存对象被频繁重建。

#### Spring 实现

```java
@Transactional
public void updateProduct(Product product) {

    productMapper.updateById(product);

    applicationEventPublisher.publishEvent(
            new ProductUpdatedEvent(product.getId())
    );
}
```

```java
@TransactionalEventListener(
    phase = TransactionPhase.AFTER_COMMIT
)
public void deleteCache(ProductUpdatedEvent event) {

    redisTemplate.delete(
            "product:" + event.getProductId()
    );
}
```

这样可以确保数据库事务提交后再删除缓存。

不过，进程在事务提交后崩溃仍可能导致删缓存失败。重要业务可以结合本地消息表或 Binlog 实现可靠补偿。

### 8.3 延迟双删

```text
删除缓存
    ↓
更新数据库并提交
    ↓
延迟一段时间
    ↓
再次删除缓存
```

延迟时间需要考虑数据库查询耗时、主从复制延迟等因素。

建议使用延迟消息或异步任务实现，避免业务线程直接 `Thread.sleep()`。

延迟双删只能降低不一致概率。

### 8.4 Canal + MQ

```text
     应用服务
         │
     更新 MySQL
         │
       Binlog
         │
        Canal
         │
      RocketMQ
         │
     缓存更新服务
         │
      删除 Redis
```

适用于：

- 多个系统共同修改数据。
- 多级缓存同步。
- 商品数据同步。
- Redis 与 Elasticsearch 异步更新。
- 需要统一处理缓存失效的系统。

对于余额、库存最终扣减等强一致性判断，应由权威数据源或具备相应一致性保证的业务机制完成。

---

## 九、MQ 可靠性问题

### 9.1 如何保证消息不丢失？

```text
生产者 ─────→ Broker ─────→ 消费者
   │             │             │
发送确认       持久化        消费成功确认
失败重试       多副本        失败重新消费
本地消息表     高可用        死信队列
```

| 阶段 | 解决方案 |
|---|---|
| 生产者 | 同步发送、发送确认、失败重试、本地消息表 |
| Broker | 持久化、同步刷盘、可靠副本机制 |
| 消费者 | 业务成功后确认、失败重试 |
| 兜底机制 | 死信队列、监控告警、定时对账 |

具体可靠性等级取决于 MQ 类型和集群配置。

### 9.2 如何解决消息重复消费？

常见方案：

- 消息 ID + 数据库唯一索引。
- 业务 ID + 消费记录表。
- 订单状态机。
- Redis 短时间防重。
- 数据库条件更新。

推荐消费记录表设计：

```sql
CREATE TABLE t_consume_record (
    id BIGINT PRIMARY KEY,
    message_id VARCHAR(64) NOT NULL,
    consumer_group VARCHAR(64) NOT NULL,
    create_time DATETIME NOT NULL,
    UNIQUE KEY uk_consumer_msg (
        consumer_group,
        message_id
    )
);
```

消费记录和业务更新放在一个本地事务中。

### 9.3 如何保证消息顺序性？

例如订单消息：

```text
创建订单 → 支付成功 → 订单发货 → 订单完成
```

使用订单 ID 作为分区键。

```text
订单 1001 ──→ Queue 0
订单 1002 ──→ Queue 1
订单 1003 ──→ Queue 2
订单 1001 ──→ Queue 0
```

需要同时保证生产端发送顺序、相同业务路由、消费端顺序处理，并通过业务版本号或状态机处理乱序和重放。

### 9.4 如何解决消息积压？

- 增加消费者实例。
- 增加有效消费分区或队列数量。
- 优化慢 SQL。
- 提高批量处理能力。
- 排查下游服务瓶颈。
- 隔离异常消息。
- 对生产端进行限流。
- 监控消息积压数量和最老消息等待时间。

---

## 十、实战案例：设计一个高并发秒杀系统

将前面的技术方案串联起来。

### 10.1 整体架构

```text
                  秒杀用户
                     │
                CDN 静态页面
                     │
                 Nginx 集群
                     │
               Gateway 网关
            鉴权、IP 限流、防刷
                     │
                Sentinel
               热点参数限流
                     │
                秒杀服务集群
                     │
              Redis + Lua
           ┌─────────┼─────────┐
           ↓         ↓         ↓
        判断库存    一人一单    预扣库存
           └─────────┼─────────┘
                     │
                可靠事件投递
                     │
                 RocketMQ
                 异步削峰
                     │
                 订单服务
                     │
              数据库本地事务
              ┌──────┴──────┐
              ↓             ↓
           创建订单       写入消息表
              │             │
              ↓             ↓
         唯一索引防重      库存服务
                            │
                       条件扣减库存
                            │
                       支付与履约
                            │
                    超时关单、库存补偿
```

### 10.2 Redis + Lua 实现原子预扣

```lua
-- KEYS[1] 库存 Key
-- KEYS[2] 已购买用户集合
-- ARGV[1] 用户 ID

local stockKey = KEYS[1]
local userKey = KEYS[2]
local userId = ARGV[1]

-- 判断是否重复购买
if redis.call('sismember', userKey, userId) == 1 then
    return 2
end

-- 判断库存
local stock = tonumber(redis.call('get', stockKey) or '0')

if stock <= 0 then
    return 1
end

-- 扣减库存
redis.call('decr', stockKey)

-- 记录购买用户
redis.call('sadd', userKey, userId)

return 0
```

返回值：

| 返回值 | 含义 |
|---|---|
| 0 | 预扣成功 |
| 1 | 库存不足 |
| 2 | 重复购买 |

Redis Cluster 下，多 Key Lua 脚本需要保证相关 Key 位于同一个哈希槽。

```text
seckill:{1001}:stock
seckill:{1001}:users
```

#### 这里还有一个关键问题

如果 Redis 预扣成功，但 MQ 消息发送失败怎么办？

常见处理方式：

- 在 Lua 脚本中同时写入 Redis Stream，后续可靠转发。
- 记录预扣流水，通过定时任务检查并补发消息。
- 对明确失败的业务进行幂等库存补偿。
- 定时对账 Redis 库存、订单和数据库库存。
- 数据库使用唯一索引和条件更新进行最终保护。

Redis Lua 的原子性只覆盖 Redis 内部操作，不能直接保证 Redis 和 RocketMQ 的跨系统事务原子性。

### 10.3 秒杀系统问题与解决方案

| 问题 | 解决方案 |
|---|---|
| 百万用户同时访问 | CDN + Nginx + 服务集群 |
| 瞬时流量过大 | Gateway + Sentinel |
| 恶意刷接口 | 用户限流、IP 限流、风控 |
| 重复下单 | Redis Set + 数据库唯一索引 |
| 库存超卖 | Lua 原子预扣 + 数据库条件更新 |
| 数据库压力过大 | RocketMQ 异步削峰 |
| 库存热点 | Redis、售罄本地标记、按需分桶 |
| 消息重复 | 消费记录表 |
| 消息丢失 | 可靠投递记录 + 重试 |
| 订单创建失败 | 库存补偿 |
| 用户超时未付款 | 延迟消息 + 定时扫描 |
| 支付重复回调 | 状态机 + 支付流水唯一索引 |
| 支付与关单并发 | 条件更新 + 支付查单 + 必要时退款 |
| 服务异常 | 熔断、降级、资源隔离 |
| 数据不一致 | 对账、重试、补偿 |

---

## 十一、企业级项目技术选型总结

如果是一个典型的 Java 中大型微服务项目，可以参考以下组合。

| 技术领域 | 推荐方案 |
|---|---|
| 基础框架 | Spring Boot |
| 微服务框架 | Spring Cloud Alibaba |
| 服务注册 | Nacos |
| 配置管理 | Nacos |
| API 网关 | Spring Cloud Gateway |
| 服务调用 | OpenFeign / Dubbo |
| 负载均衡 | Spring Cloud LoadBalancer |
| 安全认证 | Spring Security + OAuth2 + JWT |
| ORM | MyBatis-Plus |
| 数据库 | MySQL |
| 缓存 | Redis + Caffeine |
| 分布式锁 | Redisson |
| 分布式 ID | Snowflake / Leaf |
| 消息队列 | RocketMQ / Kafka |
| 接口幂等 | 唯一索引 + 状态机 + 幂等表 |
| 限流 | Sentinel + Redis Lua |
| 熔断降级 | Sentinel / Resilience4j |
| 分布式事务 | Seata / TCC / Outbox |
| 缓存一致性 | Cache Aside + 可靠失效机制 |
| 分库分表 | ShardingSphere |
| 分布式任务 | XXL-JOB |
| 搜索服务 | Elasticsearch |
| 链路追踪 | SkyWalking / OpenTelemetry |
| 日志系统 | ELK |
| 监控告警 | Prometheus + Grafana + Alertmanager |
| 容器部署 | Docker + Kubernetes |
| CI/CD | Jenkins / GitLab CI |
| 压力测试 | JMeter / Gatling / k6 |

---

## 十二、面试重点速记

面试时遇到架构设计问题，可以按照以下思路回答。

| 面试问题 | 核心回答 |
|---|---|
| 如何解决高并发？ | 缓存、集群、异步、削峰、限流、数据库优化 |
| 如何保证接口幂等？ | 业务唯一键、数据库唯一索引、状态机、幂等表 |
| 如何防止重复下单？ | 请求 ID + 唯一索引 + Redis 防重 |
| 如何防止库存超卖？ | Redis Lua 预扣 + 数据库条件更新 + 扣减流水 |
| 如何解决分布式锁？ | Redisson、数据库锁、ZooKeeper |
| 如何防止服务雪崩？ | 超时、限流、熔断、降级、隔离 |
| 如何解决跨服务事务？ | XA、Seata AT、TCC、Saga、Outbox |
| 如何保证缓存一致性？ | 先提交数据库再删除缓存，结合可靠重试 |
| 如何解决缓存穿透？ | 布隆过滤器、缓存空值 |
| 如何解决缓存击穿？ | 互斥锁、逻辑过期 |
| 如何解决缓存雪崩？ | 随机过期时间、高可用、限流降级 |
| 如何保证 MQ 消息不丢失？ | 发送确认、持久化、副本、消费确认、补偿 |
| 如何解决 MQ 重复消费？ | 消费记录表 + 本地事务 |
| 如何解决 MQ 消息乱序？ | 同业务同分区 + 顺序消费 + 状态机 |
| 如何解决分布式 ID？ | 雪花算法、Leaf 号段模式 |
| 如何解决支付一致性？ | 支付流水、回调幂等、主动查单、定时对账 |
| 如何解决订单超时关闭？ | 延迟消息 + 定时扫描 + 状态机 |
| 如何排查微服务性能问题？ | 链路追踪、监控指标、慢 SQL、线程池、JVM |

**建议重点掌握以下六套组合方案，实际开发和面试中的复用率很高。**

1. **高并发** —— Redis + 本地缓存 + MQ 削峰 + 服务集群。
2. **接口幂等** —— 业务唯一 ID + 数据库唯一索引 + 状态机。
3. **分布式并发控制** —— Redisson + 数据库条件更新 + 业务流水。
4. **服务稳定性** —— Sentinel + 超时控制 + 线程池隔离 + 有限重试。
5. **事务一致性** —— 本地事务 + 本地消息表 + MQ + 消费幂等 + 补偿对账。
6. **缓存一致性** —— Cache Aside + 事务提交后删除缓存 + 可靠重试 + TTL 兜底。

对于大多数互联网业务，优先通过合理的服务边界减少分布式事务，再根据业务对一致性、实时性和性能的要求选择具体方案。
