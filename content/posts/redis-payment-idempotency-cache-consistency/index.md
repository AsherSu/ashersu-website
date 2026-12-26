---
title: "Redis 在支付系统中的正确用法：缓存、幂等与分布式锁"
date: 2026-04-11T14:52:00+08:00
description: "区分缓存、业务幂等和分布式锁的职责，并通过唯一约束、版本控制和可靠失效降低一致性风险。"
categories:
  - Redis
tags:
  - Redis
  - 分布式锁
  - 接口幂等
  - 缓存一致性
  - 支付系统
draft: false
toc: true
---

## 1. 简历要点

> 使用 Redis 缓存支付通道配置及高频订单数据，通过分布式锁和业务幂等键防止重复提交与重复支付，并采用过期时间、延迟双删等机制降低缓存与数据库不一致的风险。

这里要区分三个问题：

- 缓存：减少读取数据库的压力。
- 幂等：同一业务请求重复到达时只产生一次业务效果。
- 分布式锁：减少同一资源的并发执行。

锁不是幂等，缓存也不是事实源。支付正确性最终由数据库唯一约束、状态条件更新和渠道请求号保证。

## 2. 参考

- Redis `SET`：<https://redis.io/docs/latest/commands/set/>
- Redis 分布式锁：<https://redis.io/docs/latest/develop/clients/patterns/distributed-locks/>
- Redis 客户端缓存与失效通知：<https://redis.io/docs/latest/develop/clients/client-side-caching/>

Redis 官方锁模式强调唯一随机 value，以及释放时“比较 owner 再删除”。不能直接 `DEL lockKey`，否则可能删除已被其他请求重新获取的锁。

## 3. 缓存对象分类

| 数据 | 特征 | 策略 |
| --- | --- | --- |
| 支付通道配置 | 读多写少，变更需快速生效 | Cache Aside + 版本号 + 主动失效 |
| 订单摘要 | 高频查询，状态变化频繁 | 短 TTL + 状态变更后删除 |
| 终态订单 | 基本不再变化 | 较长 TTL |
| 商户限额/开关 | 高风险配置 | 短 TTL，本地缓存谨慎使用 |
| 证书私钥 | 高敏感 | 不以普通明文 Redis 缓存 |

高风险配置不能只依赖长 TTL。关闭通道、撤销证书等操作应主动广播失效，并允许服务端立即拒绝旧版本。

## 4. Cache Aside

读取：

```java
public ChannelConfigView getConfig(long configId) {
    String key = "pay:channel-config:" + configId;
    ChannelConfigView cached = redisCache.get(key);
    if (cached != null) {
        return cached;
    }

    return singleFlight.execute(key, () -> {
        ChannelConfigView secondRead = redisCache.get(key);
        if (secondRead != null) {
            return secondRead;
        }
        ChannelConfigView loaded = configRepository.requireView(configId);
        redisCache.set(key, loaded, ttlWithJitter(Duration.ofMinutes(10)));
        return loaded;
    });
}
```

写入：

```text
更新数据库事务提交
  -> 删除 Redis key
  -> 发布配置失效事件
  -> 各节点删除本地缓存
```

通常选择“更新数据库后删除缓存”，而不是同时更新缓存。删除操作更简单，后续读会从数据库重建。

## 5. TTL 抖动与缓存穿透

同类 key 使用完全相同 TTL，可能同时过期造成数据库尖峰：

```java
Duration ttlWithJitter(Duration base) {
    long jitterSeconds = ThreadLocalRandom.current().nextLong(0, 60);
    return base.plusSeconds(jitterSeconds);
}
```

不存在的配置或订单可短时缓存空值：

```text
pay:order:null:{orderNo} = 1, TTL 30s
```

但写入新订单时必须删除对应空值缓存。对恶意随机 key 查询还应使用鉴权、限流或 Bloom Filter，不能只依赖缓存空对象。

## 6. 缓存击穿

热点 key 过期时，多个线程可能同时回源。可选：

- 进程内 single-flight。
- Redis 短租约锁。
- 逻辑过期，由后台线程刷新。
- Caffeine `LoadingCache` 合并同 key 加载。

支付查询允许短暂旧数据时，可使用“逻辑过期 + 异步刷新”；涉及是否允许支付的配置，应回源并以数据库最新版本为准。

## 7. 业务幂等键

入口要求调用方提供稳定的 `request_no`：

```text
tenant_id + api_type + request_no
```

数据库：

```sql
CREATE TABLE idempotent_request (
    tenant_id      BIGINT       NOT NULL,
    api_type       VARCHAR(32)  NOT NULL,
    request_no     VARCHAR(64)  NOT NULL,
    request_hash   CHAR(64)     NOT NULL,
    business_no    VARCHAR(32)  NULL,
    status         TINYINT      NOT NULL,
    response_data  JSON         NULL,
    expire_at      DATETIME(3)  NOT NULL,
    created_at     DATETIME(3)  NOT NULL,
    updated_at     DATETIME(3)  NOT NULL,
    PRIMARY KEY (tenant_id, api_type, request_no)
);
```

处理规则：

1. 首次请求插入 `PROCESSING`。
2. 相同 key 且请求摘要相同：
   - `SUCCESS`：返回首次响应。
   - `PROCESSING`：返回处理中或查询原业务。
   - `FAILED_RETRYABLE`：按规则重试。
3. 相同 key 但请求摘要不同：拒绝，防止调用方误复用请求号。

Redis 可做快速拦截，但数据库唯一键是最终幂等保证。

## 8. 原子占位

快速入口：

```text
SET pay:idem:{tenant}:{api}:{requestNo} requestHash NX PX 30000
```

可能结果：

- 成功：当前请求获得短期处理权。
- 失败：读取已有值，校验请求摘要并查询数据库幂等记录。

Redis 占位成功后进程崩溃，TTL 会释放；数据库中的 `PROCESSING` 需要超时恢复。Redis 不应永久保存唯一业务结果而没有数据库记录。

## 9. 防重复支付

防止重复提交不等于防止重复扣款。完整链路包括：

1. 创建支付请求使用业务幂等键。
2. `pay_attempt` 对 `pay_order_no + request_no` 建唯一约束。
3. 订单状态必须处于可支付状态。
4. 同一支付尝试调用渠道时复用稳定的渠道请求号。
5. 渠道超时后先查单，不立即创建新支付尝试。
6. 回调使用通知 ID 和状态 CAS 幂等。

可用短锁降低并发调用：

```text
lock:pay:{payOrderNo}
```

但锁释放后请求仍可能重来，真正的业务幂等必须持续存在。

## 10. 安全释放锁

获取：

```text
SET lock:pay:P20261123... 9c0b... NX PX 10000
```

释放 Lua：

```lua
if redis.call('get', KEYS[1]) == ARGV[1] then
    return redis.call('del', KEYS[1])
end
return 0
```

锁 TTL 应覆盖正常执行时间并留有余量。若使用自动续租，需要处理进程暂停、续租线程失效和业务线程已超时等情况。外部支付调用时间不可控，更推荐锁只保护本地“创建支付尝试”短事务，而不是覆盖整个渠道调用。

## 11. 延迟双删

常见流程：

```text
删除缓存
更新数据库
等待一小段时间
再次删除缓存
```

或：

```text
更新数据库
删除缓存
延迟再次删除
```

第二次删除用于清理并发旧读可能回填的旧值，但它不是一致性证明：

- 延迟时间无法覆盖所有慢查询。
- 第二次删除可能失败。
- 进程重启可能丢失内存中的延迟任务。
- 数据库复制延迟可能让回源继续读到旧值。

改进方式：

1. 数据库事务提交后发送可靠缓存失效事件。
2. 消费者执行立即删除和延迟删除。
3. 删除失败进入重试和死信。
4. 缓存值携带数据库版本，旧版本不得覆盖新版本。

## 12. 版本化缓存

```json
{
  "version": 18,
  "data": {
    "enabled": true,
    "dailyLimitFen": 50000000
  }
}
```

数据库更新：

```sql
UPDATE channel_config
SET enabled = :enabled,
    version = version + 1
WHERE id = :id
  AND version = :expectedVersion;
```

异步刷新写缓存时使用 Lua 比较版本：

```lua
local current = redis.call('HGET', KEYS[1], 'version')
if (not current) or tonumber(ARGV[1]) >= tonumber(current) then
    redis.call('HSET', KEYS[1], 'version', ARGV[1], 'data', ARGV[2])
    redis.call('PEXPIRE', KEYS[1], ARGV[3])
    return 1
end
return 0
```

这样可防止延迟到达的旧事件覆盖新配置。

## 13. Redis 故障降级

- 查询缓存失败：有限流地回源数据库，不可瞬间放开全部流量。
- 幂等 Redis 失败：仍依靠数据库唯一约束，延迟可能上升但正确性不丢。
- 锁服务失败：核心短事务可直接竞争数据库唯一键/CAS；高风险外部调用应拒绝或进入异步队列。
- 配置缓存失败：读取数据库并使用短进程缓存；安全开关无法确认时采用保守策略。

不能把 Redis 异常统一吞掉后继续执行，否则可能绕过幂等和风险控制。

## 14. 监控

- 缓存命中率、回源 QPS、加载 P95/P99。
- 热点 key、big key、过期/淘汰数量。
- 幂等命中、摘要冲突、处理中超时数量。
- 分布式锁等待、获取失败、持有时长、续租失败。
- 缓存失效事件积压和失败。
- 数据库版本与缓存版本不一致抽样。

## 15. 面试追问

**有分布式锁为什么还要唯一索引？**  
锁是有租约的协调手段，可能过期或失效；唯一索引和状态条件是持久化事实层的最终约束。

**延迟双删能保证一致吗？**  
不能，只能降低并发旧读回填造成的不一致窗口。可靠失效事件、版本控制和 TTL 共同降低风险。

**支付接口超时能否立即重试？**  
不能直接发起新扣款，应复用原请求号并优先查渠道状态，避免原请求实际成功导致重复扣款。

**为什么缓存支付通道配置要带版本？**  
配置变更事件可能乱序或延迟，版本可以阻止旧配置覆盖新配置，并支持审计支付尝试使用的配置快照。

