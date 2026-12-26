---
title: "多支付通道架构：策略模式与工厂模式的工程实践"
date: 2025-06-20T20:38:00+08:00
description: "通过统一支付能力接口、策略实现和路由工厂隔离微信、支付宝及银行通道差异。"
categories:
  - 支付系统
tags:
  - 策略模式
  - 工厂模式
  - Spring Boot
  - 支付通道
draft: false
---

支付系统经常需要同时接入微信、支付宝、银行或第三方聚合通道。不同通道的签名方式、参数模型、状态码和回调协议都不相同。如果在订单服务中直接编写大量 `if-else`，核心交易流程会逐渐被通道细节占据。

## 先定义稳定的业务能力

核心层不应该感知某个通道的 SDK，而应依赖统一接口：

```java
public interface PaymentChannel {
    PayResult pay(PayCommand command);
    QueryResult query(QueryCommand command);
    RefundResult refund(RefundCommand command);
    CallbackResult verifyCallback(CallbackRequest request);
}
```

接口参数使用内部命令对象，返回值使用统一业务状态。通道实现负责完成参数转换、签名、远程调用和错误码映射。

## 工厂只负责路由

策略模式承载不同通道实现，工厂根据通道编码选择策略。工厂本身不应包含支付业务逻辑。

```java
@Component
public class PaymentChannelRegistry {
    private final Map<String, PaymentChannel> channels;

    public PaymentChannel getRequired(String channelCode) {
        PaymentChannel channel = channels.get(channelCode);
        if (channel == null) {
            throw new UnsupportedChannelException(channelCode);
        }
        return channel;
    }
}
```

在 Spring 中可以通过注解、显式注册或实现类声明通道编码构建注册表。启动时要检查编码重复，避免后注册的实现静默覆盖前者。

## 通道差异放在哪里

以下内容属于通道适配层：

- SDK 请求和响应对象。
- 签名、验签与证书管理。
- 通道错误码映射。
- 超时、限流和重试规则。
- 回调报文解析。

订单状态流转、幂等校验、金额校验和业务流水则属于核心交易层，不能下沉到某个通道实现中。

## 异常处理

支付调用超时不能简单判定失败，因为通道可能已经受理。统一结果至少要区分“明确成功”“明确失败”和“结果未知”。结果未知的订单应进入主动查询或补偿流程，而不是立即再次发起支付。

这套结构的目标不是为了套用设计模式，而是建立稳定边界。新增通道时，核心交易编排应尽量保持不变，只增加新的适配实现和配置。
