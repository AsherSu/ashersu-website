---
title: "超时订单关闭实践：XXL-JOB 分片、线程池与游标分页"
date: 2025-07-16T20:34:00+08:00
description: "设计可分片、可背压且幂等的超时订单关闭任务，处理任务重试、并发支付和渠道未知状态。"
categories:
  - 分布式系统
tags:
  - XXL-JOB
  - 线程池
  - 游标分页
  - 幂等
  - 支付系统
draft: false
toc: true
---

## 1. 简历要点

> 使用 XXL-JOB、线程池及分页分批处理机制优化超时订单关闭任务，通过合理配置线程池参数和任务分片提高订单扫描与并行处理效率，并使用幂等校验避免重复关闭。

目标不是“扫描出所有超时订单然后多线程关闭”，而是在多执行器、多线程、任务重试和线上订单并发支付的情况下，仍然做到不漏单、不重复产生副作用、不误关已支付订单。

## 2. XXL-JOB 分片机制

XXL-JOB 的“分片广播”会让执行器集群中的每个节点执行一次任务，并传入：

```java
int shardIndex = XxlJobHelper.getShardIndex();
int shardTotal = XxlJobHelper.getShardTotal();
```

官方文档和示例：

- <https://github.com/xuxueli/xxl-job/blob/master/doc/XXL-JOB官方文档.md>
- <https://github.com/xuxueli/xxl-job/blob/master/xxl-job-executor-samples/xxl-job-executor-sample-frameless/src/main/java/com/xxl/job/executor/sample/frameless/jobhandler/SampleXxlJob.java>

业务查询必须使用与分片规则一致的条件，例如：

```sql
MOD(id, :shardTotal) = :shardIndex
```

若订单本身已按库表分片，更推荐让各执行器处理确定的逻辑分片范围，避免 `MOD()` 破坏普通索引使用。

## 3. 表结构与索引

核心字段示例：

```sql
CREATE TABLE pay_order (
    id              BIGINT       NOT NULL,
    pay_order_no    VARCHAR(32)  NOT NULL,
    status          TINYINT      NOT NULL,
    expire_time     DATETIME(3)  NOT NULL,
    channel_code    VARCHAR(32)  NULL,
    channel_order_no VARCHAR(64) NULL,
    version         INT          NOT NULL DEFAULT 0,
    updated_at      DATETIME(3)  NOT NULL,
    PRIMARY KEY (id),
    UNIQUE KEY uk_pay_order_no (pay_order_no),
    KEY idx_timeout_scan (status, expire_time, id)
);
```

扫描 SQL：

```sql
SELECT id, pay_order_no, channel_code, channel_order_no, version
FROM pay_order
WHERE status IN (0, 1)
  AND expire_time < :now
  AND id > :lastId
  AND MOD(id, :shardTotal) = :shardIndex
ORDER BY id
LIMIT :batchSize;
```

`status, expire_time, id` 组合索引支持按状态和过期时间过滤、按 ID 游标继续。若 `MOD(id)` 导致扫描成本高，可增加稳定的 `job_bucket` 字段：

```sql
job_bucket TINYINT NOT NULL,
KEY idx_timeout_bucket (job_bucket, status, expire_time, id)
```

创建订单时计算 `job_bucket = hash(pay_order_no) & 63`。XXL-JOB 节点处理满足 `job_bucket % shardTotal = shardIndex` 的桶。桶数固定、执行器数可变，扩缩容时仍能覆盖全部桶。

## 4. 为什么不用 offset 分页

```sql
LIMIT 100000, 500
```

数据库需要跳过大量记录，页数越大成本越高；同时前面记录的状态不断变化，可能导致跳页或重复。游标分页使用稳定排序键：

```sql
WHERE id > :lastId ORDER BY id LIMIT 500
```

每批结束后将最后一条 ID 作为下一批游标。任务本身无需保存永久游标，因为每次都只扫描“仍为待支付/支付中且已过期”的记录；已处理记录自然从条件中消失。

## 5. 任务结构

```java
@Component
public class TimeoutOrderCloseJob {

    private final TimeoutOrderScanner scanner;
    private final ThreadPoolTaskExecutor closeExecutor;

    @XxlJob("timeoutOrderCloseJob")
    public void execute() {
        int shardIndex = XxlJobHelper.getShardIndex();
        int shardTotal = XxlJobHelper.getShardTotal();
        Instant deadline = Instant.now().plus(Duration.ofMinutes(4));

        long lastId = 0L;
        int submitted = 0;

        while (Instant.now().isBefore(deadline)) {
            List<TimeoutOrderCandidate> batch =
                    scanner.nextBatch(shardIndex, shardTotal, lastId, 500);
            if (batch.isEmpty()) {
                break;
            }

            for (TimeoutOrderCandidate candidate : batch) {
                closeExecutor.execute(
                        () -> scanner.closeSafely(candidate.orderNo()));
                submitted++;
            }
            lastId = batch.get(batch.size() - 1).id();
            waitWhenQueueIsBusy(closeExecutor);
        }

        waitForSubmittedTasks(closeExecutor, submitted, deadline);
        XxlJobHelper.log(
                "timeout close finished, shard={}/{}, submitted={}",
                shardIndex, shardTotal, submitted);
    }
}
```

任务需要限制本次运行时间，避免上一次仍未结束下一次又触发。XXL-JOB 阻塞策略可选“单机串行”，业务层仍要保持幂等，因为失败重试、人工重跑和多分片配置变更仍可能产生重复处理。

## 6. 线程池配置

支付通道关闭或查单属于 I/O 密集任务，线程数不能只按 CPU 核数配置。可用 Little's Law 做初始估算：

```text
并发数 ≈ 目标吞吐量 × 平均响应时间
```

例如目标 100 次/秒，渠道平均耗时 200ms，理论并发约 20。考虑抖动可从 24~32 开始压测，但必须受以下约束：

- 渠道 QPS 和连接池上限。
- 数据库连接池上限。
- 单机 CPU、内存及上下文切换。
- 下游超时和重试放大。

```java
@Bean
public ThreadPoolTaskExecutor timeoutCloseExecutor() {
    ThreadPoolTaskExecutor executor = new ThreadPoolTaskExecutor();
    executor.setCorePoolSize(16);
    executor.setMaxPoolSize(32);
    executor.setQueueCapacity(1000);
    executor.setKeepAliveSeconds(60);
    executor.setThreadNamePrefix("timeout-close-");
    executor.setRejectedExecutionHandler(
            new ThreadPoolExecutor.CallerRunsPolicy());
    executor.setWaitForTasksToCompleteOnShutdown(true);
    executor.setAwaitTerminationSeconds(30);
    executor.initialize();
    return executor;
}
```

`CallerRunsPolicy` 会在队列满时让扫描线程参与处理，形成自然背压。不能使用无界队列，否则下游变慢时可能堆积大量订单对象并造成长尾延迟或内存问题。

## 7. 单笔关闭流程

订单过期不等于可以直接本地关闭。支付中订单应先查渠道：

```java
public void closeSafely(String orderNo) {
    PayOrderSnapshot order = payOrderQueryService.require(orderNo);
    if (!order.isClosable() || !order.isExpired(clock.instant())) {
        return;
    }

    if (order.requiresChannelQuery()) {
        ChannelQueryResult queryResult = channelGateway.query(order);
        if (queryResult.isSuccess()) {
            paymentResultService.markSuccess(orderNo, queryResult);
            return;
        }
        if (queryResult.isUnknown()) {
            retryService.scheduleQuery(orderNo);
            return;
        }
    }

    if (order.requiresChannelClose()) {
        ChannelCloseResult closeResult = channelGateway.close(order);
        if (closeResult.isUnknown()) {
            retryService.scheduleQuery(orderNo);
            return;
        }
    }

    payOrderService.closeExpired(orderNo, order.version());
}
```

## 8. 幂等与 CAS

最终关闭使用条件更新：

```sql
UPDATE pay_order
SET status = 5,
    close_reason = 'TIMEOUT',
    closed_at = NOW(3),
    version = version + 1,
    updated_at = NOW(3)
WHERE pay_order_no = :orderNo
  AND status IN (0, 1)
  AND expire_time < NOW(3)
  AND version = :expectedVersion;
```

影响行数：

- `1`：本线程成功关闭。
- `0`：订单已被回调、查单或其他任务推进，重新查询后按最新状态结束。

只依赖 Redis 锁不够。锁会过期、网络会分区、任务会重试；数据库状态条件才是最终正确性边界。Redis 锁可用于减少同一订单的重复渠道调用，但不能替代 CAS。

## 9. 数据库批量认领方案

当单笔任务量非常大时，可以先认领再执行：

```sql
UPDATE pay_order
SET close_job_status = 1,
    close_job_owner = :workerId,
    close_job_time = NOW(3)
WHERE id IN (...)
  AND close_job_status = 0
  AND status IN (0, 1);
```

处理完成后写成功；认领后超时未完成的记录由回收任务释放。该方案减少重复外部调用，但引入了租约回收复杂度。订单量不大时，使用状态 CAS 和渠道请求幂等号通常更简单。

## 10. 重试策略

- 数据库死锁或瞬时连接失败：短间隔指数退避。
- 渠道限流：尊重 `Retry-After` 或配置退避，不立即并发重试。
- 网络超时：标记未知并进入查单，不直接重新关闭或重新支付。
- 参数错误、订单不存在：记录终态失败，不重试。
- 连续失败超过阈值：进入补偿表或死信队列，触发告警和人工处理。

每次重试都复用同一业务请求号，防止渠道侧重复操作。

## 11. 监控指标

- 每次调度扫描数、提交数、成功关闭数、已由其他线程处理数。
- 渠道查单成功/失败/未知数量。
- 单批查询耗时、单订单处理 P95/P99。
- 线程池 active、queue size、rejected count。
- 超时订单积压量与最老订单年龄。
- 任务分片间处理量倾斜。
- 数据库扫描行数和慢 SQL。

不能只记录“任务成功”。调度成功但关闭任务积压，同样是业务故障。

## 12. 面试追问

**任务重跑会不会重复关闭？**  
会重复扫描，但不会重复改变业务状态。数据库条件更新、渠道请求号复用和状态终态判断共同保证幂等。

**为什么线程越多不一定越快？**  
吞吐受渠道 QPS、HTTP 连接池和数据库连接池约束。过多线程会造成排队、限流、超时和重试放大。

**支付回调和关闭任务并发怎么办？**  
二者都使用合法前置状态的条件更新。只有一个更新成功，失败方读取最新状态后结束或执行补偿。

**如何防止漏单？**  
每次任务从数据库当前条件重新扫描，不依赖一次性内存列表；未知状态持续查单，另有积压监控和对账兜底。

