---
title: "支付订单状态机设计：如何避免非法状态流转"
date: 2025-07-06T16:14:00+08:00
description: "通过显式状态、事件和流转约束管理支付订单生命周期，并处理回调乱序与重复请求。"
categories:
  - 支付系统
tags:
  - 状态机
  - 订单系统
  - 幂等
  - Java
draft: false
---

支付订单会经历创建、受理、成功、失败、关闭和退款等状态。真正复杂的地方不在状态数量，而在并发、回调乱序和重复消息下，如何保证状态只能沿着合法路径变化。

## 状态与事件分离

状态描述订单当前事实，事件描述发生了什么。例如：

```text
CREATED --PAY_ACCEPTED--> PROCESSING
PROCESSING --PAY_SUCCEEDED--> SUCCESS
PROCESSING --PAY_FAILED--> FAILED
CREATED --CLOSE--> CLOSED
SUCCESS --REFUND_ACCEPTED--> REFUNDING
REFUNDING --REFUND_SUCCEEDED--> REFUNDED
```

不要提供一个可以任意修改 `status` 的通用接口。每个业务动作都应明确当前允许的源状态和目标状态。

## 数据库条件更新

仅在 Java 中先查询再判断存在竞态。更稳妥的做法是把源状态写入更新条件：

```sql
UPDATE payment_order
SET status = 'SUCCESS',
    paid_at = NOW(),
    version = version + 1
WHERE order_no = ?
  AND status = 'PROCESSING'
  AND version = ?;
```

受影响行数为零时，需要区分订单不存在、已经成功以及发生并发修改。对于重复成功回调，如果业务结果一致，可以按幂等成功处理。

## 终态保护

支付成功通常是强终态，不能被后到达的失败回调覆盖。关闭任务也不能关闭已经支付成功的订单。状态机必须明确终态优先级，而不是按照消息到达顺序直接写库。

## 状态流转记录

除了订单当前状态，还应保存状态变更流水，记录事件类型、原状态、目标状态、业务请求号、消息 ID 和发生时间。它既用于审计，也便于排查回调乱序和补偿任务。

## 状态机不等于复杂框架

状态较少时，一张清晰的流转表和集中式领域服务往往比引入重量级状态机框架更容易维护。关键是做到：

- 流转规则只有一个可信入口。
- 数据库更新具备并发条件。
- 重复事件可识别且可安全重放。
- 非法流转产生明确告警。

支付状态机的价值，是把隐藏在多个服务和定时任务中的规则变成可读、可测试、可审计的业务模型。
