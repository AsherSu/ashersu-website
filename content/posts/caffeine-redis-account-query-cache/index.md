---
title: "Caffeine + Redis 多级缓存：账户查询的性能优化与一致性"
date: 2026-10-21T20:47:00+08:00
description: "设计本地缓存与 Redis 共享缓存的读取、失效、版本校验和降级机制，并给出可复现的性能验证方法。"
categories:
  - 性能优化
tags:
  - Caffeine
  - Redis
  - 多级缓存
  - 缓存一致性
  - 性能测试
draft: false
toc: true
---

## 1. 简历要点与单位修正

原文：

> 设计多级缓存架构（本地缓存+Redis 集群），将高频访问的账户信息查询接口响应时间从 220ms 降低至 15m。

`15m` 按上下文应为 `15ms`。建议改为：

> 设计 Caffeine + Redis 多级缓存架构，通过热点账户本地缓存、Redis 共享缓存、失效广播和版本校验，将账户查询接口 P95 响应时间由约 220ms 降至 15ms。

只有在确有压测或生产监控证据时才写具体数值，并准备说明并发量、命中率、数据规模、统计周期和冷启动处理方式。

## 2. 参考

- Caffeine：<https://github.com/ben-manes/caffeine>
- Caffeine Wiki：<https://github.com/ben-manes/caffeine/wiki>
- JetCache：<https://github.com/alibaba/jetcache>
- Redis 客户端缓存：<https://redis.io/docs/latest/develop/clients/client-side-caching/>

Caffeine 提供容量淘汰、时间淘汰、异步刷新、统计和高并发访问能力。JetCache 是可参考的多级缓存框架；若项目需求简单，也可以用 Caffeine + RedisTemplate 显式实现，减少框架隐藏行为。

## 3. 架构

```mermaid
flowchart LR
    REQ[账户查询] --> L1[Caffeine L1]
    L1 -->|miss| L2[Redis Cluster L2]
    L2 -->|miss| DB[(MySQL)]
    DB --> L2
    L2 --> L1
    UPDATE[账户更新] --> DB
    UPDATE --> EVT[失效事件]
    EVT --> L2
    EVT --> L1
```

- L1：进程内，微秒级访问，容量小，允许极短时间不一致。
- L2：跨实例共享，毫秒级访问，降低数据库压力。
- DB：事实源。

## 4. 缓存内容

账户信息需要拆分：

- 账户基础信息：名称、类型、状态、展示信息，可缓存。
- 可用余额：高频变化且影响支付决策，不能仅凭长 TTL 缓存做最终扣款判断。
- 冻结金额：强一致写路径内以数据库或账务存储为准。
- 风控开关：短 TTL，并支持紧急主动失效。
- 敏感字段：脱敏或加密，避免完整银行卡、证件号进入普通缓存。

查询接口可以展示缓存余额，但资金扣减必须执行带版本/余额条件的原子更新：

```sql
UPDATE account
SET available_amount = available_amount - :amount,
    frozen_amount = frozen_amount + :amount,
    version = version + 1
WHERE account_id = :accountId
  AND available_amount >= :amount
  AND status = 'ACTIVE'
  AND version = :version;
```

## 5. 缓存模型

```java
public record AccountCacheValue(
        long accountId,
        String accountName,
        AccountStatus status,
        long availableAmountFen,
        long frozenAmountFen,
        long version,
        Instant loadedAt) {
}
```

必须携带 `version`。异步消息延迟或乱序时，旧版本不能覆盖新版本。

## 6. L1 Caffeine 配置

```java
@Bean
public Cache<Long, AccountCacheValue> accountLocalCache() {
    return Caffeine.newBuilder()
            .maximumSize(20_000)
            .expireAfterWrite(Duration.ofSeconds(30))
            .recordStats()
            .build();
}
```

参数依据：

- `maximumSize` 由单对象内存、实例堆大小和热点账户数量决定。
- L1 TTL 通常短于 L2，限制实例间不一致窗口。
- 账户状态等高风险字段不宜使用很长 `refreshAfterWrite` 静默返回旧值。
- 开启 `recordStats()` 并接入 Micrometer。

不要无界缓存。即使 key 数看似有限，多租户和历史账户也会逐渐占满堆。

## 7. 两级读取

```java
public AccountView getAccount(long accountId) {
    AccountCacheValue local = localCache.getIfPresent(accountId);
    if (local != null) {
        return mapper.toView(local);
    }

    AccountCacheValue shared = redisAccountCache.get(accountId);
    if (shared != null) {
        localCache.put(accountId, shared);
        return mapper.toView(shared);
    }

    AccountCacheValue loaded = accountSingleFlight.execute(
            accountId,
            () -> loadAndPopulate(accountId));
    return mapper.toView(loaded);
}
```

回源时双重检查：

```java
private AccountCacheValue loadAndPopulate(long accountId) {
    AccountCacheValue secondRead = redisAccountCache.get(accountId);
    if (secondRead != null) {
        localCache.put(accountId, secondRead);
        return secondRead;
    }

    AccountCacheValue loaded =
            accountRepository.requireCacheValue(accountId);
    redisAccountCache.put(
            accountId, loaded, ttlWithJitter(Duration.ofMinutes(5)));
    localCache.put(accountId, loaded);
    return loaded;
}
```

single-flight 可使用按 key 的异步加载映射，不能为每个账户创建永久锁对象造成内存泄漏。

## 8. 更新与失效

更新账户：

```text
数据库事务：
  更新 account
  写 account_flow
  写 outbox_event(AccountChanged, version)
提交

事件消费者：
  删除或更新 Redis L2
  广播 L1 invalidation
  各实例删除本地 key
```

如果直接更新缓存，使用版本比较：

```lua
local currentVersion = redis.call('HGET', KEYS[1], 'version')
if (not currentVersion)
   or tonumber(ARGV[1]) >= tonumber(currentVersion) then
    redis.call('HSET', KEYS[1],
        'version', ARGV[1],
        'payload', ARGV[2])
    redis.call('PEXPIRE', KEYS[1], ARGV[3])
    return 1
end
return 0
```

本地缓存失效消息：

```json
{
  "accountId": 10086,
  "version": 42,
  "eventId": "uuid",
  "changedAt": "2026-11-23T10:20:30.123+08:00"
}
```

收到事件时删除 L1 最简单。若选择更新 L1，必须比较版本。

## 9. Pub/Sub 还是 Kafka

Redis Pub/Sub：

- 延迟低、实现简单。
- 订阅者离线时消息丢失。
- 适合“TTL 可兜底的缓存失效提示”。

Kafka：

- 可持久化、可重放、可监控 lag。
- 组件和消费治理更复杂。
- 适合账户状态、余额等重要变更事件。

可以用 Kafka 作为可靠事件主链路，Redis Pub/Sub 作为低延迟加速；即使失效消息丢失，短 L1 TTL 和版本机制仍能收敛。

## 10. 缓存雪崩、击穿和穿透

### 10.1 雪崩

- TTL 添加随机抖动。
- L1 与 L2 使用不同 TTL。
- Redis 故障时限制数据库回源并发。
- 热点数据分批预热。

### 10.2 击穿

- 同 key single-flight。
- 热点 key 在过期前异步刷新。
- 允许旧值的非资金决策页面可短时 stale-while-revalidate。

### 10.3 穿透

- 不存在账户短缓存 10~30 秒。
- 接口鉴权和参数校验。
- 大规模恶意随机 ID 可加 Bloom Filter。
- 创建账户后主动清理空值缓存。

## 11. Redis Cluster 注意事项

- Key 设计：`account:detail:{accountId}`。
- 多 key Lua 或事务需要相同 hash tag，例如 `account:{10086}:detail`。
- 避免大 Value 和高频全量序列化。
- 明确序列化格式和 schema 版本。
- Redis Cluster 故障转移期间不把缓存当强一致存储。
- 热点超级账户可能形成单 key 热点，需要本地缓存和请求合并。

## 12. 冷启动与预热

应用滚动发布后每个实例 L1 都为空。可以：

1. 不做全量预热，按真实流量惰性加载。
2. 从最近热点统计中预热 Top N。
3. 对预热并发和 Redis QPS 限速。
4. 加入随机启动延迟，避免所有实例同时加载。

预热数据必须通过正常版本校验，不能用离线旧快照覆盖新缓存。

## 13. 一致性等级

明确接口语义：

| 场景 | 允许陈旧 | 数据来源 |
| --- | --- | --- |
| 账户列表展示 | 数秒 | L1/L2 |
| 账户状态展示 | 极短 | L1/L2 + 主动失效 |
| 可用余额展示 | 短暂 | L1/L2，标明更新时间 |
| 冻结/扣款决策 | 不允许 | 数据库/账务原子更新 |
| 风控禁用判断 | 极低容忍 | 短缓存 + 版本/回源 |

多级缓存只能优化读取，不能替代账务强一致写模型。

## 14. 如何证明 220ms 到 15ms

需要固定测试条件：

- 环境：实例规格、数据库和 Redis 拓扑。
- 数据：账户数量、单条 payload 大小。
- 流量：并发用户数、目标 QPS、读写比例。
- 指标：P50、P95、P99、错误率。
- 场景：冷缓存、L2 命中、L1 命中分别测试。
- 周期：预热时间和正式采样时间。

示例结果表：

| 场景 | L1 命中率 | L2 命中率 | P95 | DB QPS |
| --- | ---: | ---: | ---: | ---: |
| 无缓存 | 0% | 0% | 220ms | 1800 |
| 仅 Redis | 0% | 96% | 35ms | 72 |
| Caffeine + Redis | 85% | 14% | 15ms | 18 |

该表只是汇报模板，必须替换为项目真实数据。还需检查 P99，避免平均值改善但尾延迟恶化。

性能提升来源应拆解：

- L1 消除大部分网络往返。
- L2 避免数据库查询和连接等待。
- single-flight 降低热点过期时的重复回源。
- 小对象和稳定序列化降低 CPU 与网络开销。

## 15. 监控

Caffeine：

- hit rate、eviction count、load time、estimated size。

Redis：

- hit rate、command latency、connection pool wait、timeout、eviction。

业务：

- 接口 P50/P95/P99。
- DB 回源 QPS。
- 缓存版本落后次数。
- 失效事件端到端延迟。
- 热点 key 排名。
- 空值缓存命中和异常请求量。

## 16. 面试追问

**L1 如何保证多实例一致？**  
通过可靠变更事件或失效广播主动删除，短 TTL 兜底，缓存值版本防止旧消息覆盖；它仍是最终一致缓存。

**余额为什么还能缓存？**  
缓存用于查询展示，实际扣款使用数据库或账务系统的原子条件更新，不能用缓存值直接判断并扣款。

**Redis 已经很快，为什么还需要 Caffeine？**  
热点读取可避免网络往返、序列化和连接池等待，同时降低 Redis QPS；代价是多实例失效治理和短暂陈旧。

**15ms 是平均值吗？**  
建议报告 P95，并同时给出 P99、并发量、命中率和采样条件；只报告平均值可信度不足。

