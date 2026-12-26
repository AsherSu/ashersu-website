---
title: "支付状态最终一致性：Kafka、Outbox 与幂等消费"
date: 2026-02-19T19:28:00+08:00
description: "基于 Transactional Outbox、至少一次投递和幂等消费，构建可补偿、可重放的支付状态事件链路。"
categories:
  - 分布式系统
tags:
  - Kafka
  - Transactional Outbox
  - 最终一致性
  - 幂等消费
  - 支付系统
draft: false
toc: true
---

## 1. 简历要点与术语纠正

原表述：

> 使用 Kafka 事务消息重构支付状态流转，通过本地事务、事务回查、异常重试和补偿任务保证支付结果最终一致；结合业务唯一键与消费记录实现消息幂等。

Kafka 原生事务与 RocketMQ“半消息 + Broker 回查本地事务”不是同一个机制。Kafka 没有通用的 Broker 主动回查业务数据库事务接口。Spring Kafka 可以同步数据库事务和 Kafka 事务，但提交顺序仍可能在极端故障下产生单边成功。

更严谨的简历表述：

> 基于 Kafka 与 Transactional Outbox 重构支付状态事件流转，在本地事务内完成订单状态、交易流水和事件记录，通过事件发布重试、幂等消费、死信及定时补偿实现业务最终一致性。

若项目确实使用自研事务消息服务，应明确“回查”由自研发布器或补偿任务实现，而不是 Kafka Broker 原生能力。

## 2. 官方依据

- Kafka 设计与 Exactly-once：<https://kafka.apache.org/documentation/#semantics>
- Kafka Producer 事务配置：<https://kafka.apache.org/documentation/#producerconfigs_transactional.id>
- Spring Kafka 事务：<https://docs.spring.io/spring-kafka/reference/kafka/transactions.html>
- Spring Kafka Exactly Once Semantics：<https://docs.spring.io/spring-kafka/reference/kafka/exactly-once.html>
- Transactional Outbox 模式：<https://microservices.io/patterns/data/transactional-outbox.html>
- Debezium Outbox Event Router：<https://debezium.io/documentation/reference/stable/transformations/outbox-event-router.html>

Kafka EOS 适合 Kafka `read -> process -> write` 链路。支付订单写 MySQL、事件写 Kafka 是两个资源，不能只靠 `enable.idempotence=true` 就宣称端到端 exactly-once。

## 3. 推荐架构：Transactional Outbox

```mermaid
sequenceDiagram
    participant C as 支付回调/查单
    participant S as 支付服务
    participant DB as MySQL
    participant P as Outbox Publisher/CDC
    participant K as Kafka
    participant D as 下游消费者

    C->>S: 支付结果
    S->>DB: 事务：CAS更新订单
    S->>DB: 事务：写交易流水
    S->>DB: 事务：写outbox_event
    DB-->>S: commit
    P->>DB: 读取未发布事件或CDC
    P->>K: 发布事件
    K-->>P: ack
    P->>DB: 标记已发布（轮询模式）
    K->>D: 至少一次投递
    D->>D: 幂等处理
```

本地事务只包含 MySQL 写入，因此原子性可由数据库保证。发布器失败不会丢事件；事件可能重复，消费者必须幂等。

## 4. 事件表

```sql
CREATE TABLE outbox_event (
    id              BIGINT       NOT NULL,
    event_id        VARCHAR(36)  NOT NULL,
    aggregate_type  VARCHAR(32)  NOT NULL,
    aggregate_id    VARCHAR(32)  NOT NULL,
    event_type      VARCHAR(64)  NOT NULL,
    event_version   INT          NOT NULL,
    partition_key   VARCHAR(64)  NOT NULL,
    payload         JSON         NOT NULL,
    status          TINYINT      NOT NULL DEFAULT 0,
    retry_count     INT          NOT NULL DEFAULT 0,
    next_retry_at   DATETIME(3)  NULL,
    created_at      DATETIME(3)  NOT NULL,
    published_at    DATETIME(3)  NULL,
    PRIMARY KEY (id),
    UNIQUE KEY uk_event_id (event_id),
    KEY idx_publish_scan (status, next_retry_at, id),
    KEY idx_aggregate (aggregate_type, aggregate_id, id)
);
```

事件 payload 只保存消费者需要的稳定快照。不要直接序列化 JPA/MyBatis Entity，避免字段变化、延迟加载和敏感信息泄露。

## 5. 订单事务

```java
@Transactional
public void markPaid(PaymentSucceeded command) {
    PayOrder order = payOrderRepository.require(command.payOrderNo());

    if (order.isPaid()) {
        verifySamePayment(order, command);
        return;
    }
    orderTransitPolicy.requireTransition(
            order.getStatus(), PayOrderStatus.PAID);

    int updated = payOrderRepository.markPaid(
            order.getPayOrderNo(),
            order.getStatus(),
            command.channelOrderNo(),
            command.paidAt(),
            order.getVersion());
    if (updated == 0) {
        throw new ConcurrentOrderUpdateException(order.getPayOrderNo());
    }

    tradeFlowRepository.insert(TradeFlow.paymentSuccess(order, command));
    outboxRepository.insert(PaymentEventFactory.paid(order, command));
}
```

状态、流水和事件要么一起提交，要么一起回滚。事件使用全局 `event_id`，同一业务事实只创建一个逻辑事件；若事务重试，唯一约束用于识别重复。

## 6. 事件发布方式

### 6.1 数据库轮询发布

发布器按主键游标或 `SKIP LOCKED` 认领事件，发送成功后标记。优点是实现直观；缺点是轮询延迟和更新压力。

```sql
SELECT *
FROM outbox_event
WHERE status = 0
  AND (next_retry_at IS NULL OR next_retry_at <= NOW(3))
ORDER BY id
LIMIT 200
FOR UPDATE SKIP LOCKED;
```

不支持 `SKIP LOCKED` 或使用分库分表时，可以按桶扫描并使用租约字段认领。

### 6.2 CDC 发布

Debezium 读取 Binlog，Outbox Event Router 将事件转换为 Kafka 消息。优点是减少业务库轮询和状态更新；缺点是增加 CDC 组件运维、Schema 管理和重放治理。

无论哪种方式，都可能在“Kafka 已成功、数据库发布标记未成功”时重复发送，因此消费幂等不可省略。

## 7. Topic 与分区键

```text
topic: payment-order-events
key: pay_order_no
event types:
  PaymentAccepted
  PaymentSucceeded
  PaymentFailed
  PaymentClosed
  RefundSucceeded
```

同一订单使用相同 key，使其通常进入同一分区并保持分区内顺序。Kafka 只保证分区内有序，不保证整个 Topic 全局有序。

事件必须包含：

```json
{
  "eventId": "2ed99b70-...",
  "eventType": "PaymentSucceeded",
  "eventVersion": 1,
  "aggregateId": "P20261123...",
  "aggregateVersion": 4,
  "occurredAt": "2026-11-23T10:20:30.123+08:00",
  "traceId": "a41...",
  "data": {
    "tenantId": 1024,
    "amountFen": 120000,
    "channelCode": "WECHAT"
  }
}
```

`eventVersion` 用于消息结构演进，`aggregateVersion` 用于识别订单事件乱序或重复。

## 8. 消费幂等

消费记录表：

```sql
CREATE TABLE consumed_event (
    consumer_group VARCHAR(64) NOT NULL,
    event_id       VARCHAR(36) NOT NULL,
    aggregate_id   VARCHAR(32) NOT NULL,
    consumed_at    DATETIME(3) NOT NULL,
    PRIMARY KEY (consumer_group, event_id)
);
```

消费者事务：

```java
@KafkaListener(topics = "payment-order-events")
@Transactional
public void consume(PaymentEvent event) {
    boolean firstConsumption = consumedEventRepository.tryInsert(
            "settlement-service", event.eventId(), event.aggregateId());
    if (!firstConsumption) {
        return;
    }

    settlementService.apply(event);
}
```

`tryInsert` 和业务更新必须在同一数据库事务中。如果先插消费记录后业务失败并提交，消息会被永久跳过；如果业务提交后消费记录失败，又会重复执行。

更简单的情况可直接利用业务唯一键：

```sql
UNIQUE KEY uk_settlement_request (pay_order_no, settlement_type)
```

幂等表适合统一治理，业务唯一约束是最终防线。两者可同时使用。

## 9. 乱序处理

即使同订单使用相同 Kafka key，也可能因重放、人工补发、跨 Topic 或生产配置错误出现乱序。消费者应检查：

```sql
UPDATE settlement_order
SET pay_status = :newStatus,
    source_version = :eventVersion
WHERE pay_order_no = :orderNo
  AND source_version < :eventVersion;
```

对不允许跳版本的业务：

1. 收到版本 5，而当前是 3。
2. 暂存事件并主动查询订单快照或等待版本 4。
3. 超时后进入补偿队列。

不要只按消息到达顺序无条件覆盖状态。

## 10. 重试与死信

异常分类：

- 瞬时错误：数据库连接失败、网络超时，指数退避重试。
- 数据未就绪：短延迟重试。
- 数据格式错误：直接进入 DLT，避免阻塞分区。
- 业务冲突：记录上下文并进入人工或补偿流程。

Spring Kafka 可配置重试 Topic 或 DLT。关键字段：

```text
original_topic
original_partition
original_offset
event_id
aggregate_id
exception_class
exception_message
retry_count
first_failed_at
last_failed_at
```

死信不是终点，需要告警、查询页面、重放工具和审计记录。

## 11. 补偿任务

至少包括：

1. 扫描长时间未发布的 Outbox 事件。
2. 扫描支付成功但缺失结算单的订单。
3. 扫描渠道已成功但本地仍支付中的订单。
4. 比对订单状态、交易流水和事件版本。
5. 对修复动作写补偿流水和审计事件。

补偿 SQL 应走明确索引，按时间窗口和游标分批，不能每日全表扫描。

## 12. 为什么不直接“双写”

错误示例：

```java
@Transactional
public void pay() {
    updateMysql();
    kafkaTemplate.send(event);
}
```

`@Transactional` 默认只管理数据库事务。即使同时启用 Kafka 事务，也存在提交顺序：

- DB 先提交，Kafka 后提交失败：数据库有状态、消息缺失。
- Kafka 先提交，DB 后提交失败：消费者看到不存在的状态。

Spring 的事务同步能缩小窗口并提供良好工程体验，但不能把两个独立资源变成真正的分布式原子事务。支付核心事件更适合 Outbox。

## 13. 监控

- Outbox 未发布数量和最老事件年龄。
- 发布成功率、重试次数、Kafka ack 延迟。
- Consumer lag、消费失败率、幂等命中率。
- DLT 数量和最老未处理时间。
- 订单状态与下游状态不一致数量。
- 同聚合事件版本缺口。
- 从业务事务提交到下游可见的端到端延迟。

## 14. 面试追问

**Kafka 事务解决了什么？**  
解决 Kafka 生产批次原子性，以及 Kafka 消费后再生产场景的 EOS；不能自动把 MySQL 本地事务纳入同一原子提交。

**Outbox 会重复消息吗？**  
会。发布成功但标记失败时会重复，因此系统按至少一次设计，消费者必须幂等。

**为什么同一订单用同一个 key？**  
让同订单事件进入同一分区，获得分区内顺序，同时分散不同订单的负载。

**如何证明最终一致？**  
展示未发布事件补偿、消费者幂等、死信重放、状态核对任务和对账闭环，而不是只描述“用了 Kafka”。

