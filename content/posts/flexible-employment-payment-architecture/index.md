---
title: "灵活就业支付系统架构：从订单、交易到结算与对账"
date: 2025-02-13T21:17:00+08:00
description: "从业务边界、服务拆分、核心数据对象和一致性方案出发，梳理灵活就业平台支付系统的完整架构。"
categories:
  - 支付系统
tags:
  - 灵活就业平台
  - 支付架构
  - 微服务
  - 最终一致性
  - 对账
draft: false
toc: true
---

## 1. 项目定位

该系统面向企业灵活用工和自由职业者薪资结算场景，核心链路不是简单的“调用微信支付”，而是围绕资金业务构建统一交易域：

- 企业侧：充值、付款申请、批量发薪、订单查询、退款、对账。
- 平台侧：订单受理、支付路由、通道调用、状态推进、手续费计算、资金流水、结算。
- 自由职业者侧：收款账户管理、到账查询、失败重试、实名及风控结果展示。
- 外部系统：银行核心或银企直连、微信支付、支付宝、短信、实名、风控和税务系统。

典型服务拆分如下：

```mermaid
flowchart LR
    CLIENT[企业/运营端] --> GW[API Gateway]
    GW --> ORDER[订单服务]
    GW --> ACCOUNT[账户服务]
    ORDER --> TRADE[交易服务]
    TRADE --> CHANNEL[支付通道服务]
    CHANNEL --> WX[微信支付]
    CHANNEL --> ALI[支付宝]
    CHANNEL --> BANK[银行核心/银企直连]
    TRADE --> KAFKA[(Kafka)]
    KAFKA --> SETTLE[结算服务]
    KAFKA --> SEARCH[检索同步服务]
    SEARCH --> ES[(Elasticsearch)]
    ORDER --> MYSQL[(MySQL/ShardingSphere)]
    ORDER --> REDIS[(Redis)]
    JOB[XXL-JOB] --> ORDER
    JOB --> TRADE
    JOB --> SETTLE
```

## 2. 核心数据对象

建议至少区分以下对象，避免把业务订单、支付订单和资金流水混在一张表：

| 对象 | 作用 | 典型唯一键 |
| --- | --- | --- |
| 业务订单 `biz_order` | 企业发薪或付款业务意图 | `tenant_id + merchant_order_no` |
| 支付订单 `pay_order` | 一次支付受理及渠道交互 | `pay_order_no` |
| 支付尝试 `pay_attempt` | 一次具体通道调用，可支持换通道重试 | `attempt_no` |
| 退款单 `refund_order` | 退款业务与渠道退款交互 | `refund_order_no` |
| 交易流水 `trade_flow` | 资金动作审计记录 | `flow_no` |
| 账户流水 `account_flow` | 账户余额增减明细 | `account_id + request_no` |
| 事件表 `outbox_event` | 数据库事务内持久化待投递事件 | `event_id` |
| 消费记录 `consumed_event` | 消费幂等 | `consumer_group + event_id` |
| 对账差错 `reconcile_diff` | 渠道账单与平台账务差异 | `channel + bill_date + channel_order_no` |

## 3. 关键链路

### 3.1 创建并支付

1. 网关完成认证、限流、请求签名和租户上下文注入。
2. 订单服务通过业务幂等号判断是否重复提交。
3. 本地事务内写入业务订单、支付订单和 `outbox_event`。
4. 事件发布器将待发送事件投递 Kafka。
5. 交易服务选择支付通道，创建支付尝试并调用渠道。
6. 同步结果只作为受理结果；最终状态以可信异步通知和主动查单结果为准。
7. 状态变更使用“当前状态条件 + 版本号”更新，防止回调、查单和补偿并发覆盖。

### 3.2 支付结果处理

```text
验签/解密
  -> 根据渠道通知号做通知幂等
  -> 查询支付订单
  -> 校验商户、金额、币种和渠道订单号
  -> 状态迁移校验
  -> 条件更新订单
  -> 同事务写交易流水和 outbox_event
  -> 返回渠道成功应答
```

### 3.3 最终一致性

系统应以“至少一次投递 + 幂等消费 + 可重放事件 + 定时补偿 + 对账兜底”描述业务一致性，不宜笼统承诺端到端 exactly-once。Kafka 的事务能力主要解决 Kafka 内部的读、处理、写原子性；MySQL 与 Kafka 的跨系统原子性仍需 Outbox、CDC 或可恢复的事务同步方案。

## 4. 非功能性设计

- **安全**：请求签名、回调验签、证书轮换、敏感字段加密、密钥托管、最小权限。
- **可用性**：超时控制、隔离线程池、重试退避、熔断、降级、通道健康度和人工切换。
- **一致性**：唯一约束、状态 CAS、幂等表、事件表、查单补偿、日终对账。
- **性能**：分库分表、冷热分离、分页游标、批处理、多级缓存、异步事件。
- **可观测性**：全链路 `trace_id`、订单号、通道订单号、事件 ID；指标、日志和告警关联。

## 5. 九篇实现文章

1. `jianli-01-payment-channel-strategy-factory.md`
2. `jianli-02-timeout-order-close-xxl-job.md`
3. `jianli-03-shardingsphere-order-sharding.md`
4. `jianli-04-global-order-id-snowflake-redis.md`
5. `jianli-05-kafka-payment-state-consistency.md`
6. `jianli-06-redis-idempotency-and-cache-consistency.md`
7. `jianli-07-kafka-elasticsearch-reconciliation-observability.md`
8. `jianli-08-payment-order-state-machine.md`
9. `jianli-09-caffeine-redis-multilevel-cache.md`

## 6. 简历数据的可信表述

- “千万级订单”需要能解释数据量、日增量、分片数量、单表规模和扩容方案。
- “性能提升”应说明压测口径，例如 P95/P99、并发数、缓存命中率、样本周期和数据量。
- 第 9 点中的“15m”按上下文应为“15ms”。正式简历建议改成“P95 从约 220ms 降至 15ms”，并保留压测报告或监控截图依据。
- 开源项目用于说明设计参考，不应表述为直接复制，也不能用开源仓库的指标证明自己的生产效果。

## 7. 主要参考

- Jeepay：https://github.com/jeequan/jeepay
- 微信支付 APIv3 Java SDK：https://github.com/wechatpay-apiv3/wechatpay-java
- 支付宝 Java SDK：https://github.com/alipay/alipay-sdk-java-all
- XXL-JOB：https://github.com/xuxueli/xxl-job
- Apache ShardingSphere：https://shardingsphere.apache.org/document/current/
- Apache Kafka：https://kafka.apache.org/design/
- Spring for Apache Kafka：https://docs.spring.io/spring-kafka/reference/
- Redis：https://redis.io/docs/latest/
- Elasticsearch Java Client：https://www.elastic.co/docs/reference/elasticsearch/clients/java/
- Caffeine：https://github.com/ben-manes/caffeine
- JetCache：https://github.com/alibaba/jetcache
- Meituan Leaf：https://github.com/Meituan-Dianping/Leaf
- Debezium Outbox Event Router：https://debezium.io/documentation/reference/stable/transformations/outbox-event-router.html

