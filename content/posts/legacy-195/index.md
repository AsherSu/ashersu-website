---
title: "RIP 协议详解"
date: 2025-03-31T15:05:06+08:00
lastmod: 2025-04-24T10:33:25+08:00
description: "RIP详细原理与配置命令 1. RIP协议详细原理 1.1 协议类型与基本原理 - 距离向量路由协议 ： RIP 基于 Bellman-Ford 算法计算最短路径，所有路由器只知道与邻居之间的距离（跳数），并利用邻居传递的信息不断更新自己的路由表。 - 度量标准：跳数 - RIP使用跳数（hop count）作为唯一的度量值。 - 最大允许跳数为15，..."
categories: ["网络工程"]
tags: []
draft: false
toc: true
legacyId: 195
legacyFeatured: false
legacyTop: false
---
# RIP详细原理与配置命令

## 1. RIP协议详细原理

### 1.1 协议类型与基本原理

- **距离向量路由协议**：  
  ``RIP``基于``Bellman-Ford``算法计算最短路径，所有路由器只知道与邻居之间的距离（跳数），并利用邻居传递的信息不断更新自己的路由表。

- **度量标准：跳数**  
  - RIP使用跳数（hop count）作为唯一的度量值。  
  - 最大允许跳数为15，跳数16被视为“无限远”（不可达）。

### 1.2 路由更新机制

- **定时更新**  
  - 每30秒，``RIP``会发送一次全量路由表更新，确保所有邻居获得最新路由信息。

- **触发更新**  
  - 当检测到拓扑变化（如链路故障或新链路加入）时，``RIP``会立即发送触发更新，以便快速通知邻居，缩短收敛时间。

### 1.3 ``RIP``消息传递

- **传输方式**  
  - ``RIP``通过``UDP``进行通信，使用``UDP``端口``520``。  
  - **``RIP v1``**：采用广播方式发送更新消息，支持类满路由（``classful``），不支持``VLSM``。  
  - **``RIP v2``**：采用多播地址（``224.0.0.9``）发送更新消息，支持``CIDR``、``VLSM``，并提供认证和路由标签功能。

### 1.4 防止路由环路的机制

- **分裂水平（``Split Horizon``）**  
  - 阻止路由器将通过某一接口学到的信息，再通过同一接口发送出去，减少环路可能。

- **毒性逆转（``Route Poisoning``）**  
  - 当检测到某路由不可达时，将该路由的跳数设置为16，立即通知邻居，标识其失效。

- **保持定时器（``Hold-down Timer``）**  
  - 在路由被标记为不可达后，暂时冻结该路由的状态，防止频繁波动，等待稳定后再更新。

- **刷新定时器（``Flush Timer``）**  
  - 如果在``240``秒内没有收到有效更新，路由会从路由表中被删除。

### 1.5 ``RIP``定时器

- **更新定时器**：``30``秒  
  定时发送全量更新。

- **失效定时器（``Invalid Timer``）**：``180``秒  
  若在``180``秒内未接收到某路由的更新，则将该路由标记为不可达。

- **保持定时器（``Hold-down Timer``）**：通常180秒  
  在路由被标记为不可达后，短时间内不接受其他更新以防止路由震荡。

- **刷新定时器（``Flush Timer``）**：240秒  
  如果超过240秒未更新，路由将被完全从路由表中清除。

### 1.6 RIP的工作过程
{{< external-image src="https://pic.ashersu.cn/aurora/articles/a445fd31bd975ba847f1795fc216341a.png" alt="image.png" >}}
{{< external-image src="https://pic.ashersu.cn/aurora/articles/cca5dce52c5f815c1f18dcc62ef8c339.png" alt="image.png" >}}
{{< external-image src="https://pic.ashersu.cn/aurora/articles/40e359579d271f3181d7abe57ed6acce.png" alt="image.png" >}}

- 路由器收敛完成的标志
	- 当**所有路由表**包含**相同网络可达性信息**
	- 网络(路由)进入一个**稳态**
- 路由器继续交换路由信息
	- 当有**新路由**信息被**更新**时
	- 网络在达到收敛前**无法完全正常**工作
### 1.7 ``RIP``的缺陷
{{< external-image src="https://pic.ashersu.cn/aurora/articles/6a02911425da9099ffffa1f6603cc74b.png" alt="image.png" >}}
{{< external-image src="https://pic.ashersu.cn/aurora/articles/7121ba47a15dea790e8b46017093641a.png" alt="image.png" >}}
{{< external-image src="https://pic.ashersu.cn/aurora/articles/11d36132a5c6d9e97883e57bc8080581.png" alt="image.png" >}}
{{< external-image src="https://pic.ashersu.cn/aurora/articles/e67a83324e44f76dee0a000bd76dfe1c.png" alt="image.png" >}}
## 2. RIP配置命令

下面分别给出Cisco和Huawei设备上配置RIP的示例命令。

### 2.1 Cisco设备上的RIP配置

```bash
# 进入全局配置模式
configure terminal

# 启动RIP路由协议
router rip

# 配置使用RIP版本2
version 2

# 指定参与RIP路由计算的网络（例如：192.168.1.0/24）
network 192.168.1.0

# （可选）通告默认路由
default-information originate

# （可选）设置某接口为被动接口，不发送RIP更新
passive-interface GigabitEthernet0/1

# 退出配置模式
end
```

### 2.2 Huawei设备上的RIP配置
```bash
-- 进入系统视图
system-view

-- 启动RIP进程（进程号可以根据实际情况指定，如1）
rip 1

-- 配置RIP使用版本2
version 2

-- 指定参与RIP的网络（例如：192.168.1.0/24）
network 192.168.1.0

-- 在接口上启用RIP（例如：GigabitEthernet0/0/0）
interface GigabitEthernet0/0/0
rip enable 1
```
### 2.3 常用调试与查看命令
```bash
-- 查看RIP路由表
Cisco：show ip route rip
Huawei：display rip routing-table

-- 查看RIP邻居信息
Cisco：show ip rip database
Huawei：display rip peer

```
