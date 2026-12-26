---
title: "Kafka 实战与原理 · 从支付回单到 MQ 选型"
date: 2026-12-13T21:52:00+08:00
description: "Kafka 核心知识体系、MQ 选型依据、支付回单案例与 Java 实战实验。"
categories:
  - 分布式系统
tags:
  - Kafka
  - 消息队列
  - RocketMQ
  - RabbitMQ
draft: false
---

已结合当前支付项目，整理了一份 **Kafka 原理、实战、生产故障处理及 MQ 选型指南**，并配套了可运行的 Java 实验。

- [Kafka 实战与原理、MQ 选型完整文档](#kafka-guide)
- [Kafka Java 实验说明](#kafka-lab)
- [Java 实验源码](#kafka-source)

## 一、Kafka 核心知识体系

| 模块 | 重点掌握内容 |
|---|---|
| 基础架构 | Broker、Topic、Partition、Consumer Group |
| 高性能原理 | 顺序写、Page Cache、零拷贝、批量发送、压缩 |
| 高可用原理 | Leader、Follower、ISR、HW、KRaft |
| 生产者 | 分区策略、ACK、重试、幂等生产者 |
| 消费者 | Offset、Rebalance、手动提交、并发消费 |
| 消息可靠性 | 消息丢失、重复消费、顺序消费、事务消息 |
| 生产实践 | 消息积压、死信、重试、扩容、容量估算 |
| 分布式事务 | Outbox、最终一致性、业务幂等、Exactly Once |

## 二、MQ 选型依据

| 对比维度 | Kafka | RocketMQ | RabbitMQ | Redis Streams |
|---|---|---|---|---|
| 核心优势 | 高吞吐、事件流 | 业务消息能力丰富 | 灵活路由、任务分发 | 轻量、低延迟 |
| 消息回放 | 强 | 支持 | 常规队列较弱 | 支持 |
| 延迟消息 | 需要额外设计 | 原生支持 | TTL + 死信等方案 | 需要额外设计 |
| 事务能力 | Kafka 内事务 | 事务消息及回查 | AMQP 事务、发布确认 | Redis 本地事务 |
| 顺序消息 | 分区内有序 | 消息组有序 | 需控制消费并发 | 需控制消费并发 |
| 典型场景 | 日志、CDC、大数据 | 订单、交易、定时任务 | 异步任务、通知、路由 | 轻量异步任务 |

**实际选型建议：**

- **日志采集、实时计算、海量事件分发**，优先 Kafka。
- **订单超时关闭、事务消息、定时消息**，优先评估 RocketMQ。
- **异步任务、复杂路由、固定延迟重试**，优先评估 RabbitMQ。
- **已有 Redis、规模可控且允许恢复的任务**，可以考虑 Redis Streams。

最终还需要结合吞吐量、P99 延迟、消息可靠性、故障恢复时间、运维成本和团队技术储备决定。

## 三、当前支付项目中的实际问题

通过检查现有代码，发现几个值得重点关注的风险。

| 问题 | 潜在后果 | 建议 |
|---|---|---|
| 生产者异步发送后直接返回 `success` | 发送失败无法及时感知 | 发送结果确认、Outbox |
| `acks=1`、`retries=0` | 故障时存在消息丢失风险 | `acks=all`、幂等生产、合理重试 |
| 消费者在 `finally` 中确认消息 | 数据库更新失败仍可能提交位点 | 事务成功后确认 |
| 发送回单时未指定消息 Key | 同一交易的消息可能乱序 | 使用 `tradeNo` 作为 Key |
| JSON 对象与字符串序列化配置可能不匹配 | 消息序列化失败 | 统一消息契约 |

相关代码可直接查看 Kafka 生产者 和 Kafka 消费者。

上述发现基于仓库静态检查，实际生效配置仍需结合运行环境确认。本次没有修改原有支付业务代码。

## 四、实战实验

已使用真实的嵌入式 Kafka Broker、JDK 17 和 H2 数据库完成验证。

| 实验 | 结果 |
|---|---|
| 消费失败后错误提交 Offset | ✅ 验证重启后跳过失败记录 |
| 数据库事务回滚后重新消费 | ✅ 验证消息重新投递 |
| 数据库提交后宕机、重复消息、旧版本消息 | ✅ 验证业务数据最终只更新一次 |

**3 个测试全部通过。** 可在项目根目录运行：

```bash
mvn -f examples/kafka-receipt-lab/pom.xml test
```

实验使用单节点 Kafka，未覆盖多副本故障切换和生产环境性能压测。

建议重点理解一个结论：**Kafka 能够提供可靠的消息传递机制，但支付业务的最终正确性仍然需要依靠数据库事务、业务幂等、异常补偿和对账机制共同保证。**

---

## Kafka 实战与原理 · 从支付回单到 MQ 选型 {#kafka-guide}

[运行 Java 实验](#kafka-lab) · [查看测试源码](#kafka-source) · [跳到 MQ 选型](#selection) · [跳到故障排查](#ops)

**交易服务今天已经处理过一张回单，明天上线的对账服务还需要重新读它吗？** 如果需要，再问保留多久、如何重放、重复执行是否安全。这几个答案往往比峰值 TPS 更能决定 MQ 选型。

| 业务需求 | 建议 | 关键约束 |
|---|---|---|
| 回单生成后，交易、对账、审计各自处理，允许补历史 | Kafka，每个业务一个消费组 | 明确保留期、幂等和历史格式兼容性 |
| 10 秒后再查一次通道，成功后结束这项任务 | 沿用现有 RabbitMQ 延迟队列或持久化调度表 | 重试上限、任务截止时间、通道限流、重复查单成本 |
| 新系统大量使用定时消息，且希望用事务消息衔接本地事务 | 评估 RocketMQ 5.x | 验证定时精度、最大时长、回查逻辑、运维成本 |
| 扣款时必须立即知道余额是否足够 | 先用账户服务的本地事务做校验与记账，成功事件可异步发布 | 业务唯一流水、并发控制、结果查询和对账 |

下文用仓库中的回单链路说明问题。代码引用来自静态检查，配置中心和运行环境可能有覆盖。实验独立运行，不接入支付环境。分区、副本、容量数字均标明了用途。

### 1. 从一张回单看清三次确认

仓库中，招行 PaymentService 组装 `tradeNo` 和 `receiptsUrl`，通过 Kafka.send 投递到 `topic.trade.receipts`。交易消费者 用组 `topic.group.trade` 读取，按交易号查找记录并更新回单地址。

```text
通道服务 ── send ──▶ Kafka 分区 Leader ── 复制 ──▶ ISR 中的其他副本
    ◀── ① 发送结果 ────────┘
                         │ 拉取
                         ▼
                   交易消费者 ── ② 本地事务提交 ──▶ 交易库
                         └──── ③ 提交下一条位点 ──▶ 组协调器
```

| 确认 | 它回答的问题 | 仓库中的风险和应对 |
|---|---|---|
| ① Producer 收到成功结果 | Broker 是否按指定 `acks` 确认了写入？ | 工具方法注册异步回调后立即返回 `"success"`，调用处没等待回调。失败只记日志。关键事件要持久化待发记录，收到确认后再标记已发送 |
| ② 数据库提交 | 回单是否确实写进了正确的交易？ | 交易不存在时抛异常，`updateById` 的影响行数未校验。需区分缺失、已处理、旧版本和真正失败 |
| ③ 消费组提交 offset | 该组下次从哪里开始读？ | 异常被捕获，`finally` 仍执行 `ack.acknowledge()`。提交成功后该组会跳过失败记录，积压为零也可能缺回单 |

**还有一个更早的失败点。** 招行配置 声明 `StringSerializer`、`acks=1`、`retries=0`，调用处传入 `JSONObject`。若该配置实际生效且没有转换器，序列化可能在 `send` 内同步失败，异步回调也收不到。应核实实际 ProducerFactory，统一为显式序列化的 JSON 字符串或配套的 JSON 编解码器。交易端配置 关闭自动提交，设置 `manual_immediate`。手动确认仍需选对时机。

### 2. Kafka 如何把一条事件交给多个业务

#### 2.1 分区、Key 和顺序

Topic 是一类事件。每个 Partition 是一条可追加的有序日志。Broker 存储分区副本。记录的唯一位置由 `(topic, partition, offset)` 确定，业务去重另用 `eventId`。例如下面是一种设计，P2 是实验观察到的分区。

```text
topic.trade.receipts  （示意分配）
 P0 ───────────────▶ 交易组实例 A       ┐
 P1 ───────────────▶ 交易组实例 B       ├─ 对账组实例 C 独立读取 P0、P1、P2
 P2 [0][1][2] ─────▶ 交易组实例 A       ┘
     v2 v2 v1
```

- **组内分工，组间独立。** 常规 `subscribe` 消费组稳定时，一个分区在组内只分配给一个成员。3 个分区、5 个消费者同时订阅这一个 Topic，最多 3 个有分区可读。给对账服务配置交易组的 groupId 会让二者分摊消息。
- **同一交易有序。** 发送时明确指定 `key=tradeNo`。在分区数、序列化方式、分区策略稳定且按 Key 分区的前提下，同一 Key 通常落在同一分区。当前封装只传 Topic 和值，无法依靠 JSON 内的交易号选分区。
- **写入顺序和业务时间可能不同。** 多个生产者竞争、异步线程池、重试 Topic、扩分区都可能影响最终处理顺序。按分区串行处理或按 Key 串行调度，并校验业务版本。扩分区前评估 Key 重映射，严格有序时可排空旧流量后切换新 Topic。
- **Key 决定热点。** 用商户号可约束同商户顺序，大商户也可能占满单分区。若只要求交易内有序，用交易号分散负载。全局有序可以用单分区加串行消费，系统吞吐随之受限。

#### 2.2 写入、副本和故障切换

1. Producer 从 `bootstrap.servers` 中的入口获取元数据，找到目标分区的 Leader。序列化后按分区攒批，Sender 将批次发给对应 Broker。
2. Leader 追加本地日志，Follower 主动拉取并复制。ISR 是满足同步条件的副本集合，包含 Leader。副本跟不上时可能离开 ISR。
3. 以常规 ISR 模式为例，`acks=0` 不等 Broker 确认，`acks=1` 等 Leader 写入，`acks=all` 等当前 ISR 满足复制确认条件。`min.insync.replicas` 设置使用 all 时允许成功写入的最小同步副本数。
4. KRaft 控制器通过多数派维护集群元数据，负责分区 Leader 选举等控制工作。业务消息走分区的数据复制路径。避免允许落后副本强行当选 Leader，否则可能丢失已确认记录。Kafka 4.x 已移除 ZooKeeper 模式，老集群要按版本核对。

**生产设计示例** · 副本数 3、跨故障域、`min.insync.replicas=2`、`acks=all`，关闭非同步副本强制选举。ISR 为 3 时通常等 3 份，降到 2 时仍能写，降到 1 时写入失败，生产者需保留待发任务。只设 `acks=all` 且最小 ISR 为 1，可能在只剩 Leader 时仍成功。复制确认也不代表每个副本都已执行物理刷盘。

#### 2.3 为什么吞吐高，代价在哪里

| 机制 | 收益 | 应同时观察 |
|---|---|---|
| 分区并行、分段追加日志、操作系统页缓存 | 减少随机写，近期数据往往可从缓存读取 | 热分区、磁盘带宽、大规模回放造成的缓存竞争 |
| Producer 按分区批量发送，批次压缩 | 减少请求和网络字节 | `batch.size`、`linger.ms`、压缩 CPU、低流量时的等待时间 |
| Consumer 批量拉取，合适路径可用零拷贝传输 | 摊薄网络往返和数据拷贝开销 | TLS、格式转换等会改变传输路径。增大批量还会延长处理时间 |

日志分段配合稀疏 offset 索引、时间索引定位记录。`cleanup.policy=delete` 按时间或容量清理符合条件的旧段，消费者落后也不会阻止到期删除。`compact` 异步保留每个 Key 的较新状态，可能暂时存在多条，带 Key 的空值是删除标记。需要完整审计历史时，单靠压缩主题无法满足，要按审计要求另做归档。

#### 2.4 位点、可见性和 Rebalance

假设分区中普通消息位点为 40、41、42，组已提交 40。一次 `poll` 取回三条后，本地 position 可达 43。若只完成了 40，安全提交值为 **41**。此时提交 43，重启后就会越过尚未完成的 41、42。

- 每个消费组按分区存储已提交位点，通常由组协调器写入 `__consumer_offsets`。`auto.offset.reset=earliest` 在没有有效位点或位点越界时才起作用。已有合法位点的组重启会继续读。
- LEO 是某个副本日志末尾的下一位置，HW 是复制进度形成的可读上界。`read_committed` 还受最后稳定位点 LSO 限制，跳过已中止事务记录。长时间未结束的事务可能让后续记录暂时不可见。
- 消费者加入、退出、失联或分区变化可能触发重新分配。处理过慢超出 `max.poll.interval.ms` 也会带来分区移交风险。移交前只提交该分区连续完成部分，停止过期工作，防止旧实例继续改库。
- `max.poll.records` 控制一次交给应用的条数。若每条最慢按 200 ms 估算，串行 500 条就是 100 秒，还要加数据库等待和重试时间。优先限制批次与外部调用超时。异步处理时由消费线程管理 poll、暂停、恢复和提交，不要跨线程共享 KafkaConsumer。

### 3. 实战设计 · 从“能发能收”到故障可恢复

#### 3.1 定义事件契约

以下是建议的新契约。现有消息只有交易号、回单地址。升级时先让消费者兼容旧格式，再切换生产者，历史回放也要验证两种格式。

```json
{
  "eventId": "receipt-T100-2",
  "type": "ReceiptReady",
  "schemaVersion": 1,
  "tradeNo": "T100",
  "receiptVersion": 2,
  "objectKey": "receipts/T100/v2.pdf",
  "occurredAt": "2026-12-13T08:10:00Z"
}
```

`eventId` 在创建事件时生成并持久化，重发沿用。`schemaVersion` 描述格式，`receiptVersion` 由权威来源按交易单调递增。这里假设每笔交易只有一份有效回单，若允许多份，要把回单类型或回单 ID 纳入业务键。优先传受控对象标识，按权限取文件，避免长期保存会失效的签名 URL。日志、死信与回放环境同样要脱敏并限制访问。

#### 3.2 生产端 · 先保存发送意图，再异步投递

```text
本地事务：记录回单元数据 + 写 outbox(event_id 唯一, payload, status, next_retry_at)
提交后：后台任务带租约领取待发记录，或通过 CDC 读取已提交变更
发送：topic=topic.trade.receipts，key=tradeNo，value=序列化后的事件
成功回调：按 event_id 标记已发送，保留审计记录
失败或超时：记录原因，退避重试，超过阈值告警并可人工补发
```

上传对象存储与写本地库也存在间隙。可用稳定对象键支持重复上传，按通道回单清单核对缺失元数据。若发成功后服务在标记前退出，租约过期会再次投递，消费端必须容忍重复。CDC 方案也需处理重复和连接器停滞。

下面是现代客户端的起始配置示例。项目含旧版 Spring 依赖，迁移前先核实实际版本及最终生效参数。`min.insync.replicas` 和副本数在 Topic 或 Broker 侧设置。

```properties
spring.kafka.producer.key-serializer=org.apache.kafka.common.serialization.StringSerializer
spring.kafka.producer.value-serializer=org.apache.kafka.common.serialization.StringSerializer
spring.kafka.producer.acks=all
spring.kafka.producer.properties[enable.idempotence]=true
spring.kafka.producer.properties[max.in.flight.requests.per.connection]=5
spring.kafka.producer.properties[delivery.timeout.ms]=120000
spring.kafka.consumer.enable-auto-commit=false
spring.kafka.consumer.key-deserializer=org.apache.kafka.common.serialization.StringDeserializer
spring.kafka.consumer.value-deserializer=org.apache.kafka.common.serialization.StringDeserializer
spring.kafka.listener.ack-mode=manual_immediate
```

幂等 Producer 要求 `acks=all`、`retries>0`、`max.in.flight.requests.per.connection<=5`。移除原来的 `retries=0` 并确认现代默认重试值或显式设为正数。按业务时限设置投递超时，至少覆盖 `request.timeout.ms + linger.ms`。Producer 通过生产者 ID、epoch 和分区序号识别协议级重试，应用主动调用两次 `send` 仍是两条记录。

#### 3.3 消费端 · 数据库先提交，再确认位点

以下为 Spring 单条串行监听伪代码。假定监听器自身没有外围数据库事务，事务服务是由 Spring 代理的另一个 Bean，方法正常返回时事务已经提交。

```java
@KafkaListener(topics = "topic.trade.receipts", groupId = "topic.group.trade")
public void receive(String json, Acknowledgment ack) {
    ReceiptReady event = parseAndValidate(json);
    receiptService.applyInTransaction(event);
    ack.acknowledge();
}
```

`applyInTransaction` 里的四步决定重放是否安全。

1. 在同一数据库事务中写 `inbox`，唯一键为 `(业务处理器, eventId)`。只将这条约束的重复视为已处理，校验相同 ID 的内容是否冲突。去重记录至少覆盖允许的重放窗口。
2. 按交易号读取并检查交易。交易尚未创建可短暂重试，来源交易号错误则隔离排查。异常要让整个事务回滚，含刚写的 inbox。
3. 完整快照可执行 `UPDATE trade SET receipt_key=?, receipt_version=? WHERE trade_no=? AND receipt_version<?`。影响 0 行时复核当前版本和交易是否存在。旧版本无需覆盖，同版本不同内容应告警。**余额增减等增量事件不能套用跳版本逻辑**，应按业务流水去重并核查缺口。
4. 正常提交后确认位点。异常向外传播给已配置的容器错误处理器，保证该分区失败处被重新定位或保留重试。仅删除 `finally` 中的 ack 并吞掉异常，后续较大位点仍可能覆盖失败位置。

| 故障窗口 | 再次执行会怎样 | 处理办法 |
|---|---|---|
| 业务库已提交，事件没有发出 | 下游一直不知道 | Outbox 补发，监控最老待发记录年龄 |
| Broker 已写入，发送方超时 | 可能重复投递 | 客户端幂等重试，业务重发沿用 eventId |
| 数据库回滚，位点已提交 | 原组正常重启会跳过 | 对账发现缺口，隔离回放或针对性补发 |
| 数据库提交后，位点提交前宕机 | 同一记录可能再来 | 数据库唯一键与业务写入同一事务 |
| 请求银行超时，实际扣款结果未知 | 盲目重试可能重复扣款 | 稳定请求流水号、渠道幂等、先查单再决定是否重试，最终对账 |

#### 3.4 何时需要 Kafka 事务

- **至多一次**：先提交位点再处理，故障时可能漏执行。适用于允许损失的抽样数据。
- **至少一次**：成功处理后提交，故障时可能重复。回单写库适合这一模式，配合本地幂等与对账。
- **Kafka 内精确一次处理**：消费 A，计算后写 B，把 B 的输出与 A 的消费组位点放进同一个 Kafka 事务，使用 `sendOffsetsToTransaction`、`commitTransaction`，失败则中止并重新定位输入。下游使用 `read_committed`。事务生产者的 `transactional.id` 在并发实例间应唯一，重启时可稳定复用以隔离旧实例。

Kafka 事务覆盖 Kafka 内的写入和位点。MySQL、短信、银行 HTTP 调用有各自的提交边界。即使 Kafka 事务被中止，已发出的短信也无法自动撤回。外部系统必须提供幂等、状态查询或补偿机制。

#### 3.5 重试、死信和补偿

- **瞬态失败**如锁超时，可短暂退避并限制尝试次数。严格保序时暂停该分区、维持 poll，修复后从失败位置继续。代价是同分区其他交易也会等待。
- **长时间不可用**且允许跨过旧消息时，可投到重试 Topic 或持久化任务表，使用版本检查，限制重试流量。Kafka 普通 Topic 不按指定未来时刻自动投递。
- **格式错误或超限失败**进入死信主题（DLT），保留原 Topic、分区、offset、eventId、异常类别、尝试次数。反序列化错误可能发生在监听器之前，需要在反序列化器或容器层捕获。确认死信写入成功后才推进原位点，发送失败则保留原记录继续处理。Kafka 内转发也可以用事务原子提交。
- **死信需要闭环**。明确处理人、修复时限、重放范围、原始 ID 和核对报表。若后续事件依赖失败事件，进入死信后应阻断该业务键的推进或按序重建。


### 4. 容量与故障排查 {#ops}

#### 4.1 先算清恢复时间

以下为假设值，用于估算，不能当作产品基准。所有速率采用相同消息大小、可靠性和延迟约束。

| 要回答的问题 | 计算方法与例子 |
|---|---|
| 至少需要多少分区？ | 单分区实测写入 5,000 条/秒，最慢业务组每分区处理 1,000 条/秒，峰值 12,000 条/秒。下限为 `max(ceil(12000/5000), ceil(12000/1000)) = 12`。若目标利用率不超过 75%，起点是 16 个分区，再压测热点和故障降级 |
| 需要多少磁盘？ | 平均 2,000 条/秒，平均每条 1 KiB，保留 7 天，3 副本。未压缩数据约 `2000 × 1024 × 86400 × 7 × 3 ≈ 3.38 TiB`。还要按实测压缩率、索引、分段、迁移空间和磁盘水位修正 |
| 积压要多久才能追平？ | 积压 180 万条，持续流入 12,000 条/秒，实际成功处理 15,000 条/秒。净消化速度 3,000 条/秒，追平约 600 秒。若要求 5 分钟恢复，需持续处理至少 18,000 条/秒 |
| 加实例有用吗？ | 若每分区最多 1,000 条/秒，16 个分区最多约 16,000 条/秒，无法达到上述 5 分钟目标。可提高每分区处理速度、改造分区或限流。先排除共享数据库瓶颈 |

实际恢复取决于最慢分区。若一个热 Key 持续流入速度超过该分区处理能力，总吞吐仍有富余也追不平。保留期要覆盖发现故障、修复、追平和安全余量，另查容量上限是否导致提前清理。

#### 4.2 值班时按症状定位

```bash
# Kafka 发行包中的只读查询示例，连接参数替换为自己的测试环境
bin/kafka-topics.sh --bootstrap-server localhost:9092 --describe --topic topic.trade.receipts
bin/kafka-consumer-groups.sh --bootstrap-server localhost:9092 --describe --group topic.group.trade
bin/kafka-consumer-groups.sh --bootstrap-server localhost:9092 --describe --group topic.group.trade --members --verbose
```

| 症状 | 先看什么 | 如何处理 |
|---|---|---|
| 所有分区 lag 同时上涨 | 入流量、数据库慢 SQL、连接池、外部请求 P99、消费错误率 | 先恢复下游，限流保护，确认有空闲分区和数据库余量再扩消费者 |
| 只有一个分区上涨 | 热 Key、卡住的 offset、毒消息、分区 Leader 所在磁盘 | 定位单条失败或倾斜。按顺序要求隔离坏消息、优化 Key 或拆分业务 |
| 反复再均衡、提交失败 | 成员变化、GC、两次 poll 时间差、每批耗时、容器重启 | 缩小批量、给外部调用设超时，确认分区移交后旧线程已停止 |
| 发送超时、ISR 收缩 | Producer 错误、欠复制和离线分区、磁盘空间、网络和限额 | 恢复副本与链路，保留待发记录。避免为消除报错而降低可靠性 |
| lag 为零仍缺回单 | 源端清单、序列化失败、发送回调、Outbox、DLT、数据库影响行数 | 沿 tradeNo 和 eventId 逐段核对，修复后按缺失范围补发 |

常见组 lag 是日志末端与已提交位点之差，包含在途处理、批量提交等影响，压缩与事务也会产生位点间隙。还要监控**最老未处理事件年龄、端到端完成延迟、对账缺口和重复副作用**。回放优先新建隔离组输出到临时表，先核对差异，再限流补数据。若必须重置原组，先停组、保存各分区原位点、预览目标范围并确认外部副作用已隔离。


### 5. MQ 选型 · 先筛硬条件，再做同口径验证 {#selection}

#### 5.1 产品选择表

| 维度 | Kafka 常规消费组 | RabbitMQ 常规队列 / Quorum Queue | RocketMQ 5.x | Redis Streams |
|---|---|---|---|---|
| 基本模型 | 分区日志，组保存读到哪 | Exchange 按规则路由到队列，消费者逐条确认 | Topic、消息队列、消费组，支持多种消息类型 | Redis 中的流，组跟踪待确认条目 |
| 多方订阅与回放 | 新组可从保留区间独立读取 | 多个队列各收一份，常规队列已确认的消息无法原队列倒带。RabbitMQ Streams 另行评估 | 支持多组订阅、在有效保留范围内重置进度 | 多组独立，受裁剪和内存预算限制 |
| 延迟与重试 | 应用退避、重试 Topic 或调度器 | TTL + 死信交换机可做固定档位，混合 TTL 注意队头阻塞 | 提供定时消息、消费重试和死信，确认具体版本与消息类型限制 | 需自行调度，处理 pending 和超时认领 |
| 顺序 | 分区内追加有序，应用保证执行顺序 | 并发、重新投递会改变完成顺序，可用单活消费者和串行处理 | FIFO 按消息组约束，需遵守生产与消费顺序条件 | 有序 ID，并行消费者仍可能乱序完成 |
| 可靠性重点 | 副本、ISR、发送确认、提交位点、Kafka 事务 | Publisher Confirm、不可路由返回、持久化、队列复制、消费 ACK | 部署复制策略、发送结果、事务半消息与回查 | 持久化、异步复制、故障切换、裁剪、待确认记录回收 |
| 主要成本 | 磁盘留存、多组读取带宽、分区运维 | 队列数、积压、路由复制、死信治理 | 服务端运维、消息类型规划、事务回查与补偿 | 内存、持久化、故障恢复和自建治理 |
| 优先场景 | 日志、CDC、事件分发、流计算、重建索引 | 任务分发、复杂路由、有限档位的延迟重试 | 交易事件、定时任务、需要事务消息的系统 | 已有 Redis、规模受控且可恢复的短期任务 |

**三种容易混淆的语义**

- RabbitMQ 的 Publisher Confirm 只回答发布侧确认问题。消息能否路由到目标队列还要检查绑定和 mandatory 返回，消费是否成功由消费 ACK 表达。
- RocketMQ 事务消息先写半消息，生产端执行本地事务，再提交或回滚消息。结果未知时 Broker 向生产端回查本地事务状态。回查要有可查询的持久化结果，下游仍要幂等。不同消息类型的能力不可默认任意叠加。
- Redis Streams 的 `XACK` 移除组内待确认记录，流条目按保留策略管理。它与 Redis Pub/Sub 的在线广播语义不同。要明确崩溃消费者的 pending 由谁通过 `XAUTOCLAIM` 等手段接管。

#### 5.2 如何做出可复核的决定

1. **划定必须满足的条件。** 是否要独立回放 7 天？是否必须指定时间投递？是按订单、账户还是全局保序？能接受多长故障中断和多少数据损失？若只有一个本地消费者且流量很小，数据库任务表也可参与评估。
2. **固定试验条件。** 相同硬件预算、消息大小分布、峰值持续时间、复制和确认等级、消费者工作量。记录端到端 P99、持续成功吞吐、最老事件年龄、重复业务写入数、磁盘和网络成本。用真实热点比例，避免只测空消费者。
3. **演练故障。** 关闭一个 Broker、暂停下游 10 分钟、在数据库提交后终止消费者、注入坏消息、让新组回放历史。记录已确认事件缺失数、重复副作用、恢复时长及对在线请求 P99 的影响。实验室的单节点测试只覆盖其中部分语义。
4. **先淘汰不达标者，再比较成本。** 例如要求不重复扣款、5 分钟追平、有可审计的失败清单，任一不满足都需要补设计。达标后比较每月资源费、开发与值班投入、升级迁移成本、团队经验。已有 MQ 能满足需求时，引入第二套产品需要给出明确的收益。

#### 5.3 回到这个支付项目

| 代码线索 | 建议与理由 |
|---|---|
| 网关日志发送 | 日志检索、分析和风控若有独立进度，可继续用 Kafka。普通观测日志可按预算采样，审计日志需要单独的留存和丢失告警 |
| 招行回单 | 保留 Kafka，先检查序列化、发送确认、交易号分区、失败确认和幂等。只有单一写库需求时，可靠任务表也能实现，不必为回单单独搭建集群 |
| 通道 10 秒、30 秒重试 | 既有 RabbitMQ 已有相应任务入口。先验证到期延迟、重试上限、死信和查单幂等，再决定是否值得迁移 |
| 交易结果与余额扣减 | 这里也有 finally 中 basicAck 的写法。先审计失败是否已有持久补偿、扣款唯一流水与渠道查证能力，再调整重试行为，避免重复扣款 |

**推荐顺序** · 先用源端清单与交易库核对缺失回单，排查两端序列化和异常确认。再验证幂等和失败恢复，之后才放开自动重试。最后按实测容量与保留需求评估分区和产品调整。

### 6. 官方资料

- [Kafka 设计与交付语义](https://kafka.apache.org/39/documentation/#design) · [Producer 配置](https://kafka.apache.org/39/documentation/#producerconfigs) · [Consumer 配置](https://kafka.apache.org/39/documentation/#consumerconfigs)
- [Spring Kafka 异常处理](https://docs.spring.io/spring-kafka/reference/kafka/annotation-error-handling.html) · [测试支持](https://docs.spring.io/spring-kafka/reference/testing.html)
- [RabbitMQ 发布与消费确认](https://www.rabbitmq.com/docs/confirms) · [TTL](https://www.rabbitmq.com/docs/ttl) · [Streams](https://www.rabbitmq.com/docs/streams)
- [RocketMQ 事务消息](https://rocketmq.apache.org/docs/featureBehavior/04transactionmessage/) · [定时消息](https://rocketmq.apache.org/docs/featureBehavior/02delaymessage/)
- [Redis Streams](https://redis.io/docs/latest/develop/data-types/streams/)

---

## 支付回单 Kafka 实验 {#kafka-lab}

[返回 Kafka 实战与 MQ 选型](#kafka-guide) · [打开 ReceiptKafkaTest](#kafka-source)

用 JDK 17 和 Maven 3.9 在本目录执行 `mvn test`。也可在仓库根目录执行下面的命令。首次运行需要能解析 Maven Central 中的依赖。

```powershell
mvn -f examples/kafka-receipt-lab/pom.xml test
```

若本机同时缓存了 central 与 nexus-aliyun 的依赖，默认镜像导致离线解析失败，可在仓库根目录用实验专属的离线配置重跑。它只查已有缓存，不改全局设置。

```powershell
mvn -o -gs examples/kafka-receipt-lab/offline.xml -s examples/kafka-receipt-lab/offline.xml -f examples/kafka-receipt-lab/pom.xml test
```

测试会在本机临时启动一个 KRaft Broker，创建 3 分区的 `lab.receipts`，使用 H2 内存库。无需 Docker 或项目数据库。Spring Kafka Test 负责启动 Broker，收发使用 Kafka Java 客户端，测试退出后关闭。只使用虚构交易 T100。

### 看懂输出

`publish` 用相同 Key 依次发送 `evt2,2`、`evt2,2`、`evt1,1`。逗号前是事件 ID，后面是完整回单快照版本。前两条代表应用主动重发，最后一条模拟旧版本晚到。即使开启幂等 Producer，也会产生 3 条独立记录。

| 查看哪个组 | 应当看到什么 | 说明 |
|---|---|---|
| `unsafe` 和 `audit` | unsafe 读 0，未写库就提交，重启读 1。audit 仍从 0 开始 | 跳过的是 offset 0，示例中 offset 1 恰好是同一业务事件的另一条记录。若没有补发，该组将错过这次更新 |
| `rollback` | 注入异常后 `inbox=0 version=0 writes=0`，重启再读 0，写入一次 | 去重标记和业务写入一起回滚 |
| `trade` | 依次读 0、0、1、2，最终 `inbox=2 version=2 writes=1`，已提交位点为 3 | 第一次写库后未提交位点。重读和主动重发由唯一键拦截，旧快照由版本条件拦截 |

三个测试相互独立，输出顺序可变。`max.poll.records=1` 便于观察进度。实验用关闭自动提交后重建消费者来模拟崩溃窗口，采用预置交易、同一事件 ID 对应固定内容的简化假设。未测试多副本切换、线上 Spring 容器错误处理或外部扣款。正式应用需要区分旧版本、交易不存在和数据冲突，详见主文档。

## ReceiptKafkaTest.java {#kafka-source}

```java
package cn.demo;

import org.apache.kafka.clients.consumer.ConsumerRecord;
import org.apache.kafka.clients.consumer.KafkaConsumer;
import org.apache.kafka.clients.consumer.OffsetAndMetadata;
import org.apache.kafka.clients.producer.KafkaProducer;
import org.apache.kafka.clients.producer.ProducerRecord;
import org.apache.kafka.common.TopicPartition;
import org.apache.kafka.common.serialization.StringDeserializer;
import org.apache.kafka.common.serialization.StringSerializer;
import org.junit.jupiter.api.*;
import org.springframework.kafka.test.EmbeddedKafkaKraftBroker;

import java.sql.*;
import java.time.Duration;
import java.util.List;
import java.util.Map;
import java.util.concurrent.TimeUnit;

import static org.junit.jupiter.api.Assertions.*;

class ReceiptKafkaTest {
    private static final String TOPIC = "lab.receipts";
    private static final EmbeddedKafkaKraftBroker BROKER = new EmbeddedKafkaKraftBroker(1, 3, TOPIC);
    private static TopicPartition partition;

    @BeforeAll
    static void publish() throws Exception {
        BROKER.brokerProperty("group.initial.rebalance.delay.ms", "0");
        BROKER.afterPropertiesSet();
        try (var producer = new KafkaProducer<String, String>(Map.of(
                "bootstrap.servers", BROKER.getBrokersAsString(),
                "enable.idempotence", true, "acks", "all"), new StringSerializer(), new StringSerializer())) {
            // 同一交易的两次主动发送，随后到达一个旧版本。载荷为 eventId,version。
            for (String value : List.of("evt2,2", "evt2,2", "evt1,1")) {
                var meta = producer.send(new ProducerRecord<>(TOPIC, "T100", value)).get(20, TimeUnit.SECONDS);
                if (partition == null) partition = new TopicPartition(TOPIC, meta.partition());
                assertEquals(partition.partition(), meta.partition());
                System.out.printf("key=T100 value=%s partition=%d offset=%d%n", value, meta.partition(), meta.offset());
            }
        }
    }

    @AfterAll
    static void stop() {
        BROKER.destroy();
    }

    private static KafkaConsumer<String, String> join(String group) {
        var consumer = new KafkaConsumer<String, String>(Map.of(
                "bootstrap.servers", BROKER.getBrokersAsString(), "group.id", group,
                "auto.offset.reset", "earliest", "enable.auto.commit", false, "max.poll.records", 1),
                new StringDeserializer(), new StringDeserializer());
        consumer.subscribe(List.of(TOPIC));
        return consumer;
    }

    private static ConsumerRecord<String, String> next(KafkaConsumer<String, String> consumer) {
        long start = System.nanoTime();
        while (System.nanoTime() - start < Duration.ofSeconds(20).toNanos()) {
            var records = consumer.poll(Duration.ofMillis(300));
            if (!records.isEmpty()) {
                var record = records.iterator().next();
                System.out.printf("group=%s partition=%d offset=%d value=%s%n",
                        consumer.groupMetadata().groupId(), record.partition(), record.offset(), record.value());
                return record;
            }
        }
        throw new AssertionError("Timed out waiting for receipt");
    }

    private static void commit(KafkaConsumer<String, String> consumer, ConsumerRecord<String, String> record) {
        var tp = new TopicPartition(record.topic(), record.partition());
        consumer.commitSync(Map.of(tp, new OffsetAndMetadata(record.offset() + 1)));
    }

    @Test
    void commitDespiteFailureSkipsRecordButNewGroupCanReplay() {
        try (var c = join("unsafe")) {
            var record = next(c);
            assertEquals(0, record.offset());
            // 反例：业务没有落库，仍然提交。
            commit(c, record);
        }
        try (var restarted = join("unsafe"); var audit = join("audit")) {
            assertEquals(1, next(restarted).offset());
            assertEquals(0, next(audit).offset());
        }
    }

    @Test
    void rollbackThenRedeliver() throws SQLException {
        try (var db = openDatabase()) {
            try (var c = join("rollback")) {
                var record = next(c);
                assertEquals(0, record.offset());
                assertThrows(SQLException.class, () -> apply(db, record, true));
                assertState(db, 0, 0, 0);
            }
            try (var restarted = join("rollback")) {
                var retry = next(restarted);
                assertEquals(0, retry.offset());
                apply(db, retry, false);
                commit(restarted, retry);
                assertState(db, 1, 2, 1);
            }
        }
    }

    @Test
    void afterDbCommitReplayDuplicateAndStaleVersionAreHarmless() throws SQLException {
        try (var db = openDatabase()) {
            try (var c = join("trade")) {
                apply(db, next(c), false);
                assertState(db, 1, 2, 1);
                // 模拟 DB 已提交、位点还没提交的进程退出。
            }
            try (var restarted = join("trade")) {
                for (long offset = 0; offset < 3; offset++) {
                    var record = next(restarted);
                    assertEquals(offset, record.offset());
                    apply(db, record, false);
                    commit(restarted, record);
                    assertState(db, offset == 2 ? 2 : 1, 2, 1);
                }
            }
            try (var restarted = join("trade")) {
                assertEquals(3, restarted.committed(java.util.Set.of(partition)).get(partition).offset());
            }
        }
    }

    private static Connection openDatabase() throws SQLException {
        var db = DriverManager.getConnection("jdbc:h2:mem:");
        try (var s = db.createStatement()) {
            s.execute("CREATE TABLE inbox(event_id VARCHAR PRIMARY KEY)");
            s.execute("CREATE TABLE trade(trade_no VARCHAR PRIMARY KEY, receipt_version INT, writes INT)");
            s.execute("INSERT INTO trade VALUES ('T100', 0, 0)");
        }
        db.setAutoCommit(false);
        return db;
    }

    // 实验仅处理预置交易，事件是完整快照。每个消费业务使用独立的 inbox。
    private static void apply(Connection db, ConsumerRecord<String, String> record, boolean fail) throws SQLException {
        var fields = record.value().split(",");
        try (var insert = db.prepareStatement("INSERT INTO inbox VALUES (?)");
             var update = db.prepareStatement("UPDATE trade SET receipt_version=?, writes=writes+1 "
                     + "WHERE trade_no=? AND receipt_version<?")) {
            insert.setString(1, fields[0]);
            try {
                insert.executeUpdate();
            } catch (SQLException ex) {
                if (!"23505".equals(ex.getSQLState())) throw ex; // H2 的唯一键冲突
                db.rollback();
                return;
            }
            int version = Integer.parseInt(fields[1]);
            update.setInt(1, version);
            update.setString(2, record.key());
            update.setInt(3, version);
            update.executeUpdate();
            if (fail) throw new SQLException("Injected failure before commit");
            db.commit();
        } catch (SQLException | RuntimeException ex) {
            db.rollback();
            throw ex;
        }
    }

    private static void assertState(Connection db, int ids, int version, int writes) throws SQLException {
        try (var s = db.createStatement();
             var rs = s.executeQuery("SELECT (SELECT COUNT(*) FROM inbox), receipt_version, writes FROM trade")) {
            assertTrue(rs.next());
            assertEquals(ids, rs.getInt(1));
            assertEquals(version, rs.getInt(2));
            assertEquals(writes, rs.getInt(3));
            System.out.printf("DB inbox=%d version=%d writes=%d%n", ids, version, writes);
        }
    }
}
```
