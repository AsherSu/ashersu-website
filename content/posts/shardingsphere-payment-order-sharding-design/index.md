---
title: "千万级支付订单分库分表：ShardingSphere 路由与扩容设计"
date: 2025-09-27T10:22:00+08:00
description: "从访问模式出发设计订单分片键、绑定表、路由位、查询治理和不停机扩容方案。"
categories:
  - 数据库
tags:
  - ShardingSphere
  - 分库分表
  - MySQL
  - 数据路由
  - 支付系统
draft: false
toc: true
---

## 1. 简历要点

> 使用 ShardingSphere 对千万级订单表进行分库分表，根据业务特点设计分片键和路由规则，减少全库路由及跨库查询，提升订单写入和查询性能。

分库分表的难点不在配置表达式，而在于让高频访问模式都能携带分片键，并为无法携带分片键的后台检索设计独立索引或搜索读模型。

## 2. 官方能力与限制

ShardingSphere 提供标准、复合、Hint 等分片算法，以及绑定表、广播表和分布式主键。官方文档：

- 分片核心概念：<https://shardingsphere.apache.org/document/current/en/features/sharding/concept/>
- 分片算法：<https://shardingsphere.apache.org/document/5.3.0/en/user-manual/common-config/builtin-algorithm/sharding/>
- 主键生成：<https://shardingsphere.apache.org/document/5.5.1/en/user-manual/common-config/builtin-algorithm/keygen/>

没有分片条件的 SQL 会路由到多个实际表；未正确配置绑定关系的跨逻辑表关联可能形成笛卡尔路由。因此，分片设计必须从查询清单开始。

## 3. 访问模式盘点

| 场景 | 条件 | 频率 | 一致性要求 |
| --- | --- | --- | --- |
| 商户创建订单 | `tenant_id + merchant_order_no` | 高 | 强 |
| 按平台订单号查询 | `pay_order_no` | 高 | 强 |
| 支付回调更新 | `pay_order_no` | 高 | 强 |
| 商户时间范围分页 | `tenant_id + created_at` | 高 | 秒级 |
| 渠道订单号查询 | `channel_code + channel_order_no` | 中 | 强 |
| 运营多条件检索 | 状态、姓名、时间、通道等 | 中 | 秒级最终一致 |
| 日终统计 | 日期、租户、状态 | 批量 | 可离线 |

若绝大多数在线请求都带租户，`tenant_id` 是数据库分片候选；若回调只携带平台订单号，则订单号必须能直接计算路由，或有可靠的路由索引。

## 4. 推荐方案：路由位嵌入订单号

假设 4 库、每库 16 表：

```text
db_index    = route_value % 4
table_index = (route_value / 4) % 16
```

`route_value` 可由订单号中的 worker/route bits 提取，或由租户 ID 哈希得到。为同时支持租户查询和订单号查询，可让订单号生成时使用租户路由位：

```text
pay_order_no = 时间前缀 + snowflakeId
snowflake worker bits 中包含 tenant_route
```

这样：

- 创建订单时按 `tenant_id` 算出路由并生成带相同路由位的订单号。
- 商户查询按 `tenant_id` 路由。
- 回调按订单号解析路由。

若无法改变订单号结构，可维护 `order_route_index`：

```sql
CREATE TABLE order_route_index (
    pay_order_no VARCHAR(32) NOT NULL,
    db_index     TINYINT     NOT NULL,
    table_index  TINYINT     NOT NULL,
    PRIMARY KEY (pay_order_no)
);
```

但该表本身会成为高可用和容量重点，且写订单时需保证路由索引与订单一致。优先选择可计算路由。

## 5. 逻辑表设计

同一订单聚合内经常联查的数据使用相同分片键：

```text
pay_order
pay_attempt
trade_flow
refund_order
```

实际表：

```text
pay_db_0.pay_order_00 ... pay_order_15
pay_db_1.pay_order_00 ... pay_order_15
pay_db_2.pay_order_00 ... pay_order_15
pay_db_3.pay_order_00 ... pay_order_15
```

绑定表要求相关表使用一致的分片规则，关联 SQL 必须带分片键：

```sql
SELECT o.pay_order_no, a.attempt_no, a.channel_code
FROM pay_order o
JOIN pay_attempt a
  ON o.tenant_id = a.tenant_id
 AND o.pay_order_no = a.pay_order_no
WHERE o.tenant_id = :tenantId
  AND o.pay_order_no = :payOrderNo;
```

小而低频变化的字典表，如支付方式字典，可以配置广播表。高频更新或体量持续增长的商户配置不应随意广播到所有库。

## 6. ShardingSphere-JDBC 配置示例

以下示例展示思路，属性名需按项目实际 ShardingSphere 版本核对：

```yaml
spring:
  shardingsphere:
    datasource:
      names: pay0,pay1,pay2,pay3
    rules:
      sharding:
        tables:
          pay_order:
            actual-data-nodes: pay$->{0..3}.pay_order_$->{0..15}
            database-strategy:
              standard:
                sharding-column: route_key
                sharding-algorithm-name: pay-db-inline
            table-strategy:
              standard:
                sharding-column: route_key
                sharding-algorithm-name: pay-table-inline
            key-generate-strategy:
              column: id
              key-generator-name: snowflake
          pay_attempt:
            actual-data-nodes: pay$->{0..3}.pay_attempt_$->{0..15}
            database-strategy:
              standard:
                sharding-column: route_key
                sharding-algorithm-name: pay-db-inline
            table-strategy:
              standard:
                sharding-column: route_key
                sharding-algorithm-name: pay-table-inline
        binding-tables:
          - pay_order,pay_attempt
        sharding-algorithms:
          pay-db-inline:
            type: INLINE
            props:
              algorithm-expression: pay$->{route_key % 4}
          pay-table-inline:
            type: INLINE
            props:
              algorithm-expression: pay_order_$->{(route_key / 4) % 16}
        key-generators:
          snowflake:
            type: SNOWFLAKE
```

实际项目中不同逻辑表的表名表达式不同，通常需要为每张表配置各自的表算法，或实现自定义算法统一返回实际表名。

## 7. 分片键选择

好的分片键应满足：

- 写入均匀，避免热点库表。
- 高频查询天然携带。
- 创建后不改变。
- 基数足够高。
- 能支持订单聚合内多表同路由。

不推荐直接使用：

- `status`：基数低且会变化。
- `created_at` 单独按月分片：近期写热点明显，按订单号查询需要额外路由。
- `channel_code`：通道流量严重不均。
- 手机号或身份证号：敏感、可能变更，且部分场景不存在。

实践中常用 `tenant_id` 哈希、用户 ID 哈希或订单号可解析路由位。时间可以作为表内索引和归档维度，而不一定是唯一分片维度。

## 8. 唯一约束问题

MySQL 唯一索引只能约束单个实际表。以下业务唯一键如果不含分片键，不能天然实现全局唯一：

```text
merchant_order_no
channel_order_no
request_no
```

解决方式：

1. 唯一键中包含租户或路由键，例如 `tenant_id + merchant_order_no`，并保证同租户同路由。
2. 让全局唯一 ID 在写入前生成。
3. 对渠道订单号建立独立路由索引，或把它同步到 Elasticsearch 仅用于检索，再回源校验。
4. 入口幂等表与主订单使用相同路由键，利用分片内唯一约束。

不能先全库查询“不存在”再插入，这既慢又存在并发竞态。

## 9. 查询治理

DAO 接口显式要求路由上下文：

```java
public interface PayOrderRepository {
    Optional<PayOrder> findByOrderNo(long routeKey, String orderNo);

    Optional<PayOrder> findByMerchantOrderNo(
            long routeKey, String merchantOrderNo);

    Page<PayOrder> findMerchantOrders(
            long routeKey, OrderQuery query, PageCursor cursor);
}
```

不要提供容易被误用的 `findByOrderNo(String orderNo)`，除非实现内部能从订单号解析路由。可通过 SQL 审计拦截无分片键查询，并对全路由 SQL 告警。

后台复杂查询由 Elasticsearch 承担：

1. ES 返回订单号和路由键。
2. 对强一致详情请求按路由回源 MySQL。
3. 列表允许展示 ES 读模型，并标注同步延迟指标。

## 10. 分页与排序

跨分片 `ORDER BY created_at DESC LIMIT 100000, 20` 会在多个分片取数并归并，成本很高。建议：

- 商户列表必须携带 `tenant_id`，只落一个库表或有限分片。
- 使用 `(created_at, id)` 游标分页。
- 运营全局列表走 Elasticsearch。
- 大批量导出做异步任务，按分片并行生成文件。

游标条件：

```sql
WHERE tenant_id = :tenantId
  AND (created_at < :lastCreatedAt
       OR (created_at = :lastCreatedAt AND id < :lastId))
ORDER BY created_at DESC, id DESC
LIMIT :pageSize;
```

索引：

```sql
KEY idx_tenant_created_id (tenant_id, created_at, id)
```

## 11. 容量规划

假设：

- 当前 1,000 万订单。
- 日增 50 万。
- 保留在线数据 2 年。
- 单行及索引平均 2KB。

两年新增约 3.65 亿行，仅数据和索引粗略约 730GB，实际还需考虑副本、Binlog、临时空间和增长冗余。容量规划应决定：

- 初始库表数量。
- 单表目标行数和大小。
- 读写副本与备份空间。
- 热数据在线期限。
- 历史归档或冷存储策略。

不要为了“千万级”机械拆出数百张表。表数过多会增加 DDL、监控、备份和扩容复杂度。

## 12. 扩容与迁移

推荐一致性哈希或虚拟桶思想：业务先映射到固定数量逻辑桶，再将桶映射到物理库。扩容时只迁移部分桶。

迁移流程：

1. 创建新库表并完成结构校验。
2. 建立存量数据迁移任务，按主键游标复制。
3. 通过 Binlog/CDC 同步增量。
4. 校验行数、金额汇总和抽样明细。
5. 灰度切换部分桶的读路由。
6. 切换写路由并观察。
7. 保留旧数据只读一段时间，再下线。

双写方案必须处理部分成功，复杂度高。能使用 CDC 和可回滚路由切换时，不要轻易在业务代码中长期双写。

## 13. 验证指标

- 单路由 SQL 比例。
- 全库/全表路由 SQL 数量。
- 各分片行数、QPS、磁盘和慢查询倾斜。
- 核心查询 P95/P99。
- 单表写入锁等待和索引维护成本。
- ES 查询后回源失败比例。
- 数据迁移校验差异。

## 14. 面试追问

**为什么按租户分片？**  
商户订单列表和幂等校验都天然携带租户，能让高频请求单路由；同时需通过哈希或虚拟桶处理大租户热点。

**只拿订单号如何路由？**  
订单号中嵌入可解析路由位，或先查全局路由索引。前者链路更短，后者更灵活但引入额外一致性和可用性问题。

**为什么复杂检索放 ES？**  
关系库分片适合携带分片键的确定性查询；多条件、模糊、跨租户检索会产生广播和归并，ES 更适合作为最终一致的搜索读模型。

**分库分表后事务怎么办？**  
订单聚合内相关表绑定并同路由，使核心写事务留在单库；跨聚合流程通过可靠事件和补偿实现。

