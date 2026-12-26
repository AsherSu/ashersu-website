---
title: "分布式订单号设计：Snowflake、Redis 租约与时钟回拨"
date: 2025-12-08T21:03:00+08:00
description: "让 Redis 负责 Worker ID 租约、本地 Snowflake 负责高性能发号，并显式处理时钟回拨与租约失效。"
categories:
  - 分布式系统
tags:
  - Snowflake
  - Redis
  - 分布式 ID
  - 时钟回拨
  - 支付系统
draft: false
toc: true
---

## 1. 简历要点

> 结合雪花算法与 Redis 设计全局唯一订单号生成方案，保证分布式环境下订单编号唯一、有序且高效，避免数据库自增主键带来的性能瓶颈。

准确表述应是“趋势递增”，不是严格全局有序。标准 Snowflake 只能保证单节点同毫秒内递增，不同节点之间受时钟和 worker ID 影响，无法承诺严格顺序。

## 2. 开源实现参考

- ShardingSphere Snowflake 主键生成：<https://shardingsphere.apache.org/document/5.5.1/en/user-manual/common-config/builtin-algorithm/keygen/>
- Meituan Leaf：<https://github.com/Meituan-Dianping/Leaf>
- Leaf Snowflake 设计说明：<https://tech.meituan.com/2019/03/07/open-source-project-leaf.html>

Leaf 的 Snowflake 模式使用协调服务持久化 worker ID 和节点信息，并处理弱依赖、时钟校验等问题。这里的核心启示是：worker ID 必须被可靠分配，不能只读取机器 IP 末位或随机生成。

## 3. ID 结构

典型 64 位 Snowflake：

```text
0 | 41 bit timestamp | 10 bit worker | 12 bit sequence
```

- 1 位符号位：保持正数。
- 41 位毫秒时间戳：相对自定义纪元。
- 10 位 worker ID：最多 1024 个节点。
- 12 位序列：单节点每毫秒最多 4096 个 ID。

理论单节点上限约 409.6 万 ID/秒，但真实吞吐受锁、系统时钟和业务封装影响，应以压测结果为准。

## 4. Redis 的正确职责

不建议每生成一个订单号都执行一次 Redis `INCR`：

- Redis 会变成每笔订单的同步依赖。
- 网络抖动直接影响创建订单。
- 主从切换和数据恢复需要额外分析唯一性。
- 雪花算法本地生成的性能优势被抵消。

更合理的组合是：

1. Redis 只负责 worker ID 租约分配和续约。
2. 进程在本地按 Snowflake 生成 ID。
3. worker ID 租约失效时停止发号，避免两个实例同时持有同一 ID。
4. Redis 不可用时，新实例不能启动发号；已持有有效租约的实例可按明确策略短时继续。

## 5. worker ID 租约

Redis key：

```text
idgen:worker:{workerId} = {instanceId}
TTL = 30s
```

实例启动时依次尝试 0~1023：

```text
SET idgen:worker:17 pod-a-uuid NX PX 30000
```

成功后持有 worker 17，每 10 秒续约。续约必须比较 value，防止旧实例误续约新实例的租约：

```lua
if redis.call('get', KEYS[1]) == ARGV[1] then
    return redis.call('pexpire', KEYS[1], ARGV[2])
end
return 0
```

释放同样需要比较 owner：

```lua
if redis.call('get', KEYS[1]) == ARGV[1] then
    return redis.call('del', KEYS[1])
end
return 0
```

## 6. 租约的安全边界

仅有 TTL 仍存在暂停风险：

1. 实例 A 持有 worker 17。
2. A 发生长时间 Full GC，租约过期。
3. 实例 B 获得 worker 17 并发号。
4. A 恢复后若继续发号，就可能冲突。

因此生成器必须维护租约状态：

```java
public final class WorkerLease {
    private final AtomicReference<LeaseState> state =
            new AtomicReference<>(LeaseState.INITIALIZING);
    private volatile long validUntilNanos;

    public void assertValid(long safetyWindowNanos) {
        long now = System.nanoTime();
        if (state.get() != LeaseState.ACTIVE
                || now + safetyWindowNanos >= validUntilNanos) {
            throw new IdGeneratorUnavailableException();
        }
    }
}
```

续约失败达到阈值或接近租约边界时，生成器进入只拒绝发号的 `FENCED` 状态。这里使用单调时钟计算本地租约剩余时间，避免系统墙上时钟调整影响租约判断。

更严格的方案可以在 worker 租约中增加 generation/fencing token，并把 token 纳入 ID 位或写入审计字段。否则 Redis 故障转移造成旧数据回滚时，仍需依赖数据库唯一约束作为最终防线。

## 7. Snowflake 实现骨架

```java
public final class SnowflakeIdGenerator {

    private static final long WORKER_BITS = 10L;
    private static final long SEQUENCE_BITS = 12L;
    private static final long MAX_WORKER_ID = (1L << WORKER_BITS) - 1;
    private static final long SEQUENCE_MASK = (1L << SEQUENCE_BITS) - 1;
    private static final long WORKER_SHIFT = SEQUENCE_BITS;
    private static final long TIMESTAMP_SHIFT =
            WORKER_BITS + SEQUENCE_BITS;

    private final long epochMillis;
    private final long workerId;
    private final WorkerLease lease;

    private long lastTimestamp = -1L;
    private long sequence;

    public SnowflakeIdGenerator(
            long epochMillis,
            long workerId,
            WorkerLease lease) {
        if (workerId < 0 || workerId > MAX_WORKER_ID) {
            throw new IllegalArgumentException("invalid workerId");
        }
        this.epochMillis = epochMillis;
        this.workerId = workerId;
        this.lease = lease;
    }

    public synchronized long nextId() {
        lease.assertValid(Duration.ofSeconds(2).toNanos());
        long timestamp = currentTimeMillis();

        if (timestamp < lastTimestamp) {
            throw new ClockMovedBackwardsException(
                    lastTimestamp - timestamp);
        }

        if (timestamp == lastTimestamp) {
            sequence = (sequence + 1) & SEQUENCE_MASK;
            if (sequence == 0) {
                timestamp = waitNextMillis(lastTimestamp);
            }
        } else {
            sequence = 0L;
        }

        lastTimestamp = timestamp;
        return ((timestamp - epochMillis) << TIMESTAMP_SHIFT)
                | (workerId << WORKER_SHIFT)
                | sequence;
    }
}
```

生产实现还需要处理：

- 等待下一毫秒的最大时长。
- 线程中断。
- 当前时间早于自定义纪元。
- 进程启动时的历史时间检查。
- 指标和熔断状态。

## 8. 时钟回拨

时钟回拨是 Snowflake 的主要风险。不能简单地把 `lastTimestamp` 重置为当前时间。

处理策略：

- 小幅回拨，例如不超过 5ms：等待到 `lastTimestamp`。
- 中等回拨：拒绝发号并告警，避免阻塞大量业务线程。
- 启动时回拨：从 Redis 或本地持久文件读取该 worker 上次发号时间，当前时间未追平前不启动。
- 大幅回拨：摘除实例并修复 NTP/宿主机时间。

容器环境中需要监控宿主机时间同步，禁止运维直接大幅回调系统时钟。

## 9. 订单号外观

数据库主键可直接使用 `BIGINT` Snowflake ID。对外订单号可增加业务前缀和校验信息：

```text
P20261123{snowflakeBase36}{checkDigit}
```

原则：

- 不把身份证、手机号等敏感信息编码进订单号。
- 前缀不承担数据库路由的唯一来源，除非版本化并有兼容方案。
- 不使用过长随机 UUID 作为聚簇主键，避免 InnoDB 页分裂和索引膨胀。
- 对外字符串订单号和内部 `BIGINT` 主键可并存。

若分库分表需要从订单号解析路由，可预留明确版本和路由位：

```text
version | timestamp | route | worker | sequence
```

路由位设计后不能随意改变，扩容应通过虚拟桶映射而不是重解释历史 ID。

## 10. 数据库兜底

无论算法如何，数据库仍需唯一约束：

```sql
PRIMARY KEY (id),
UNIQUE KEY uk_pay_order_no (pay_order_no)
```

检测到重复键时必须：

1. 停止当前 worker 发号。
2. 告警并记录 worker ID、实例 ID、时间戳和 ID。
3. 不在业务层无限重试生成，避免掩盖系统性冲突。

## 11. 高可用策略

- Redis 集群用于 worker 租约，但应评估故障转移时的数据一致性。
- 新实例拿不到 worker ID 时启动失败，不随机降级。
- 续租失败进入保护状态并拒绝发号。
- 生成器状态通过健康检查暴露。
- worker 占用率过高时告警，提前扩展位分配或迁移方案。
- Redis keyspace 通知不能作为租约正确性的唯一依据。

对唯一性要求极高且无法接受 Redis 弱一致窗口的场景，优先使用 ZooKeeper/etcd 临时顺序节点分配 worker，或采用数据库号段模式。不要为了简历关键词强行组合 Snowflake 与 Redis。

## 12. 验证

- 多进程并发生成亿级 ID，验证无重复。
- 固定时间戳压测序列溢出。
- 模拟 1ms、10ms、1s 时钟回拨。
- 模拟 Full GC 超过租约 TTL，恢复后必须拒绝发号。
- 模拟 Redis 短暂不可用和主从切换。
- 验证 ID 趋势递增和数据库索引写入性能。
- 记录每秒生成量、等待下一毫秒次数、租约续期延迟和回拨次数。

## 13. 面试追问

**Redis 在方案中做什么？**  
负责低频的 worker ID 协调和租约，不参与每个 ID 的生成。

**能保证严格递增吗？**  
不能。能保证单 worker 在时钟正常时单调递增，整体趋势递增且唯一。

**Redis 挂了怎么办？**  
已有租约的实例只在安全窗口内继续，新实例不能取 worker；接近租约边界时停止发号，恢复后重新确认所有权。

**为什么还要数据库唯一索引？**  
分布式协调、时钟和故障转移都可能存在实现缺陷，唯一索引是检测冲突的最后防线。

