---
title: "BGP 协议详解"
date: 2025-03-31T20:51:54+08:00
lastmod: 2025-04-24T10:05:10+08:00
description: "BGP详细原理与配置命令 1. BGP协议概述 - 协议类型 ：路径向量协议（ Path Vector Protocol ） - 应用场景 ：用于自治系统（ AS ）之间的路由交换（ eBGP ）和 AS 内部路由分发（ iBGP ）。 - TCP 作为传输层协议 ： BGP 的对等体之间必须在 逻辑上连通 ，并进行 TCP 连接。目的端口号为 179..."
categories: ["网络工程"]
tags: []
draft: false
toc: true
legacyId: 197
legacyFeatured: false
legacyTop: false
---
# BGP详细原理与配置命令

## 1. BGP协议概述

- **协议类型**：路径向量协议（``Path Vector Protocol``）
- **应用场景**：用于自治系统（``AS``）之间的路由交换（``eBGP``）和``AS``内部路由分发（``iBGP``）。
- **``TCP`` 作为传输层协议**：``BGP`` 的对等体之间必须在**逻辑上连通**，并进行 ``TCP`` 连接。目的端口号为 ``179``，本地端口号任意。支持``CIDR``。
- **增量更新**：路由更新时，``BGP``只发送更新的路由，大大减少了``BGP``传播路由所占用的带宽，适用于在``Internet``上传播大量的路由信息。
- **无环路**：
	- **``AS``之间**：``BGP``通过携带``AS``路径信息来标记途经的``AS``，带有本地``AS``号的路由将被丢弃，从而避免了域间产生环路。
	- **``AS``内部**：``BGP``在``AS``内学到的路由**不再通告**给``AS``内的``BGP``邻居，避免了``AS``内产生环路
- **路由策略丰富**：``BGP``提供了丰富的路由策略，能够对路由实现灵活的过滤和选择
- **可防止路由振荡**：``BGP``提供了防止路由振荡的机制(路由衰减)，有效提高了``Internet``网络的稳定性。
-  **易于扩展**：``BGP``易于扩展，能够适应网络新的发展。主要是通过``TLV``进行扩展，

## 2. `BGP`` 相关概念
### 2.1、自治系统 ``AS`` (``AutonomousSystem``)
- 由同一个技术管理机构管理、使用统一选路策略的一些路由器的集合
{{< external-image src="https://pic.ashersu.cn/aurora/articles/f183a5c29989b438dd5dd052f7221c0c.png" alt="image.png" >}}
- 每个自治系统都有唯一的自治系统编号，这个编号是由``IANA``分配的。
- 自治系统的编号范围是从``1``到``65535``，其中``1``到``64511``是注册的因特网编号，``64512``到``65535``号私有网络编号(``BGP``网络中``AS``号码标识)
### 2.2、``BGP`` 对等体(``BGP Peer``)
#### 2.2.1、定义
- ``BGP``对等体关系也被称为``BGP``邻居关系。两台BGP路由器需建立``BGP``对等体关系才能够交换``BGP``路由。
- ``BGP``会话基于``TCP``建立。建立对等体关系的``BGP``路由器无需直连。
{{< external-image src="https://pic.ashersu.cn/aurora/articles/3b57f64bdbf7247950432c7e1506a6e6.png" alt="image.png" >}}
#### 2.2.2、分类
- ``EBGP Peer``(``External BGP Peer``)
  	- 位于不同``AS``的``BGP``路由器之间的对等体关系。
- ``IBGP Peer``(``Internal BGP Peer``)
	- 位于相同``AS``的``BGP``路由器之间的对等体关系。
### 3. ``EBGP``多跳和指定更新源
**使用场景**：使用**环回口**传输``BGP``协议
#### 1、EBGP 多跳（``Multi-hop``）：
{{< external-image src="https://pic.ashersu.cn/aurora/articles/8025fff356e3cf2ba445986f25dc31b2.png" alt="77233ed7466a8e8f7d3d0fcdeadb5ef4.png" >}}

#### 2、指定更新源（``Update Source``）：
{{< external-image src="https://pic.ashersu.cn/aurora/articles/d260be4a57bb329ccb0471ef88fbb638.png" alt="9dc2dbb4088dd40215654b4a96dfa161.png" >}}

## 3. BGP详细原理

### 3.1 BGP消息类型

BGP使用四种主要的消息类型进行邻居会话的建立和维护：
- **OPEN消息**  
  - **协商BGP参数**：主要包括``BGP版本``，``AS号``等信息。试图建立``BGP``邻居关系的两个路由器在建立了``TCP``会话之后开始交换 ``OPEN信息`` 以确认能否形成邻居关系，是 ``TCP`` 建立后发送的第一个消息。
  
- **UPDATE消息**  
  - **交换路由信息**：该报文则是邻居之间用于交换路由信息的报文，其中包括*撤销路由信息*和*可达路由信息*及其各种路由属性。

- **KEEPALIVE消息**  
  - **保持邻居关系**：该报文用于``BGP``邻居关系的维护，为周期性交换的报文用于判断对等体之间的可达性。

- **NOTIFICATION消息**  
  - **差错通知**：BGP的差错检测机制，一旦检测到任何形式的差错，``BGP Speaker``会发送一个``NOTIFICATION报文``，随后与之相关的邻居关系将被关闭

- **Route-refresh消息**  
  - 用于在*改变路由策略*后请求对等体*重新发送*路由信息;

### 3.2 BGP的邻居状态机

#### 1. 主要状态

BGP邻居状态机主要包括以下状态：

1. **Idle**  
   - **说明**：  
     - 初始状态。BGP进程在此状态下等待配置有效的对等体信息，并准备启动对等连接。  
     - 如果配置不正确或没有收到开始建立连接的触发，BGP保持在Idle状态。

2. **Connect**  
   - **说明**：  
     - 在该状态下，BGP尝试通过TCP建立与邻居的连接。  
     - 如果TCP连接成功，则继续发送OPEN消息；若失败，则转入Active状态重新尝试连接。

3. **Active**  
   - **说明**：  
     - 在Active状态下，BGP路由器不断尝试建立TCP连接。  
     - 当成功建立TCP连接后，状态转为OpenSent；如果多次尝试失败，则可能回到Idle状态或保持Active状态直到下一次重试。

4. **OpenSent**  
   - **说明**：  
     - 一旦TCP连接建立，BGP发送OPEN消息给对端，并等待对端的OPEN消息。  
     - 这一阶段双方交换基本参数，如BGP版本、AS号和能力等信息。

5. **OpenConfirm**  
   - **说明**：  
     - 当接收到邻居的OPEN消息后，路由器发送KEEPALIVE消息，并等待邻居的KEEPALIVE确认。  
     - 此状态下双方确认参数匹配，确保会话能够顺利建立。

6. **Established**  
   - **说明**：  
     - 收到相应的KEEPALIVE后，BGP会话正式建立。  
     - 在此状态下，双方开始交换UPDATE消息、路由撤销以及其他维护会话所需的信息。

#### 2. 状态转换流程

下面是BGP邻居状态机的转换示意图：

```mermaid
flowchart TD
    Idle --> |配置对等体信息| Connect
    Connect --> |TCP连接成功| OpenSent
    Connect --> |TCP连接失败| Active
    Active --> |重试成功| OpenSent
    OpenSent --> |收到对端OPEN消息| OpenConfirm
    OpenSent --> |错误或超时| Idle
    OpenConfirm --> |收到KEEPALIVE确认| Established
    OpenConfirm --> |错误或超时| Idle
```

### 2.4 ``BGP`` 对等体交互路由原则
- ``IBGP`` 路由，只发布给 ``EBGP``对等体
	- ``BGP Speaker``从``IBGP``获得的路由不会通告给它的``IBGP``邻居，防止产生回路
		- 需要**IBGP全互联**，但是会导致``AS``内部路由器需要维护更多的``IBGP``会话，通过*路由反射器*、*联盟*等解决
- ``EBGP`` 路由，发布给所有 ``EBGP`` 和 ``IBGP`` 对等体
	- ``BGP Speaker``从``EBGP``获得的路由会向它所有``BGP``对等体通告(包括``EBGP``和``IBGP``)
{{< external-image src="https://pic.ashersu.cn/aurora/articles/a92301eb823962695cf5a123a7ac5268.png" alt="image.png" >}}

- 只将**最优路由**发布给对等体
	- 连接一建立，``BGP Speaker`` 将把**自己产生**的**所有 ``BGP`` 路由**通告给新对等体。
	- 多条路径时，``BGP Speaker`` 只选**最优**的给自己使用。
	- ``BGP Speaker``只把自己使用的**最优**路由通告给对等体 
 {{< external-image src="https://pic.ashersu.cn/aurora/articles/5388b90bd6ae79764c4f8940e87e9ca9.png" alt="image.png" >}}
- 只发送**更新**的 ``BGP`` 路由
	- 


### 2.4 ``BGP``路由选择过程与属性

BGP通过比较路由属性来决定最佳路径，其选择过程主要依赖以下属性（通常按优先级依次比较）：

1. **``Weight``（权重）**  
   - Cisco专有属性，数值越高优先级越高。

2. **``Local Preference``（本地优先级）**  
   - 在同一AS内决定出口路径，数值越高优先级越高。

3. **``AS Path``（自治系统路径）**  
   - 路由经过的AS序列，路径越短优先级越高，同时防止路由环路。

4. **``Origin``（起源）**  
   - 指示路由的来源类型，IGP < EGP < INCOMPLETE（通常IGP起源最优）。

5. **``MED``（多出口鉴别器）**  
   - 用于在两个AS间对等关系中对比多个出口，数值越低优先级越高。

6. **``eBGP vs. iBGP``**  
   - 外部BGP路径通常优先于内部BGP路径。

7. **``IGP``成本**  
   - 到达下一跳的内部IGP路径成本较低时，优先选择此路径。

### 2.3 邻居关系建立

- **会话建立**：  
  - 双方通过交换OPEN消息启动BGP会话，并根据配置的Hold Time进行KEEPALIVE交换，以保持会话活跃。

- **eBGP与iBGP**：  
  - **eBGP**：用于不同AS之间，通常要求直接相连，TTL值默认为1。  
  - **iBGP**：用于同一AS内部，要求全网全互联（或通过Route Reflector、Confederation机制优化对等关系）。

### 2.4 路由传播与AS路径机制

- **路由传播**：  
  - BGP使用UPDATE消息传递路由信息，并附带AS路径、Next Hop、Local Preference、MED等属性。
  
- **AS路径机制**：  
  - 每经过一个AS，其AS号会被追加到AS Path中，既用于路由选择也用于**防止环路**。

- **策略路由**：  
  - 运营商可以利用BGP的灵活属性（如Community、Local Preference等）设置路由策略，实现对外部和内部流量的精细控制。

### 2.5 BGP定时器

- **Hold Timer（保持定时器）**：  
  - 指定在未收到KEEPALIVE或UPDATE消息时，BGP会话多久超时，常见值为90秒或更长。

- **Keepalive Timer（保活定时器）**：  
  - 通常为Hold Timer的1/3，用于定期发送KEEPALIVE消息保持会话。

### 2.6 环路防止与高级特性

- **AS Path机制**：  
  - 通过记录经过的AS序列，防止路由环路发生。

- **路由反射（Route Reflection）**：  
  - 用于iBGP中减少全网全互联的需求，由Route Reflector集中分发路由信息。

- **联邦（Confederation）**：  
  - 将一个大的AS划分为多个子AS，通过内部和外部AS_PATH处理，实现灵活的路由管理。

## 3. BGP配置命令

以下分别给出Cisco和Huawei设备上的BGP配置示例。

### 3.1 Cisco设备上的BGP配置

```bash
# 进入全局配置模式
configure terminal

# 启动BGP进程，并配置本地自治系统号（例如65001）
router bgp 65001

# 配置与邻居建立BGP会话（eBGP示例），邻居IP为192.168.2.2，对方AS号为65002
neighbor 192.168.2.2 remote-as 65002

# 宣告本地网络（例如172.16.0.0/16），以供BGP通告
network 172.16.0.0 mask 255.255.0.0

# （可选）配置路由策略，比如设置本地优先级
route-map SET_LOCALP permit 10
 set local-preference 200
neighbor 192.168.2.2 route-map SET_LOCALP in

# 退出配置模式
end
```
### 3.2 Huawei设备上的BGP配置
```bash
# 进入系统视图
system-view

# 启动BGP进程，并配置本地自治系统号（例如65001）
bgp 65001

# 配置邻居，邻居IP为192.168.2.2，对方AS号为65002
peer 192.168.2.2 as-number 65002

# 宣告本地网络（例如172.16.0.0/16），参与BGP路由通告
network 172.16.0.0 255.255.0.0

# （可选）配置邻居的路由策略，如设置Local Preference
peer 192.168.2.2 route-policy SET_LOCALP in
```

### 3.3 常用调试与查看命令
查看BGP邻居状态：

Cisco：

```bash
show ip bgp summary
```

Huawei：

```bash
display bgp peer
```

查看BGP路由表：

Cisco：

```bash
show ip bgp
```

Huawei：

```bash
display bgp routing-table
```

查看特定前缀的BGP信息：
Cisco：
```bash
show ip bgp [network]
```

Huawei：
```bash
display bgp [network]
```

## 4. 高级BGP配置示例
### 4.1 配置BGP路由反射器（Cisco示例）
```bash
router bgp 65001
neighbor 192.168.3.3 remote-as 65001
neighbor 192.168.3.3 route-reflector-client
```

### 4.2 配置BGP路由策略（Local Preference修改示例）
```bash
# 定义route-map SET_LOCALP（Cisco示例）
route-map SET_LOCALP permit 10
set local-preference 200
```
