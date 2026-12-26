---
title: "Nacos 分布式协议详解：Raft、Distro 与服务发现流程"
date: 2026-11-24T00:00:00+08:00
description: "从 CAP 理论出发，梳理 Nacos 中 Raft 与 Distro 协议的工作机制，以及配置管理、服务发现和故障恢复流程。"
categories:
  - 分布式系统
tags:
  - Nacos
  - Raft
  - Distro
  - CAP
  - 服务发现
draft: false
---

## 1. CAP理论基础

### CAP定理

在分布式系统中，无法同时满足以下三个特性：

- **Consistency（一致性）**：所有节点同时看到相同的数据
- **Availability（可用性）**：系统持续可用，即使部分节点故障
- **Partition tolerance（分区容错性）**：系统在网络分区时仍能工作

### CP vs AP选择

- **CP系统**：牺牲可用性，保证强一致性（如配置管理）
- **AP系统**：牺牲强一致性，保证高可用性（如服务发现）

## 2. CP协议 - Raft算法详解

### Raft算法核心概念

### 节点状态

- **Leader**：唯一的写入节点，处理所有客户端请求
- **Follower**：被动接收日志，响应Leader和Candidate请求
- **Candidate**：Leader选举期间的临时状态

### 任期（Term）

- 单调递增的逻辑时钟
- 每次选举开始新任期
- 用于检测过期信息

### Raft Leader选举过程

```mermaid
graph TD
    A[所有节点初始为Follower] --> B{收到Leader心跳?}
    B -->|是| C[保持Follower状态]
    B -->|否，超时| D[转为Candidate]
    D --> E[增加Term，投票给自己]
    E --> F[向其他节点请求投票]
    F --> G{获得多数票?}
    G -->|是| H[成为Leader]
    G -->|否| I{收到更高Term?}
    I -->|是| J[转为Follower]
    I -->|否| K[等待，重新选举]
    H --> L[发送心跳维持领导地位]
    C --> B
    J --> B
    K --> D

```

### Raft日志复制过程

```mermaid
sequenceDiagram
    participant C as Client
    participant L as Leader
    participant F1 as Follower1
    participant F2 as Follower2
    participant F3 as Follower3

    C->>L: 写请求(配置变更)
    L->>L: 写入本地日志(未提交)

    par 并发发送AppendEntries
        L->>F1: AppendEntries(日志条目)
        L->>F2: AppendEntries(日志条目)
        L->>F3: AppendEntries(日志条目)
    end

    F1->>L: Success
    F2->>L: Success
    F3->>L: Failed(网络故障)

    Note over L: 收到多数派确认(3/4)
    L->>L: 提交日志条目
    L->>C: 响应成功

    par 通知Follower提交
        L->>F1: 下次心跳通知提交
        L->>F2: 下次心跳通知提交
        L->>F3: 重试发送日志
    end

```

### Nacos中CP模式配置管理流程

```mermaid
flowchart TD
    A[客户端配置写入请求] --> B{当前节点是Leader?}
    B -->|否| C[转发到Leader节点]
    B -->|是| D[写入Raft日志]
    C --> D
    D --> E[复制到多数派节点]
    E --> F{多数派确认?}
    F -->|否| G[写入失败]
    F -->|是| H[提交日志条目]
    H --> I[更新状态机]
    I --> J[响应客户端成功]
    J --> K[推送配置变更给订阅者]

    style D fill:#e1f5fe
    style H fill:#c8e6c9
    style K fill:#fff3e0

```

## 3. AP协议 - Distro算法详解

### Distro算法特点

- **最终一致性**：优先保证可用性
- **数据分片**：每个节点负责部分数据
- **本地优先**：就近访问，异步同步
- **去中心化**：无单点故障

### Distro数据分片策略

```mermaid
graph LR
    A[服务实例] --> B[计算Hash值]
    B --> C[Hash ServiceName % NodeCount]
    C --> D[确定负责节点]

    subgraph "集群节点"
        N1[Node1<br/>负责: ServiceA, ServiceD]
        N2[Node2<br/>负责: ServiceB, ServiceE]
        N3[Node3<br/>负责: ServiceC, ServiceF]
    end

    D --> N1
    D --> N2
    D --> N3

```

### Distro服务注册流程

```mermaid
sequenceDiagram
    participant C as Client
    participant N1 as ResponsibleNode
    participant N2 as Node2
    participant N3 as Node3

    C->>N1: 服务注册请求
    N1->>N1: 本地存储(立即生效)
    N1->>C: 立即响应成功

    Note over N1: 异步同步到其他节点
    par 异步同步
        N1->>N2: 同步服务实例数据
        N1->>N3: 同步服务实例数据
    end

    N2->>N1: 同步确认
    N3->>N1: 同步确认

    Note over N1,N3: 最终一致性达成

```

### Distro数据同步机制

```mermaid
flowchart TD
    A[数据变更] --> B[写入本地负责节点]
    B --> C[立即响应客户端]
    B --> D[加入同步队列]
    D --> E[异步同步到其他节点]

    E --> F{同步成功?}
    F -->|是| G[标记同步完成]
    F -->|否| H[重试机制]
    H --> I{达到最大重试?}
    I -->|否| E
    I -->|是| J[记录失败日志]

    subgraph "定期校验"
        K[全量数据校验] --> L[发现差异]
        L --> M[数据修复]
        M --> K
    end

    style B fill:#c8e6c9
    style C fill:#e8f5e8
    style E fill:#fff3e0

```

## 4. Nacos服务发现完整流程

### 服务注册流程

```mermaid
sequenceDiagram
    participant App as 应用实例
    participant NC as Nacos Client
    participant NS as Nacos Server
    participant Other as 其他节点

    App->>NC: 启动服务注册
    NC->>NS: 发送注册请求
    Note over NS: 计算负责节点
    NS->>NS: 存储到本地内存
    NS->>NC: 立即响应成功
    NC->>App: 注册完成

    par 异步操作
        NS->>Other: 异步同步实例数据
        NC->>NS: 定期发送心跳
    end

    loop 心跳维持
        NC->>NS: 心跳请求
        NS->>NC: 心跳响应
    end

```

### 服务发现流程

```mermaid
sequenceDiagram
    participant Consumer as 服务消费者
    participant NC as Nacos Client
    participant NS as Nacos Server
    participant Cache as 本地缓存

    Consumer->>NC: 获取服务实例
    NC->>Cache: 检查本地缓存

    alt 缓存存在且未过期
        Cache->>NC: 返回缓存数据
        NC->>Consumer: 返回服务实例列表
    else 缓存不存在或过期
        NC->>NS: 查询服务实例
        NS->>NC: 返回最新实例列表
        NC->>Cache: 更新本地缓存
        NC->>Consumer: 返回服务实例列表
    end

    Note over NC: 订阅服务变更推送
    NS->>NC: 推送服务变更
    NC->>Cache: 更新缓存
    NC->>Consumer: 通知变更

```

## 5. 故障场景处理

### CP模式故障处理

```mermaid
flowchart TD
    A[Leader节点故障] --> B[其他节点选举超时]
    B --> C[转为Candidate状态]
    C --> D[发起新的选举]
    D --> E{获得多数票?}
    E -->|是| F[成为新Leader]
    E -->|否| G[选举失败]
    F --> H[开始处理客户端请求]
    G --> I[等待下次选举]
    I --> C

    J[网络分区] --> K{多数派在哪一边?}
    K -->|Leader在多数派| L[继续提供服务]
    K -->|Leader在少数派| M[停止写入服务]
    M --> N[等待网络恢复]
    N --> O[同步数据，恢复服务]

```

### AP模式故障处理

```mermaid
flowchart TD
    A[节点故障] --> B[其他节点正常服务]
    B --> C[故障节点负责的数据]
    C --> D[临时由其他节点代理]
    D --> E[节点恢复]
    E --> F[数据同步]
    F --> G[恢复正常分片]

    H[网络分区] --> I[各分区独立服务]
    I --> J[网络恢复]
    J --> K[数据合并与校验]
    K --> L[解决冲突]
    L --> M[最终一致性]

    style B fill:#c8e6c9
    style I fill:#fff3e0
    style M fill:#e8f5e8

```

## 6. 混合模式协调机制

### Nacos双协议协调

```mermaid
graph TB
    subgraph "客户端请求"
        A[配置管理请求] --> B[CP模式处理]
        C[服务发现请求] --> D[AP模式处理]
    end

    subgraph "CP模式 - Raft集群"
        B --> E[Leader选举]
        E --> F[强一致性写入]
        F --> G[多数派确认]
    end

    subgraph "AP模式 - Distro集群"
        D --> H[数据分片]
        H --> I[本地写入]
        I --> J[异步同步]
    end

    subgraph "协调机制"
        G --> K[配置变更通知]
        J --> L[服务实例变更]
        K --> M[推送给订阅客户端]
        L --> M
    end

    style B fill:#ffcdd2
    style D fill:#c8e6c9
    style K fill:#fff3e0
    style L fill:#fff3e0

```

## 总结

Nacos通过巧妙地结合CP和AP协议，实现了：

1. **配置管理**：使用Raft算法保证强一致性，确保配置的准确性
2. **服务发现**：使用Distro算法保证高可用性，提供快速的服务发现能力
3. **故障容错**：针对不同场景采用不同的容错策略
4. **性能优化**：通过缓存、异步同步等机制提升系统性能

这种混合模式的设计使得Nacos能够在不同场景下提供最适合的一致性保证，是一个典型的工程化分布式系统实现。
