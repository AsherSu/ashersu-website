---
title: "OSPF 协议详解"
date: 2025-03-31T15:31:14+08:00
lastmod: 2025-04-24T10:14:50+08:00
description: "OSPF详细原理与配置命令 1. OSPF 协议概述 OSPF 是一种基于链路状态的动态路由协议，主要用于企业及中大型网络。其核心特点包括： - 链路状态协议 ：每个路由器维护整个网络的拓扑信息，并生成链路状态广告（ LSA ）。 - 快速收敛 ：网络拓扑发生变化时，通过重新计算最短路径树，迅速更新路由表。 - 区域划分 ：通过将网络划分为多个区域，减..."
categories: ["网络工程"]
tags: []
draft: false
toc: true
legacyId: 196
legacyFeatured: false
legacyTop: false
---
# OSPF详细原理与配置命令

## 1. ``OSPF``协议概述

``OSPF``是一种基于链路状态的动态路由协议，主要用于企业及中大型网络。其核心特点包括：  
- **链路状态协议**：每个路由器维护整个网络的拓扑信息，并生成链路状态广告（``LSA``）。  
- **快速收敛**：网络拓扑发生变化时，通过重新计算最短路径树，迅速更新路由表。  
- **区域划分**：通过将网络划分为多个区域，减少``LSA``泛洪量和计算负载。  
- **``Dijkstra``算法**：利用该算法计算从本路由器到其他路由器的最短路径。


**协议概述**：

- 工作于``IP``层，``IP``协议号为``89``
- ``IGP``，链路状态协议
- 以**组播**地址``224.0.0.5``发送协议包
- **基本思想**：每个路由器将其已知的**链路状态信息**告诉邻居，收敛以后，网络上**每个路由器**对**全网的链路状态**有**相同的认识**。。然后每台路由器根据了解到的全网链路状态，独立计算路由。

## 2. ``OSPF``概念详解

### 2.1 链路状态数据库（``LSDB``）与``LSA``

- **链路状态广告（``LSA``）**：  
  - 每个OSPF路由器生成LSA，描述自身的接口、状态及与邻居的连接。  
  - ``LSAs``在同一区域内泛洪，构成所有路由器共享的链路状态数据库（``LSDB``）。

- **链路状态数据库（``LSDB``）**：  
  - 每个路由器根据收到的LSA构建完整的拓扑图，用于后续的路径计算。

### 2.2 ``OSPF``区域划分

- **区域（``Area``）**：  
  - 将网络划分为多个区域可以限制``LSA``泛洪，降低每个路由器的处理负担。  
  - **骨干区域（``Area 0``）**：所有非骨干区域必须通过骨干区域互联。  
  - **非骨干区域**：可以为普通区域、``Stub``区域、``Totally Stubby Area``或``NSSA``（``Not-So-Stubby Area``），以满足不同网络需求。

### 2.3 邻居关系与``DR``/``BDR``选举

- **邻居发现**：  
  - ``OSPF``使用``Hello``协议在多访问网络（如以太网）中定期发送``Hello``包，发现并维护邻居关系。
  
- **DR/BDR选举**：  
  - 在广播或多访问网络中，为减少LSA交换量，选举出一个``Designated Router``（``DR``）和一个``Backup Designated Router``（``BDR``）。  
  - 邻居通过比较优先级和``Router ID``进行选举。

### 2.4 链路状态广告（``LSA``）类型

- **类型1：``Router LSA``**  
  - 描述本路由器的接口状态和连接信息，仅在同一区域内泛洪。
  
- **类型2：``Network LSA``**  
  - 由DR生成，描述多访问网络中所有成员路由器的信息。
  
- **类型3：``Summary LSA``**  
  - 由区域边界路由器（ABR）生成，跨区域传递网络前缀信息。
  
- **类型4：``ASBR Summary LSA``**  
  - 描述AS边界路由器（ASBR）的信息，用于指示外部路由来源。
  
- **类型5：``AS External LSA``**  
  - 用于通告外部路由信息，适用于非Stub区域。
  
- **类型7：``NSSA LSA``**  
  - 在NSSA区域内用于传递外部路由信息，随后由``ABR``转换为类型5 ``LSA``。

### 2.5 路径计算与``Dijkstra``算法

- 每个OSPF路由器使用其LSDB构建网络拓扑图，并运行Dijkstra算法计算最短路径树。  
- **路径成本（Cost）**：通常与链路带宽有关，接口的成本决定了最终路由选择。

### 2.6 OSPF定时器

- **Hello间隔**：默认10秒（在广播网络上），用于定期发送Hello包以维持邻居关系。  
- **死区时间（Dead Interval）**：默认40秒，若在此期间未接收到邻居Hello包，则认为邻居不可达。  
- **LSA刷新间隔**：默认30分钟，定期刷新LSA以确保拓扑信息的新鲜度。

## 3. OSPF协议的工作过程
### 3.1 发现邻居
- 通过组播``hello``包
- 所有邻居都**可能**跟自己交换链路状态信息
{{< external-image src="https://pic.ashersu.cn/aurora/articles/2f2e10bd85ee38546fcdcf33f752471d.png" alt="image.png" >}}

***eg.***
{{< external-image src="https://pic.ashersu.cn/aurora/articles/d27b575273b06397a44736d9b137bd8c.png" alt="image.png" >}}

### 3.2 建立**邻接**关系
- **只有**建立**邻接关系**的邻居路由器才会交换链路状态信息关系
- 不是跟所有邻居都建立邻接
- 在网络中选举**``DR``和``BD``R**，网络内所有路由器**只与**``DR``和``BDR``建立邻接关系
- 广播性网络中会选``DR``和``BDR``，``PPP``网络中不会选举``DR``和``BDR``

#### 问题1. 为什么不和所有的邻居建立邻接关系？
减少邻接关系，减少资源消耗
{{< external-image src="https://pic.ashersu.cn/aurora/articles/a4da96ace91127c9b4e95f7fd735a665.png" alt="image.png" >}}
#### 问题2. 为什么同时选举DR和BDR
防止``DR``宕机，导致区域网络不可用

### 3.3 传递链路状态信息
- 每台设备都有一个``LSDBink state Database``
**链路状态数据库**)，
- ``LSDB``中每一条就是``LSA``(``Link state Advertisement``，**链路状态公告**)：描述链路状态信息，例如网络中某台路由器的编号是什么，其直连的网段是什么，开销是多少等

**更新机制**：
- **触发更新**或**每隔30分钟**更新一次
	- **触发更新**:如果网络发生变化，不需要等到``30``分钟周期，立刻向邻居发送信息。
- **增量更新**机制，**只发邻居需要的``LSA``**
- 收敛以后，区域内**所有路由器**具有**相同的``LSDB``**，这个``LSDB``能体现全网的链路状态(该网络中有哪些路由器，各自编号是伟么，每台路由器直连的网段是什么，开销是多少)
{{< external-image src="https://pic.ashersu.cn/aurora/articles/f4b45733418c8e51cdad99d801fb98b1.png" alt="image.png" >}}

### 3.4 路由计算
1. 通过1，2，3步后，每台路由获取相同的``LSDB``。此时每台路由都可以获取到完整的网络拓扑结构。
{{< external-image src="https://pic.ashersu.cn/aurora/articles/b63c5e3d18395dfd8d3c7223620948bb.png" alt="image.png" >}}
2. 计算出自己到达各路由的的最短路径
{{< external-image src="https://pic.ashersu.cn/aurora/articles/430a3ef76e73ccc2d0760dead3501749.png" alt="image.png" >}}
## 4. OSPF配置命令

下面分别给出Cisco和Huawei设备上的OSPF配置示例。

### 4.1 Cisco设备上的OSPF配置

```bash
# 进入全局配置模式
configure terminal

# 启动OSPF进程，假设进程号为1
router ospf 1

# 配置Router ID（建议确保唯一性）
router-id 1.1.1.1

# 指定需要参与OSPF的网络（使用通配符掩码），归入对应区域（例如Area 0）
network 10.1.1.0 0.0.0.255 area 0

# （可选）配置接口优先级，影响DR/BDR选举
interface GigabitEthernet0/1
 ip ospf priority 100

# 退出配置模式
end
```
### 4.2 Huawei设备上的OSPF配置
```bash
# 进入系统视图
system-view

# 启动OSPF进程，假设进程号为1
ospf 1

# 配置Router ID
router-id 1.1.1.1

# 在OSPF进程下配置区域及网络声明
area 0.0.0.0
network 10.1.1.0 0.0.0.255

# 或者在接口上直接启用OSPF，并指定区域
interface GigabitEthernet0/0/0
ospf enable 1 area 0.0.0.0
```

### 4.3 常用调试与查看命令
#### 查看OSPF状态与邻居：

Cisco：

```bash
show ip ospf neighbor
show ip ospf
```

Huawei：

```bash
display ospf peer
display ospf
```

#### 查看LSA信息：

Cisco：
```bash
show ip ospf database
```

Huawei：
```bash
display ospf lsdb
```
