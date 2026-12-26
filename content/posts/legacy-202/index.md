---
title: "SNMP 协议详解"
date: 2025-04-01T11:44:48+08:00
lastmod: 2025-04-24T09:49:43+08:00
description: "SNMP 原理详解 1.1 SNMP 的背景 SNMP（Simple Network Management Protocol，简单网络管理协议）诞生于 20 世纪 80 年代后期，是一种基于 UDP 的网络管理协议，主要用于网络管理系统（NMS，Network Management System）与被管理设备（路由器、交换机、服务器、打印机等）之间的信..."
categories: ["网络工程"]
tags: []
draft: false
toc: true
legacyId: 202
legacyFeatured: false
legacyTop: false
---
# ``SNMP`` 原理详解
## 1.1 SNMP 的背景
SNMP（Simple Network Management Protocol，简单网络管理协议）诞生于 20 世纪 80 年代后期，是一种基于 UDP 的网络管理协议，主要用于网络管理系统（NMS，Network Management System）与被管理设备（路由器、交换机、服务器、打印机等）之间的信息交换与控制。
它的设计初衷是：

- 提供一个统一的接口来监控、收集各种网络设备的信息。
- 允许管理者对网络设备进行配置和控制。
- 能够在异常或故障时由设备主动向管理系统发送告警信息（Trap/Inform）。

## 1.2 SNMP 基本管理模型
SNMP 的基本框架是 “管理站/代理”（``Manager``/``Agent``）模式：

- SNMP 管理站（``Manager``）：
运行在**网络管理系统**上，负责向被管理设备发起请求（``Get`` / ``Set``），收集设备状态、性能统计等，或接收来自设备的 Trap 告警。

- SNMP 代理（``Agent``）：
运行在**被管理设备**上，负责维护本设备的管理信息库（``MIB``），并根据 ``Manager`` 的请求返回相应数据，或在触发特定事件时主动发送 ``Trap`` / ``Inform``。

{{< external-image src="https://pic.ashersu.cn/aurora/articles/27e2cf34408e3be77848978d97192812.png" alt="image.png" >}}

## 1.3 SNMP 通信过程与 PDU 类型
``SNMP`` 的通信在应用层进行，常用的传输层协议是 ``UDP``：

- ``UDP`` 端口：默认情况下，``SNMP`` 协议的请求与响应使用端口号 ``161``，``Trap`` 或 ``Inform`` 通知使用端口号 ``162``。

- 主要 ``PDU``（``Protocol Data Unit``）类型：
	1. ``GetRequest``：管理站请求读取某个（或多个）管理对象的值。
	2. ``GetNextRequest``：管理站请求读取下一个对象，用于遍历表格类的对象（如接口列表）。
	3. ``SetRequest``：管理站设置（修改）设备中某个对象的值。
	4. ``GetBulkRequest``（SNMPv2 及以上）：一次获取大量连贯信息，用于提升检索效率。
	5. ``Response``：代理对上述 Get 或 Set 请求的应答，其中包含所请求的数据信息或错误状态。
	6. ``Trap``：代理在发生特定事件或阈值告警时，主动向管理站发送的不可靠通知（不确认）。
	7. ``Inform``（SNMPv2 及以上）：与 Trap 类似，但需要管理站确认，从而保证信息可靠送达。

## 1.4 安全特性简述
SNMP 常见的版本有：``SNMPv1``、``SNMPv2c``、``SNMPv3``。
{{< external-image src="https://pic.ashersu.cn/aurora/articles/2c066b1bbd2abba80644f31a078fda79.png" alt="image.png" >}}

- ``SNMPv1`` & ``SNMPv2c`` 采用社区字符串（``Community String``）作为简单的“密码”，明文传输，安全性较低。
- ``SNMPv3`` 引入基于用户的安全模型（``USM``）与访问控制模型（``VACM``），提供消息加密、认证以及细粒度访问控制，极大地提升了安全性。

## 1.5、通信过程
{{< external-image src="https://pic.ashersu.cn/aurora/articles/4da889c43822489deeca54510682b15b.png" alt="image.png" >}}

{{< external-image src="https://pic.ashersu.cn/aurora/articles/eabbc4c0ce8045650c21d35f32331053.png" alt="image.png" >}}

{{< external-image src="https://pic.ashersu.cn/aurora/articles/3a09faff49e3902b9ce054ce814a564a.png" alt="image.png" >}}
具体MIB相关详见：MIB 详解
