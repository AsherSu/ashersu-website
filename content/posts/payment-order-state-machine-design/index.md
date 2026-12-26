---
title: "支付订单状态机：合法迁移、并发 CAS 与审计"
date: 2026-08-30T11:39:00+08:00
description: "通过显式迁移规则、业务 Guard、数据库 CAS 和迁移日志约束支付订单的非法状态变更。"
categories:
  - 支付系统
tags:
  - 状态机
  - 乐观锁
  - CAS
  - 领域建模
  - 订单系统
draft: false
toc: true
---

## 1. 简历要点

> 参与订单、交易及支付通道等核心服务建设，梳理订单创建、支付受理、支付成功、支付失败、退款及关闭等状态流转，采用状态机思想约束非法状态变更。

状态机的价值不在引入框架，而在于：

- 明确状态含义。
- 集中维护合法迁移。
- 所有迁移具有前置条件。
- 并发更新使用数据库 CAS。
- 迁移副作用可审计、可重试。

Spring Statemachine 可用于复杂工作流，但支付订单状态较稳定时，显式迁移表和领域服务往往更容易理解与测试：

- Spring Statemachine：<https://docs.spring.io/spring-statemachine/docs/current/reference/>
- Jeepay 订单状态条件更新参考：<https://github.com/jeequan/jeepay/blob/master/jeepay-service/src/main/java/com/jeequan/jeepay/service/impl/PayOrderService.java>

## 2. 不要把所有状态塞进一个字段

建议区分：

### 2.1 支付状态

```text
CREATED
ACCEPTED
PAYING
PAID
FAILED
CLOSED
```

### 2.2 退款状态

```text
NONE
PARTIAL_REFUNDING
PARTIAL_REFUNDED
FULL_REFUNDING
FULL_REFUNDED
REFUND_FAILED
```

### 2.3 结算状态

```text
UNSETTLED
SETTLING
SETTLED
SETTLE_FAILED
```

如果把 `PAID_AND_PARTIAL_REFUNDED_AND_SETTLED` 组合成单个枚举，状态数量会爆炸。多个相关状态维度分别管理，并在领域规则中校验组合合法性。

## 3. 支付状态图

```mermaid
stateDiagram-v2
    [*] --> CREATED
    CREATED --> ACCEPTED: ACCEPT
    CREATED --> CLOSED: CLOSE
    ACCEPTED --> PAYING: CHANNEL_REQUESTED
    ACCEPTED --> FAILED: REJECT
    ACCEPTED --> CLOSED: CLOSE
    PAYING --> PAID: CONFIRM_SUCCESS
    PAYING --> FAILED: CONFIRM_FAILURE
    PAYING --> CLOSED: CHANNEL_CLOSED
    FAILED --> [*]
    CLOSED --> [*]
    PAID --> [*]
```

注意：`PAYING -> CLOSED` 必须以渠道确认未支付或关闭成功为前提。仅因本地超时不能在渠道结果未知时直接关闭。

## 4. 事件定义

```java
public enum PayOrderEvent {
    ACCEPT,
    CHANNEL_REQUESTED,
    CONFIRM_SUCCESS,
    CONFIRM_FAILURE,
    CLOSE
}

public enum PayOrderStatus {
    CREATED,
    ACCEPTED,
    PAYING,
    PAID,
    FAILED,
    CLOSED
}
```

状态表示事实，事件表示导致事实变化的业务动作。不要提供通用 `updateStatus(newStatus)` 让调用方绕过规则。

## 5. 显式迁移规则

```java
public final class PayOrderTransitionPolicy {

    private static final Map<TransitionKey, PayOrderStatus> TRANSITIONS =
            Map.ofEntries(
                    entry(CREATED, ACCEPT, ACCEPTED),
                    entry(CREATED, CLOSE, CLOSED),
                    entry(ACCEPTED, CHANNEL_REQUESTED, PAYING),
                    entry(ACCEPTED, CONFIRM_FAILURE, FAILED),
                    entry(ACCEPTED, CLOSE, CLOSED),
                    entry(PAYING, CONFIRM_SUCCESS, PAID),
                    entry(PAYING, CONFIRM_FAILURE, FAILED),
                    entry(PAYING, CLOSE, CLOSED));

    public PayOrderStatus next(
            PayOrderStatus current,
            PayOrderEvent event) {
        PayOrderStatus next =
                TRANSITIONS.get(new TransitionKey(current, event));
        if (next == null) {
            throw new IllegalOrderTransitionException(current, event);
        }
        return next;
    }

    private static Map.Entry<TransitionKey, PayOrderStatus> entry(
            PayOrderStatus from,
            PayOrderEvent event,
            PayOrderStatus to) {
        return Map.entry(new TransitionKey(from, event), to);
    }
}
```

规则集中后可以表格化测试，避免 Controller、回调、定时任务各写一套 `if`。

## 6. Guard 条件

仅检查状态还不够：

```java
public void validateSuccess(
        PayOrder order,
        PaymentSuccessEvidence evidence) {
    requireEqual(order.getMerchantNo(), evidence.merchantNo(), "merchant");
    requireEqual(order.getAmountFen(), evidence.amountFen(), "amount");
    requireEqual(order.getCurrency(), evidence.currency(), "currency");

    if (evidence.channelOrderNo() == null) {
        throw new InvalidPaymentEvidenceException("missing channel order no");
    }
}
```

关闭 Guard：

```java
public void validateClose(PayOrder order, CloseEvidence evidence) {
    if (!order.isExpired(evidence.now())) {
        throw new OrderNotExpiredException(order.getPayOrderNo());
    }
    if (order.getStatus() == PAYING
            && !evidence.channelConfirmedClosable()) {
        throw new ChannelStateUnknownException(order.getPayOrderNo());
    }
}
```

## 7. 数据库 CAS

领域对象校验通过后，更新仍必须带旧状态和版本：

```sql
UPDATE pay_order
SET status = :nextStatus,
    version = version + 1,
    updated_at = NOW(3)
WHERE pay_order_no = :orderNo
  AND status = :currentStatus
  AND version = :currentVersion;
```

影响行数为 0 表示发生并发：

1. 重新读取订单。
2. 如果已是相同终态，校验关键业务数据一致后按幂等成功返回。
3. 如果是不同终态，按冲突规则处理，不能无条件覆盖。

## 8. 状态迁移服务

```java
@Transactional
public TransitionResult confirmPaid(PaymentSuccessEvidence evidence) {
    PayOrder order = payOrderRepository.require(evidence.payOrderNo());

    if (order.getStatus() == PAID) {
        paymentEvidenceValidator.verifySamePayment(order, evidence);
        return TransitionResult.idempotent(order.getVersion());
    }

    paymentEvidenceValidator.validateSuccess(order, evidence);
    PayOrderStatus next = transitionPolicy.next(
            order.getStatus(), CONFIRM_SUCCESS);

    int updated = payOrderRepository.transition(
            order.getPayOrderNo(),
            order.getStatus(),
            next,
            order.getVersion(),
            evidence.channelOrderNo());
    if (updated == 0) {
        throw new ConcurrentOrderUpdateException(order.getPayOrderNo());
    }

    tradeFlowRepository.insert(TradeFlow.paymentSuccess(order, evidence));
    transitionLogRepository.insert(
            TransitionLog.success(order, next, evidence));
    outboxRepository.insert(PaymentEvent.paid(order, evidence));
    return TransitionResult.changed(order.getVersion() + 1);
}
```

状态、交易流水、迁移日志和 Outbox 事件在同一本地事务提交。

## 9. 状态迁移日志

```sql
CREATE TABLE order_transition_log (
    id               BIGINT       NOT NULL,
    pay_order_no     VARCHAR(32)  NOT NULL,
    event_type       VARCHAR(32)  NOT NULL,
    from_status      VARCHAR(32)  NOT NULL,
    to_status        VARCHAR(32)  NOT NULL,
    order_version    INT          NOT NULL,
    trigger_source   VARCHAR(32)  NOT NULL,
    request_id       VARCHAR(64)  NOT NULL,
    operator_id      VARCHAR(64)  NULL,
    evidence_summary JSON         NULL,
    trace_id         VARCHAR(64)  NULL,
    created_at       DATETIME(3)  NOT NULL,
    PRIMARY KEY (id),
    UNIQUE KEY uk_order_version (pay_order_no, order_version),
    KEY idx_request (request_id)
);
```

`trigger_source`：

```text
API
CHANNEL_CALLBACK
ACTIVE_QUERY
TIMEOUT_JOB
RECONCILIATION
MANUAL_REPAIR
```

人工修复不能直接执行 SQL，应通过受控接口产生完整迁移日志。

## 10. 回调与查单并发

例：

1. 回调线程读取 `PAYING, version=3`。
2. 查单线程也读取相同版本。
3. 回调线程更新为 `PAID, version=4` 成功。
4. 查单线程更新影响 0 行。
5. 查单线程重读发现已 `PAID`，且渠道订单号、金额一致，按幂等成功结束。

若一个结果为成功、另一个为失败，成功通常优先，但不能只凭到达顺序决定。必须检查渠道证据、通知验签和主动查单结果，冲突进入异常订单流程。

## 11. 失败是否终态

区分：

- 明确业务失败：余额不足、账户无效、渠道明确拒绝，可进入 `FAILED`。
- 技术失败：超时、连接断开、响应解析失败，状态应保持 `PAYING` 或 `UNKNOWN`，通过查单确认。

如果把网络超时直接标记 `FAILED` 并允许重新支付，原请求可能实际成功，造成重复扣款。

可在支付尝试层维护更细状态：

```text
INIT -> REQUESTING -> ACCEPTED
                  -> REJECTED
                  -> UNKNOWN
```

订单层只记录稳定业务事实，尝试层记录渠道交互细节。

## 12. 退款规则

- 只有 `PAID` 订单可创建退款。
- 累计成功退款金额 + 退款中金额不得超过支付金额。
- 每个退款请求号唯一。
- 退款成功后更新累计退款金额和退款状态。
- 全额退款不应把支付状态改成“未支付”，支付成功事实仍然存在。

```sql
UPDATE pay_order
SET refunded_amount_fen = refunded_amount_fen + :amount,
    refund_status = :newRefundStatus,
    version = version + 1
WHERE pay_order_no = :orderNo
  AND refunded_amount_fen + refunding_amount_fen + :amount
      <= paid_amount_fen
  AND version = :version;
```

实际实现通常在创建退款时先增加 `refunding_amount_fen`，成功后转入 `refunded_amount_fen`，失败后释放占用。

## 13. 测试

表格驱动测试所有状态和事件组合：

```java
@ParameterizedTest
@MethodSource("allStateAndEventPairs")
void transitionMatrix(
        PayOrderStatus state,
        PayOrderEvent event,
        PayOrderStatus expected,
        boolean allowed) {
    if (allowed) {
        assertThat(policy.next(state, event)).isEqualTo(expected);
    } else {
        assertThatThrownBy(() -> policy.next(state, event))
                .isInstanceOf(IllegalOrderTransitionException.class);
    }
}
```

集成测试：

- 重复成功回调。
- 成功和关闭并发。
- 查单成功与回调成功并发。
- 网络超时不得标记明确失败。
- 退款金额并发超额。
- 旧版本事件不得覆盖新状态。

## 14. 面试追问

**为什么不用一个通用 updateStatus？**  
它无法表达事件、前置条件和副作用，任何调用方都可能制造非法跳转。

**用了状态机还需要乐观锁吗？**  
需要。状态机保证单线程规则正确，CAS 解决多个线程基于同一旧状态并发更新的问题。

**支付失败后能否重新支付？**  
明确失败可创建新的支付尝试；技术超时必须先查单。订单与支付尝试分层后才能安全表达。

**全额退款后支付状态是什么？**  
支付状态仍是 `PAID`，退款维度是 `FULL_REFUNDED`，保留真实资金历史。

