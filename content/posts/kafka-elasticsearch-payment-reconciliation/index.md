---
title: "支付系统数据闭环：Kafka、Elasticsearch、对账与可观测性"
date: 2026-06-24T20:16:00+08:00
description: "用可靠事件构建 Elasticsearch 搜索读模型，并通过异常补偿、三账核对和链路指标形成资金闭环。"
categories:
  - 分布式系统
tags:
  - Kafka
  - Elasticsearch
  - 支付对账
  - 可观测性
  - 数据同步
draft: false
toc: true
---

## 1. 简历要点

> 使用 Kafka 解耦订单状态变更、交易流水等业务事件，并将订单检索数据同步至 Elasticsearch，支持多条件组合查询；完善异常订单补偿、支付对账和日志监控机制，提高线上问题定位与资金差错处理效率。

该能力可以概括为三个闭环：

1. 业务写模型通过可靠事件构建 Elasticsearch 搜索读模型。
2. 异常订单通过查单和补偿恢复。
3. 平台账务通过渠道账单对账发现并修正差错。

## 2. 参考

- Elasticsearch Java API Client：<https://www.elastic.co/docs/reference/elasticsearch/clients/java/>
- Bulk API：<https://www.elastic.co/docs/api/doc/elasticsearch/operation/operation-bulk>
- Kafka Consumer 设计：<https://kafka.apache.org/documentation/#consumerapi>
- Debezium Outbox Event Router：<https://debezium.io/documentation/reference/stable/transformations/outbox-event-router.html>

Elasticsearch 不是订单事实源。支付详情和资金处理必须以 MySQL/账务系统为准，ES 用于可接受秒级延迟的搜索、筛选和运营列表。

## 3. 事件模型

不要为每个下游发送一套私有消息。订单服务发布稳定的领域事件：

```text
OrderCreated
PaymentAccepted
PaymentSucceeded
PaymentFailed
PaymentClosed
RefundCreated
RefundSucceeded
TradeFlowCreated
```

通用事件信封：

```json
{
  "eventId": "uuid",
  "eventType": "PaymentSucceeded",
  "schemaVersion": 2,
  "aggregateType": "PayOrder",
  "aggregateId": "P20261123...",
  "aggregateVersion": 6,
  "occurredAt": "2026-11-23T10:20:30.123+08:00",
  "traceId": "trace-id",
  "tenantId": 10001,
  "data": {}
}
```

Topic 按领域和数据生命周期划分，不要为每个事件类型创建一个 Topic。分区 key 使用 `pay_order_no`，保证同订单事件通常按序消费。

## 4. Elasticsearch 文档

```json
{
  "payOrderNo": "P20261123...",
  "merchantOrderNo": "M20261123...",
  "tenantId": 10001,
  "tenantName": "某企业",
  "payeeName": "张某",
  "payeeAccountMasked": "6222****1234",
  "amountFen": 120000,
  "currency": "CNY",
  "status": "PAID",
  "channelCode": "BANK",
  "channelOrderNo": "B...",
  "createdAt": "2026-11-23T10:00:00.000+08:00",
  "paidAt": "2026-11-23T10:00:03.241+08:00",
  "orderVersion": 6,
  "updatedAt": "2026-11-23T10:00:03.250+08:00"
}
```

设计原则：

- `_id` 使用 `pay_order_no`，重复消费自然覆盖同文档。
- 保存 `orderVersion`，拒绝旧事件覆盖新状态。
- 金额使用整数 `long`。
- 精确筛选字段使用 `keyword`、数值或日期类型。
- 姓名等确需模糊搜索的字段按合规要求建立受控分词字段。
- 银行卡、身份证、手机号只保存脱敏值或不可逆检索摘要。
- 不把完整交易流水无限嵌套在订单文档中。

## 5. Mapping 示例

```json
{
  "mappings": {
    "dynamic": "strict",
    "properties": {
      "payOrderNo": { "type": "keyword" },
      "merchantOrderNo": { "type": "keyword" },
      "tenantId": { "type": "long" },
      "tenantName": {
        "type": "text",
        "fields": { "keyword": { "type": "keyword" } }
      },
      "payeeName": { "type": "keyword" },
      "amountFen": { "type": "long" },
      "status": { "type": "keyword" },
      "channelCode": { "type": "keyword" },
      "channelOrderNo": { "type": "keyword" },
      "createdAt": { "type": "date" },
      "paidAt": { "type": "date" },
      "orderVersion": { "type": "long" }
    }
  }
}
```

`dynamic: strict` 可以尽早暴露错误字段和消息版本不兼容，避免映射爆炸。

## 6. 消费与批量写入

高吞吐同步使用 Bulk API：

```java
public void indexBatch(List<PaymentOrderEvent> events) {
    BulkRequest.Builder bulk = new BulkRequest.Builder();
    for (PaymentOrderEvent event : events) {
        SearchOrderDocument document = projector.project(event);
        bulk.operations(operation -> operation
                .index(index -> index
                        .index("payment-order-v1")
                        .id(document.payOrderNo())
                        .document(document)));
    }

    BulkResponse response = elasticsearchClient.bulk(bulk.build());
    handleItemFailures(events, response);
}
```

不能因为 Bulk HTTP 请求成功就提交全部 Kafka offset。Bulk 响应中每个 item 都可能独立失败，需要：

1. 将响应与原事件逐项关联。
2. 成功项记录完成。
3. 可重试失败按退避重试。
4. 映射错误等不可重试失败进入 DLT。
5. 只有在消费语义允许时提交 offset。

简单批量监听器若一条失败导致整批重放也可以接受，因为 `_id` 固定且更新幂等，但应控制批次大小和重试成本。

## 7. 防止旧事件覆盖

使用 `aggregateVersion`。两种实现：

### 7.1 外部版本

以订单版本作为外部版本写入 Elasticsearch，只有更高版本可覆盖。具体 API 参数需按当前 Elasticsearch Java Client 版本配置并验证。

### 7.2 Update Script

```painless
if (ctx._source.orderVersion == null
    || params.orderVersion >= ctx._source.orderVersion) {
    ctx._source = params.document;
} else {
    ctx.op = 'none';
}
```

同时保留消费者事件幂等记录。ES 版本控制防旧覆盖，消费记录用于审计和减少重复计算，职责不同。

## 8. 索引生命周期与重建

可按业务量选择：

- 单索引 + ILM rollover。
- 按月索引 + 读别名。
- 热温冷分层。

不要直接在代码中写死具体物理索引名。使用：

```text
payment-order-read  -> payment-order-v2
payment-order-write -> payment-order-v2
```

重建流程：

1. 创建 `payment-order-v2` 和新 mapping。
2. 从 MySQL 按分片、主键游标导入存量。
3. 记录重建起始事件位点。
4. 回放增量事件。
5. 校验总数、状态聚合、金额聚合和抽样数据。
6. 原子切换读别名。
7. 观察后删除旧索引。

## 9. 查询设计

运营组合查询：

```json
{
  "bool": {
    "filter": [
      { "term": { "tenantId": 10001 } },
      { "terms": { "status": ["PAID", "REFUNDED"] } },
      { "range": { "createdAt": { "gte": "now-30d" } } }
    ],
    "must": [
      { "match": { "tenantName": "科技" } }
    ]
  }
}
```

分页：

- 浅分页使用 `from/size`。
- 深分页使用 `search_after`，排序字段包含唯一 tie-breaker，如 `createdAt DESC, payOrderNo DESC`。
- 大批量导出使用异步任务和 PIT/search_after。

查询结果展示：

- 列表可直接使用 ES。
- 点击详情时携带 `pay_order_no + route_key` 回源 MySQL。
- ES 命中但 MySQL 不存在时记录索引脏数据并进入清理。

## 10. 异常订单补偿

异常类型：

| 异常 | 识别条件 | 补偿 |
| --- | --- | --- |
| 长时间支付中 | `status=PAYING` 超过阈值 | 主动查渠道 |
| 渠道成功、本地处理中 | 对账或查单发现 | CAS 推进成功、补流水和事件 |
| 本地成功、下游缺单 | 事件核对发现 | 重发事件或重建下游数据 |
| 退款处理中超时 | 超过渠道 SLA | 查询退款结果 |
| ES 文档落后 | ES 版本小于 DB | 重发快照事件 |

补偿动作必须复用正常业务服务和状态规则，不能直接用脚本无条件改状态。人工修复同样需要审批、操作前后快照和审计流水。

## 11. 支付对账

日终对账流程：

```mermaid
flowchart LR
    A[下载渠道账单] --> B[验签/校验文件]
    B --> C[解析到临时表]
    C --> D[平台订单与渠道账单匹配]
    D --> E[平账]
    D --> F[渠道有平台无]
    D --> G[平台有渠道无]
    D --> H[金额或状态不一致]
    F --> I[自动查单/人工处理]
    G --> I
    H --> I
```

账单文件记录：

```sql
CREATE TABLE reconcile_bill (
    id             BIGINT       NOT NULL,
    channel_code   VARCHAR(32)  NOT NULL,
    bill_date      DATE         NOT NULL,
    file_hash      CHAR(64)     NOT NULL,
    status         TINYINT      NOT NULL,
    total_count    BIGINT       NULL,
    total_amount   BIGINT       NULL,
    created_at     DATETIME(3)  NOT NULL,
    PRIMARY KEY (id),
    UNIQUE KEY uk_channel_date (channel_code, bill_date)
);
```

差错分类：

- `CHANNEL_ONLY`：渠道有、本地无。
- `PLATFORM_ONLY`：本地有、渠道无。
- `AMOUNT_MISMATCH`：金额不一致。
- `STATUS_MISMATCH`：状态不一致。
- `DUPLICATE_CHANNEL_ORDER`：渠道记录重复。

匹配键优先使用双方明确的订单号组合，金额只能作为校验项，不能作为唯一匹配依据。

## 12. 三账一致

支付场景至少核对：

1. 渠道账：银行、微信或支付宝账单。
2. 交易账：支付订单和交易流水。
3. 账户账：企业账户扣款、自由职业者入账或待结算余额。

仅核对“渠道订单 = 支付订单”不能发现账户流水漏记。可按日汇总：

```text
期初余额 + 入账 - 出账 = 期末余额
支付成功金额 = 对应交易流水金额
结算出账金额 = 收款入账金额 + 手续费 + 调整项
```

所有金额使用最小货币单位整数，并明确退款、冲正、手续费和跨日交易的归属规则。

## 13. 日志与链路追踪

统一 MDC 字段：

```text
trace_id
tenant_id
pay_order_no
merchant_order_no
attempt_no
channel_code
channel_order_no
event_id
```

日志原则：

- 不打印私钥、签名密钥、完整身份证、银行卡、手机号和渠道原始敏感报文。
- 外部请求记录协议、耗时、状态码和脱敏摘要。
- 状态变更记录 `from_status -> to_status`、订单版本和触发来源。
- 重试记录原事件 ID，不生成无法关联的新业务身份。
- 结构化 JSON 日志便于按订单聚合。

## 14. 指标与告警

- 支付成功率、受理成功率、渠道错误码分布。
- 支付耗时 P50/P95/P99。
- Kafka producer error、consumer lag、DLT 数量。
- ES Bulk 单项失败率、索引延迟、查询耗时。
- 支付中订单积压及最老年龄。
- 对账差错数量、差错金额、未处理时长。
- 补偿成功率和重复补偿次数。
- 渠道与平台日汇总金额差异。

告警应附带可定位字段和 Runbook 链接，避免只报“任务失败”。

## 15. 面试追问

**为什么不直接查分库分表？**  
运营组合查询通常不带分片键，会广播到多个库表。ES 作为搜索读模型负责多条件检索，详情再回源事实库。

**Kafka 重复消息会不会产生重复文档？**  
使用订单号作为 `_id`，结合订单版本控制，重复和旧消息不会创建多个有效文档或覆盖新状态。

**对账发现渠道成功、本地失败怎么办？**  
先验签账单并主动查渠道确认，再通过正常状态服务 CAS 修复，补写流水和事件，全程保留审计。

**ES 数据丢了如何恢复？**  
从 MySQL 快照重建，再按事件位点回放增量；使用别名切换避免停机。

