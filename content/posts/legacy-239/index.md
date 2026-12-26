---
title: "大模型工作流平台架构设计"
date: 2025-04-24T13:37:28+08:00
lastmod: 2025-04-27T11:04:19+08:00
description: "概览 整体架构分为四层： 1. 基础设施层 ：使用 Spring Cloud Gateway 做统一 API 网关，Spring Vault 管理密钥，Resilience4j 实现熔断限流，Micrometer+Prometheus+Grafana 监控，Jedis（或 Lettuce）做缓存。 2. Agent 层 ：基于 Spring Boot..."
categories: ["架构"]
tags: []
draft: false
toc: true
legacyId: 239
legacyFeatured: false
legacyTop: false
---
## 概览  
整体架构分为四层：  
1. **基础设施层**：使用 Spring Cloud Gateway 做统一 API 网关，Spring Vault 管理密钥，Resilience4j 实现熔断限流，Micrometer+Prometheus+Grafana 监控，Jedis（或 Lettuce）做缓存。  
2. **Agent 层**：基于 Spring Boot + Spring Data JPA（PostgreSQL）存储 Prompt 模板，FreeMarker 做模板渲染，networknt/json-schema-validator 校验。  
3. **节点层**：以 Spring Boot 微服务形式封装节点，使用 gRPC Java 调用、Resilience4j 重试，YAML/JSON 定义流转，Spring AMQP（RabbitMQ）或直接并行调用。  
4. **工作流层**：推荐 Netflix Conductor（Java 原生）、或 Camunda BPM／Flowable，均提供 Java SDK 和 JSON/YAML DSL，支持分布式执行与多租户。

---

## 1. 基础设施层

### 1.1 API 网关  
- **Spring Cloud Gateway**：基于 Spring WebFlux，支持路由转发、安全、监控等横切功能，配置简单、可扩展  ([Spring Cloud Gateway](https://spring.io/projects/spring-cloud-gateway?utm_source=chatgpt.com))。  
- **跨语言 gRPC 转接**：若需 gRPC 支持，可在 Spring Cloud Gateway 后端配置 gRPC 服务代理，或额外部署 Envoy 做 gRPC 转发。

### 1.2 安全与鉴权  
- **Spring Vault**：通过 `VaultTemplate` 或注解方式集中拉取和加密存储 API Key，支持多种认证机制（Token、AppRole、AWS IAM）  ([Spring Vault](https://spring.io/projects/spring-vault?utm_source=chatgpt.com))。  
- **细粒度限额控制**：可结合 Spring Cloud Gateway 的限流过滤器（Redis 存储令牌桶状态）实现用户／模型级限流。

### 1.3 熔断与重试  
- **Resilience4j**：轻量级、模块化的熔断、限流、重试、隔离库，直接与 Spring Boot 兼容，可通过注解或函数式 API 实现重试和熔断  ([Retry - resilience4j](https://resilience4j.readme.io/docs/retry?utm_source=chatgpt.com))。  
- 配合 Spring AOP 或 `RetryRegistry` 动态管理不同模型的重试策略。

### 1.4 监控与告警  
- **Micrometer**：作为指标采集桥接层，将应用内部调用时延、成功率等指标暴露给 Prometheus  ([Spring Boot, Micrometer, Prometheus and Grafana - how to add ...](https://medium.com/%40aleksanderkolata/spring-boot-micrometer-prometheus-and-grafana-how-to-add-custom-metrics-to-your-application-712c6f895f6b?utm_source=chatgpt.com))。  
- **Prometheus + Grafana**：Prometheus 抓取 Micrometer 暴露的 `/actuator/prometheus`，Grafana 可用丰富的 JVM & HTTP 仪表盘，结合 Alertmanager 实现告警。

### 1.5 缓存层  
- **Jedis**：Redis 的同步 Java 客户端，简单高效；也可选 Lettuce 获得异步/响应式支持  ([redis/jedis: Redis Java client - GitHub](https://github.com/redis/jedis?utm_source=chatgpt.com))。  
- Cache-aside 模式缓存高频 Prompt 响应，降低后端调用成本。

---

## 2. Agent 层

### 2.1 Prompt 模板存储  
- **Spring Boot + Spring Data JPA**：定义 `PromptTemplate` 实体，对应 PostgreSQL 表，支持标签、版本、审批状态字段，REST 接口管理  ([Spring Boot + Spring Data JPA + PostgreSQL example - Mkyong.com](https://mkyong.com/spring-boot/spring-boot-spring-data-jpa-postgresql/?utm_source=chatgpt.com))。  

### 2.2 模板渲染  
- **FreeMarker**：Java 专用模板引擎，FTL 语法简单，支持宏和自定义指令，将上下文变量注入 Prompt  ([FreeMarker Java Template Engine](https://freemarker.apache.org/index.html?utm_source=chatgpt.com))。  

### 2.3 JSON Schema 校验  
- **networknt/json-schema-validator**：支持 JSON Schema Draft4–2020-12，启动前后校验输入输出格式，保证 Prompt 参数合法  ([networknt/json-schema-validator - GitHub](https://github.com/networknt/json-schema-validator?utm_source=chatgpt.com))。  

### 2.4 策略插件化  
- 可借助 **Spring 插件机制**（如 Spring Factories + 自定义注解）或 **Pluggy-style** 插件框架，实现温度调度、长度控制、重试策略的可插拔化。

---

## 3. 节点层

### 3.1 节点定义  
- 采用 YAML/JSON 文件描述，每个节点对应一个 Spring Boot 服务，例如：  
  ```yaml
  name: Summarize
  agent: text-summarizer
  inputs:
    - article_text
  outputs:
    - summary
  ```  
- 使用 Jackson 的 YAML 模块反序列化为 Java 对象。

### 3.2 前处理  
- 文本分片（chunking）可自实现，或借鉴 Hugging Face 的 sliding window 算法；  
- 必要时结合 ElasticSearch 检索增强。

### 3.3 模型调用  
- **gRPC Java**：官方 `grpc-java` 库生成 Stub，异步调用底层 Agent 服务  ([The Java gRPC implementation. HTTP/2 based RPC - GitHub](https://github.com/grpc/grpc-java?utm_source=chatgpt.com))。  
- 或者通过 RestTemplate/WebClient 调用 Spring Cloud Gateway 暴露的统一 REST 接口。

### 3.4 后处理与结构化  
- 渲染后输出用 Jackson 解析为 Java 对象，通过 JSON Schema 再校验一次，使用自定义校验失败策略。

### 3.5 错误重试与降级  
- **Resilience4j Retry**：配置指数退避、最大重试次数，失败后可 fallback 到小模型或默认值  ([Retry - resilience4j](https://resilience4j.readme.io/docs/retry?utm_source=chatgpt.com))。  

### 3.6 日志与审计  
- 使用 **Logback + SLF4J** 输出结构化日志，结合 **Grafana Loki** 存储与查询，关键请求链路打 traceId，方便排障。

---

## 4. 工作流层

### 4.1 开源引擎选型  
- **Netflix Conductor**：Java 原生，使用 JSON DSL 定义 Workflow，内置 Task Worker 池，易于水平扩展  ([Netflix Conductor: A microservices orchestrator](https://techblog.netflix.com/2016/12/netflix-conductor-microservices.html?utm_source=chatgpt.com)) ([Dynamic Workflows using Code in Netflix Conductor | Orkes Platform](https://orkes.io/blog/dynamic-workflows-using-code-in-netflix-conductor/?utm_source=chatgpt.com))。  
- **Camunda BPM / Flowable**：基于 BPMN 2.0，可用 Java API 或 Modeler 设计流程，支持事务、事件驱动，社区成熟  ([How to choose the right Camunda architecture.](https://camunda.com/blog/2020/04/how-to-choose-the-right-camunda-architecture/?utm_source=chatgpt.com))。  

### 4.2 编排与执行  
- 将节点服务注册为 Conductor/ Camunda 的 Worker，流程引擎通过 Kafka/RabbitMQ 分发任务；  
- Conductor 提供 Java 客户端 SDK，Camunda 可内嵌到 Spring Boot 项目，通过 REST 或 Java Delegate 调用。

### 4.3 调度与触发  
- 支持 Cron 定时、消息队列/文件事件触发；  
- Conductor 的 Event Handler 或 Camunda 的 Message Catching 可实现事件驱动。

### 4.4 监控与多租户  
- Conductor 自带 UI，监控 Workflow 状态；Camunda Cockpit 与 Operate 提供可视化监控；  
- 多租户可在不同 Namespace 部署、或通过租户 ID 隔离流程定义与数据。



**总结**：  
- 全链路基于 **Spring Boot** 微服务，贯穿 **Spring Cloud Gateway**、**Spring Vault**、**Resilience4j**、**Micrometer**、**Jedis** 等成熟 Java 技术栈。  
- Agent 层使用 **FreeMarker** + **JSON Schema** 做模板化管理，节点层用 **gRPC Java** 与 **Resilience4j** 做高可用调用。  
- 工作流推荐 **Netflix Conductor** 或 **Camunda BPM**，二者均提供 Java 原生 SDK 和可视化管理。  
如此一来，整个大模型工作流平台即可在 Java 生态下平滑落地，并具备高扩展性、可观测性和多租户能力。
