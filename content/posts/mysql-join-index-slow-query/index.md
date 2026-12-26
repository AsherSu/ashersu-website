---
title: "MySQL 索引与慢查询优化、JOIN 执行过程和 SQL 关键字运行原理"
date: 2026-12-13T21:50:00+08:00
description: "索引设计与慢查询排查、多表 JOIN 执行过程、MySQL 8.0.36 关键字与运行原理。"
categories:
  - 数据库
tags:
  - MySQL
  - 索引
  - 慢查询
  - SQL
draft: false
---

## 索引与慢查询优化

我结合你当前的 **Java + MyBatis + MySQL 支付项目**，整理了一份约 1.6 万字符的完整优化手册，涵盖索引原理、索引失效、慢查询排查、SQL 改写、锁竞争、数据库架构优化以及项目实战。

**[点击查看完整《MySQL 索引与慢查询优化手册》](#mysql-index)**

下面按照面试和实际开发两种需求，系统梳理核心知识。

### 一、索引优化的全部主要场景

#### 1. 索引分类

| 索引类型 | 特点 | 使用场景 |
|---|---|---|
| 主键索引 | 唯一、非空、InnoDB 聚簇索引 | 根据 ID 查询 |
| 唯一索引 | 保证数据唯一性 | 订单号、支付流水号 |
| 普通索引 | 允许重复 | 用户ID、商户ID |
| 联合索引 | 多个字段组合 | 多条件查询 |
| 覆盖索引 | 索引包含查询所需字段 | 减少回表 |
| 前缀索引 | 只索引字符串前部分 | 长字符串 |
| 全文索引 | 基于分词检索 | 文章、商品描述 |
| 函数索引 | 对表达式建立索引 | 固定表达式查询 |
| 降序索引 | 支持指定排序方向 | 多字段混合排序 |
| 空间索引 | 空间数据检索 | 地理位置查询 |

其中，覆盖索引描述的是索引与查询的覆盖关系。

#### 2. 索引设计的基本原则

- 经常出现在 `WHERE` 中的字段。
- 经常出现在 `JOIN ON` 中的关联字段。
- 经常参与 `ORDER BY` 的字段。
- 经常参与 `GROUP BY` 的字段。
- 优先考虑能够有效缩小查询范围的字段。
- 多条件查询优先评估联合索引。
- 高频查询尽量利用覆盖索引。
- 主键尽量短、稳定、有序。
- 避免重复索引和冗余索引。
- 避免给频繁修改的字段建立过多索引。
- 考虑索引对 INSERT、UPDATE、DELETE 的影响。

---

### 二、索引失效的各种情况

假设存在联合索引。

```sql
CREATE INDEX idx_abc ON user_info(a, b, c);
```

#### 1. 最左前缀原则

| 查询条件 | 通常用于索引定位的字段 |
|---|---|
| `a = 1` | a |
| `a = 1 AND b = 2` | a、b |
| `a = 1 AND b = 2 AND c = 3` | a、b、c |
| `b = 2 AND a = 1` | a、b |
| `a = 1 AND c = 3` | a |
| `b = 2 AND c = 3` | 通常无法连续前缀定位 |
| `a = 1 AND b > 2 AND c = 3` | 通常为 a、b |
| `a = 1 AND b IN (2,3) AND c = 4` | 可能使用 a、b、c |

注意以下三个容易被面试追问的细节。

- WHERE 条件的书写顺序通常不影响联合索引使用。
- 范围查询后面的字段仍可能用于索引条件下推和覆盖查询。
- MySQL 8.0 部分场景支持索引跳跃扫描。

#### 2. 常见索引失效或效率下降情况

| 序号 | 场景 | 示例 | 优化方式 |
|---|---|---|---|
| 1 | 不符合最左前缀 | `b=2` | 调整联合索引 |
| 2 | 索引列使用函数 | `DATE(create_time)` | 改为时间范围 |
| 3 | 索引列参与计算 | `age+1=20` | `age=19` |
| 4 | 隐式类型转换 | `phone=13800138000` | 使用匹配的字符串类型 |
| 5 | 左模糊匹配 | `LIKE '%abc'` | 反转字段或专用搜索 |
| 6 | 全模糊匹配 | `LIKE '%abc%'` | 全文检索或搜索引擎 |
| 7 | OR 条件 | `a=1 OR b=2` | 补充索引或改写查询 |
| 8 | 不等于查询 | `status != 1` | 根据数据分布优化 |
| 9 | NULL 判断 | `IS NOT NULL` | 根据匹配比例判断 |
| 10 | 范围查询 | `a>1 AND b=2` | 调整索引列顺序 |
| 11 | IN 集合过大 | `IN (大量ID)` | 分批或临时表关联 |
| 12 | NOT IN | `NOT IN (...)` | 评估 NOT EXISTS |
| 13 | 字符集不同 | JOIN 字段编码不同 | 统一字段定义 |
| 14 | 排序规则不同 | 字符串关联比较 | 统一 Collation |
| 15 | 数据区分度低 | 大量相同状态 | 联合索引 |
| 16 | 返回数据过多 | 查询全表大部分数据 | 缩小查询范围 |
| 17 | 回表成本过高 | `SELECT *` | 覆盖索引 |
| 18 | 统计信息不准确 | 优化器选错索引 | 更新统计信息 |
| 19 | 排序顺序不匹配 | 混合 ASC、DESC | 调整索引方向 |
| 20 | 使用复杂表达式 | `IFNULL`、`CAST` | 改写或生成列索引 |
| 21 | 字符串集合查询 | `FIND_IN_SET` | 拆分关联表 |
| 22 | 多个单列索引 | 多条件组合过滤 | 评估联合索引 |

**重要面试纠错**

`!=`、`IS NULL`、`IS NOT NULL`、`OR`、`IN` 都有可能使用索引。最终由查询条件、数据分布和优化器成本决定。

---

### 三、联合索引应该怎么设计

这是实际工作中最重要的部分。

假设订单表有以下字段。

```sql
id
company_id
user_id
order_no
status
amount
create_time
```

#### 场景一：多个等值查询

```sql
SELECT *
FROM orders
WHERE company_id = 100
AND status = 1;
```

候选索引。

```sql
CREATE INDEX idx_company_status
ON orders(company_id, status);
```

#### 场景二：等值查询加范围查询

```sql
SELECT *
FROM orders
WHERE company_id = 100
AND status = 1
AND create_time >= '2026-01-01';
```

候选索引。

```sql
CREATE INDEX idx_company_status_time
ON orders(company_id, status, create_time);
```

#### 场景三：等值查询加排序分页

```sql
SELECT id, create_time
FROM orders
WHERE company_id = 100
AND status = 1
ORDER BY create_time DESC, id DESC
LIMIT 20;
```

候选索引。

```sql
CREATE INDEX idx_company_status_time_id
ON orders(company_id, status, create_time, id);
```

可以同时兼顾以下需求。

- 条件过滤
- 有序读取
- 减少额外排序
- 覆盖查询
- 提前结束扫描

如果 `id` 已经是 InnoDB 主键，需要先检查现有二级索引是否已经具备相同能力。

#### 场景四：动态查询条件

```sql
WHERE company_id = ?
AND status = ?
AND create_time >= ?
```

如果 `status` 是可选条件，则需要考虑两种查询。

| 查询场景 | 候选索引 |
|---|---|
| 经常传入 status | `(company_id,status,create_time)` |
| 经常不传 status | `(company_id,create_time)` |
| 经常按金额过滤 | `(company_id,amount)` |
| 经常按订单号查询 | `(company_id,order_no)` |

不能把所有查询字段全部放到一个联合索引中，应该根据实际 SQL 的调用频率设计。

---

### 四、慢查询优化的完整流程

```text
发现接口响应慢
       ↓
定位具体耗时环节
       ↓
获取慢SQL和真实参数
       ↓
查看表结构、索引、数据量
       ↓
EXPLAIN 分析执行计划
       ↓
判断性能瓶颈
       ↓
┌────────────────────────┐
│ 全表扫描 → 优化索引     │
│ 扫描过多 → 优化过滤条件 │
│ 回表过多 → 覆盖索引     │
│ 排序过慢 → 优化排序索引 │
│ 关联过多 → 优化JOIN     │
│ 锁等待   → 优化事务     │
│ 数据过大 → 归档或拆分   │
└────────────────────────┘
       ↓
对比优化前后性能
       ↓
上线监控及回归验证
```

#### 1. 查看慢查询配置

```sql
SHOW VARIABLES LIKE 'slow_query_log';

SHOW VARIABLES LIKE 'long_query_time';

SHOW VARIABLES LIKE 'slow_query_log_file';
```

#### 2. 查看表结构和索引

```sql
SHOW CREATE TABLE orders;

SHOW INDEX FROM orders;
```

#### 3. 查看执行计划

```sql
EXPLAIN
SELECT *
FROM orders
WHERE company_id = 100
AND status = 1;
```

MySQL 8.0.18 及以上还可以使用：

```sql
EXPLAIN ANALYZE
SELECT *
FROM orders
WHERE company_id = 100
AND status = 1;
```

`EXPLAIN ANALYZE` 会实际执行查询，需要控制执行环境和查询负载。

---

### 五、EXPLAIN 执行计划详解

#### 1. 核心字段

| 字段 | 含义 | 关注点 |
|---|---|---|
| id | 查询块标识 | 子查询结构 |
| select_type | 查询类型 | 是否存在复杂子查询 |
| table | 访问表 | 关联顺序 |
| type | 访问方式 | 是否大范围扫描 |
| possible_keys | 候选索引 | 是否存在可用索引 |
| key | 实际使用索引 | 是否符合预期 |
| key_len | 使用的索引键长度 | 联合索引使用情况 |
| ref | 索引比较对象 | 常量或关联字段 |
| rows | 预计扫描行数 | 是否过大 |
| filtered | 预计过滤通过率 | 过滤效率 |
| Extra | 额外执行信息 | 排序、临时表、覆盖索引 |

#### 2. type 访问类型

常见访问方式可以按照下面的顺序理解。

```text
system
  ↓
const
  ↓
eq_ref
  ↓
ref
  ↓
range
  ↓
index
  ↓
ALL
```

| 类型 | 含义 |
|---|---|
| system | 表中只有一行 |
| const | 主键或唯一索引等值查询 |
| eq_ref | 关联时通过唯一索引匹配至多一行 |
| ref | 普通索引等值查询 |
| range | 索引范围扫描 |
| index | 全索引扫描 |
| ALL | 全表扫描 |

这个顺序是经验参考，实际性能还取决于扫描行数、回表成本和执行次数。

#### 3. Extra 重点分析

| Extra | 含义 | 优化方向 |
|---|---|---|
| Using index | 覆盖索引 | 通常较好 |
| Using where | 需要条件过滤 | 检查过滤效率 |
| Using index condition | 索引条件下推 | 减少回表 |
| Using filesort | 额外排序 | 优化排序或缩小输入 |
| Using temporary | 使用临时表 | 优化分组、去重 |
| Using join buffer | 使用连接缓冲 | 检查关联执行方式 |
| Using index for group-by | 利用索引分组 | 检查实际读取量 |

`Using filesort` 不一定发生磁盘排序，`Using temporary` 也不一定使用磁盘临时表。

---

### 六、慢查询优化的各种业务场景

| 序号 | 慢查询场景 | 优化方案 |
|---|---|---|
| 1 | 全表扫描 | 建立合适索引 |
| 2 | 已有索引仍然慢 | 检查扫描行数、回表次数 |
| 3 | SELECT * | 指定必要字段 |
| 4 | 深分页 | 游标分页、延迟关联 |
| 5 | COUNT 慢 | 优化统计SQL、维护汇总表 |
| 6 | ORDER BY 慢 | 联合排序索引 |
| 7 | GROUP BY 慢 | 分组索引、预聚合 |
| 8 | DISTINCT 慢 | 减少重复数据来源 |
| 9 | JOIN 慢 | 关联字段索引、提前过滤 |
| 10 | 多表关联数据膨胀 | 先聚合再关联 |
| 11 | 子查询慢 | 比较 JOIN、EXISTS、物化 |
| 12 | IN 数据量过大 | 分批、临时表 |
| 13 | OR 查询慢 | 索引合并或 UNION 改写 |
| 14 | UNION 慢 | 满足语义时使用 UNION ALL |
| 15 | LIKE 模糊查询慢 | 前缀匹配、全文索引、搜索引擎 |
| 16 | 时间范围查询慢 | 时间索引、范围改写 |
| 17 | SUM 统计慢 | 汇总表、覆盖索引 |
| 18 | 大批量 INSERT 慢 | 批量插入、合理分批 |
| 19 | 大批量 UPDATE 慢 | 索引定位、分批更新 |
| 20 | 大批量 DELETE 慢 | 分批删除、历史归档 |
| 21 | N+1 查询 | 批量查询、内存组装 |
| 22 | 大事务 | 缩小事务范围 |
| 23 | 行锁等待 | 缩短持锁时间、精确定位 |
| 24 | 死锁 | 统一加锁顺序、有限重试 |
| 25 | 热点数据 | 限流、按业务键串行处理 |
| 26 | 数据倾斜 | 针对热点参数优化 |
| 27 | 统计信息失真 | 更新统计信息 |
| 28 | 数据库连接池耗尽 | 排查长事务、连接泄漏 |
| 29 | 磁盘 I/O 高 | 优化扫描、缓冲池、存储 |
| 30 | CPU 高 | 减少计算、排序及重复查询 |
| 31 | 大数据导出 | 分批查询、流式读取 |
| 32 | 高并发重复查询 | Redis 缓存、请求合并 |
| 33 | 读多写少 | 读写分离 |
| 34 | 历史数据过多 | 冷热分离、数据归档 |
| 35 | 单表容量达到瓶颈 | 分区、分库分表 |
| 36 | 实时报表影响交易 | 独立分析库、预聚合 |

---

### 七、最常见的 SQL 优化实战

#### 1. 时间函数优化

优化前：

```sql
SELECT *
FROM orders
WHERE DATE(create_time) = '2026-12-01';
```

优化后：

```sql
SELECT *
FROM orders
WHERE create_time >= '2026-12-01'
AND create_time < '2026-12-02';
```

避免对索引列逐行执行函数，同时解决时间精度问题。

#### 2. 深分页优化

优化前：

```sql
SELECT *
FROM orders
ORDER BY id DESC
LIMIT 1000000, 20;
```

需要跳过前面大量记录。

优化后，使用上一页最后一条记录的 ID。

```sql
SELECT *
FROM orders
WHERE id < 9000000
ORDER BY id DESC
LIMIT 20;
```

如果必须支持随机跳页，可以使用延迟关联。

```sql
SELECT o.*
FROM orders o
JOIN (
    SELECT id
    FROM orders
    ORDER BY id DESC
    LIMIT 1000000, 20
) t ON o.id = t.id
ORDER BY o.id DESC;
```

延迟关联可以减少宽行读取，但仍有跳过大量记录的成本。

#### 3. 覆盖索引优化

优化前：

```sql
SELECT *
FROM orders
WHERE company_id = 100;
```

优化后：

```sql
SELECT company_id, status, amount
FROM orders
WHERE company_id = 100;
```

候选索引。

```sql
CREATE INDEX idx_company_status_amount
ON orders(company_id, status, amount);
```

查询所需字段可以直接从索引中获取，减少回表。

#### 4. N+1 查询优化

优化前：

```java
List<Order> orders = orderMapper.selectList();

for (Order order : orders) {
    order.setUser(
        userMapper.selectById(order.getUserId())
    );
}
```

查询1000条订单可能产生1001次数据库访问。

优化后：

```java
List<Long> userIds = orders.stream()
    .map(Order::getUserId)
    .distinct()
    .collect(Collectors.toList());

List<User> users =
    userMapper.selectBatchIds(userIds);
```

再通过 Map 完成数据组装。大集合需要合理分批。

#### 5. 多表关联优化

```sql
SELECT o.id, p.amount
FROM orders o
JOIN payment p
    ON o.id = p.order_id
WHERE o.company_id = 100
AND p.status = 1;
```

可以评估以下索引组合。

```sql
-- 订单表
(company_id, id)

-- 支付表
(order_id, status)
```

重点检查关联前的过滤行数、内表访问次数和关联后的结果膨胀。

---

### 八、结合你当前支付项目的实际优化

我在你的项目中找到了几个典型案例。

#### 1. 会员交易时间查询

文件：BpotopMemberTradeMapper.xml 第131行

原有 SQL：

```sql
DATE_FORMAT(bmt.create_time,'%Y-%m-%d')
>= DATE_FORMAT(#{startTradeEndTime},'%Y-%m-%d')
```

建议改为：

```xml
<if test="startTradeEndTime != null">
    AND bmt.create_time >= DATE(#{startTradeEndTime})
</if>

<if test="endTradeEndTime != null">
    AND bmt.create_time &lt;
    DATE_ADD(DATE(#{endTradeEndTime}), INTERVAL 1 DAY)
</if>
```

这样能够保留按自然日筛选的逻辑，并让普通时间索引有机会进行范围定位。

#### 2. 交易流水号模糊查询

文件：BpotopMemberTradeMapper.xml 第104行附近

原有写法：

```sql
AND bmt.trade_no LIKE '%${tradeNo}%'
```

如果业务允许完整流水号查询，建议使用：

```sql
AND bmt.trade_no = #{tradeNo}
```

如果必须保留包含查询：

```sql
AND bmt.trade_no LIKE CONCAT('%', #{tradeNo}, '%')
```

后者能够改善参数绑定，但仍有模糊匹配的性能问题。

#### 3. 账本月度统计

文件：BpotopBookMapper.xml 第213行附近

原有写法：

```sql
DATE_FORMAT(bb.trade_time, '%Y-%m')
= DATE_FORMAT(#{yearMonthDate}, '%Y-%m')
```

建议由 Java 计算月初和下个月月初，再进行范围查询。

```xml
AND bb.trade_time >= #{monthStart}
AND bb.trade_time &lt; #{nextMonthStart}
```

根据业务场景评估索引。

| 业务场景 | 候选索引 |
|---|---|
| 单商户月度流水 | `(member_no,trade_time)` |
| 全平台月度流水 | `(trade_time)` |
| 商户交易状态查询 | `(member_no,status,create_time)` |
| 交易流水号查询 | `(trade_no)` |
| 高频月度报表 | 日汇总表或月汇总表 |

以上是基于项目源码发现的优化机会。由于尚未连接实际数据库，无法确认线上现有索引、数据分布及执行计划，因此没有直接修改业务代码或创建索引。

---

### 九、面试回答模板

如果面试官问你**工作中怎么进行 MySQL 慢查询优化**，可以这样回答：

> 我一般从 SQL 定位、执行计划分析、索引优化、SQL 改写、数据库资源和架构优化这几个方面入手。
>
> 首先通过慢查询日志、Performance Schema 和应用链路追踪定位耗时较长或者调用频率较高的 SQL。
>
> 然后使用 EXPLAIN 分析执行计划，重点关注 type、key、key_len、rows、filtered 和 Extra，判断是否存在全表扫描、大量回表、额外排序、临时表和关联查询次数过多等问题。
>
> 在索引方面，根据实际查询条件设计联合索引，遵循最左前缀原则，合理安排等值条件、范围条件和排序字段，并尽量利用覆盖索引和索引条件下推。
>
> 在 SQL 方面，避免对索引列进行函数运算、隐式类型转换和不必要的模糊查询。同时针对深分页、多表关联、N+1 查询和大数据量统计进行专项优化。
>
> 如果 SQL 本身执行很快，但接口仍然响应缓慢，我会继续排查锁等待、长事务、连接池、磁盘 I/O、CPU 和网络传输问题。
>
> 当单机数据库容量或者吞吐量达到瓶颈时，再考虑缓存、读写分离、冷热数据分离、预聚合以及分库分表。
>
> 最后通过优化前后的执行计划、扫描行数、接口 P99、数据库吞吐量及写入成本验证优化效果，同时保证业务结果和资金数据的一致性。

**记住三个核心判断标准：扫描了多少数据、执行了多少次操作、等待了多长时间。** 大部分慢查询问题都可以从这三个维度找到原因。

---

## 多表 JOIN 的执行原理与联合索引设计

这条 SQL 非常适合用来理解 **MySQL 多表 JOIN 的执行原理、驱动表与被驱动表、联合索引、B+ 树、覆盖索引以及回表机制**。

我们从数据库实际执行的角度，一步一步分析。

### 一、原始 SQL

```sql
SELECT o.id, p.amount
FROM orders o
JOIN payment p
    ON o.id = p.order_id
WHERE o.company_id = 100
AND p.status = 1;
```

之前推荐的索引是：

```sql
-- 订单表
CREATE INDEX idx_company_id
ON orders(company_id, id);

-- 支付表
CREATE INDEX idx_order_status
ON payment(order_id, status);
```

为什么这样建立索引？首先要理解 MySQL 是如何进行关联查询的。

### 二、准备模拟数据

假设订单表有 **100万条数据**，支付表有 **300万条数据**，一个订单允许多次支付尝试。

#### 1. 订单表 orders

| id（主键） | company_id | order_no | amount |
|---:|---:|---|---:|
| 1 | 100 | DD001 | 100 |
| 2 | 200 | DD002 | 200 |
| 3 | 100 | DD003 | 300 |
| 4 | 300 | DD004 | 400 |
| 5 | 100 | DD005 | 500 |
| 6 | 200 | DD006 | 600 |

#### 2. 支付表 payment

| id（主键） | order_id | status | amount |
|---:|---:|---:|---:|
| 101 | 1 | 0 | 100 |
| 102 | 1 | 1 | 100 |
| 103 | 2 | 1 | 200 |
| 104 | 3 | 0 | 300 |
| 105 | 3 | 1 | 300 |
| 106 | 4 | 1 | 400 |
| 107 | 5 | 0 | 500 |
| 108 | 5 | 1 | 500 |

假设：

- `status = 0` 表示支付失败。
- `status = 1` 表示支付成功。
- `company_id = 100` 表示指定企业。

那么这条 SQL 的业务含义就是：

**查询企业100下所有支付成功的订单ID及支付金额。**

最终结果如下。

| id | amount |
|---:|---:|
| 1 | 100 |
| 3 | 300 |
| 5 | 500 |

如果一个订单存在多条成功支付记录，那么该订单会返回多行，因为这里使用的是普通 INNER JOIN。

---

### 三、MySQL 是如何执行这条 SQL 的

MySQL 的查询过程主要包含以下几个阶段。

```text
              SQL语句
                 │
                 ▼
              连接器
                 │
                 ▼
              解析器
          语法分析、语义校验
                 │
                 ▼
              优化器
         选择驱动表、关联方式
         选择索引、评估执行成本
                 │
                 ▼
              执行器
                 │
                 ▼
          InnoDB存储引擎
          通过B+树查找数据
                 │
                 ▼
              返回结果
```

这里最重要的是优化器和执行器。

优化器需要决定：

1. 先查询 orders 表还是 payment 表？
2. orders 表使用哪个索引？
3. payment 表使用哪个索引？
4. 两张表采用什么方式进行关联？
5. 如何减少扫描行数和回表次数？

### 四、什么是驱动表和被驱动表

对于这条 SQL，假设优化器选择 orders 作为驱动表，payment 作为被驱动表。

| 表 | 角色 | 作用 |
|---|---|---|
| orders | 驱动表（外表） | 先查询符合条件的订单 |
| payment | 被驱动表（内表） | 根据订单ID查找对应支付记录 |

其中一种常见的执行方式叫做 **Index Nested-Loop Join，索引嵌套循环连接**。

执行过程如下。

```text
               orders 订单表
                     │
                     │ company_id = 100
                     ▼
             ┌──────────────┐
             │   id = 1     │
             │   id = 3     │
             │   id = 5     │
             └──────────────┘
                     │
         ┌───────────┼───────────┐
         ▼           ▼           ▼
     order_id=1  order_id=3  order_id=5
     status=1    status=1    status=1
         │           │           │
         ▼           ▼           ▼
     payment     payment     payment
         │           │           │
         ▼           ▼           ▼
     amount=100  amount=300  amount=500
         │           │           │
         └───────────┼───────────┘
                     ▼
                  返回结果
```

为了方便理解，可以将其想象成以下 Java 代码。

```java
// 第一步：查询企业100的所有订单
List<Order> orders = orderMapper
        .selectByCompanyId(100);

// 第二步：遍历订单
for (Order order : orders) {

    // 第三步：根据订单ID和支付状态查询支付记录
    List<Payment> payments = paymentMapper
            .selectByOrderIdAndStatus(
                    order.getId(), 1
            );

    // 第四步：组装查询结果
    for (Payment payment : payments) {
        result.add(new Result(
                order.getId(),
                payment.getAmount()
        ));
    }
}
```

这段 Java 代码只是模拟数据库内部的嵌套循环逻辑。实际 JOIN 在数据库内部执行，不会产生这些 Java 层面的多次网络请求。

理解了这个过程，就很容易理解为什么要这样建立索引了。

---

### 五、为什么 orders 表建立 (company_id, id) 索引

#### 1. 第一步实际上需要查询什么

在假设的执行计划中，先执行的逻辑相当于：

```sql
SELECT id
FROM orders
WHERE company_id = 100;
```

这个阶段需要用到两个字段。

| 字段 | 用途 |
|---|---|
| company_id | WHERE 条件过滤 |
| id | JOIN 关联，同时也是返回字段 |

因此可以考虑建立联合索引。

```sql
INDEX(company_id, id)
```

#### 2. 没有索引的情况

假设 orders 表有100万条数据。

```text
orders 表

id    company_id
1        100       ✓
2        200       ×
3        100       ✓
4        300       ×
5        100       ✓
6        200       ×
...
1000000  500       ×
```

没有合适索引时，数据库可能需要全表扫描100万条记录，从中筛选出 `company_id = 100` 的订单。

对应执行计划可能出现：

```text
type = ALL
key  = NULL
rows ≈ 1000000
```

#### 3. 建立索引后的情况

```sql
INDEX(company_id, id)
```

联合索引中的数据会先按照 company_id 排序，再按照 id 排序。

简化后的 B+ 树结构如下。

```text
                         根节点
                      [200 | 300]
                     /     |     \
                    /      |      \
                   ▼       ▼       ▼
              company   company   company
                100       200       300
                 │         │         │
                 ▼         ▼         ▼

叶子节点

┌──────────┬──────────┬──────────┐
│ (100,1)  │ (100,3)  │ (100,5)  │
└──────────┴──────────┴──────────┘
                 ↓
┌──────────┬──────────┬──────────┐
│ (200,2)  │ (200,6)  │ (300,4)  │
└──────────┴──────────┴──────────┘
```

当执行：

```sql
WHERE company_id = 100
```

MySQL 可以通过 B+ 树快速找到 `company_id = 100` 的起始位置，然后沿着叶子节点读取连续匹配的记录。

```text
(100,1)  → 取出 id=1
(100,3)  → 取出 id=3
(100,5)  → 取出 id=5
(200,2)  → 停止
```

假设100万条订单中只有1000条属于企业100，那么通常只需要读取对应的约1000条索引记录，加上树的定位开销。

#### 4. 为什么 id 放在第二位

因为当前查询首先知道的是：

```sql
company_id = 100
```

此时还不知道具体的订单ID。

所以需要按照 company_id 定位。

如果反过来建立：

```sql
INDEX(id, company_id)
```

数据排列会变成：

```text
(1,100)
(2,200)
(3,100)
(4,300)
(5,100)
(6,200)
```

可以看到 company_id 为100的数据是分散的，通常无法通过最左前缀快速定位。

这就是联合索引的最左前缀原则。

#### 5. 这里有一个非常重要的 InnoDB 知识点

假设订单表的结构是：

```sql
CREATE TABLE orders (
    id BIGINT PRIMARY KEY,
    company_id BIGINT,
    order_no VARCHAR(64),
    amount DECIMAL(18,2)
) ENGINE=InnoDB;
```

实际上通常只需要建立：

```sql
CREATE INDEX idx_company
ON orders(company_id);
```

**因为 InnoDB 的二级索引叶子节点本身就会保存主键值。**

即使你只建立：

```sql
INDEX(company_id)
```

其叶子节点也包含：

```text
company_id    主键id
    100          1
    100          3
    100          5
    200          2
    200          6
```

因此执行：

```sql
SELECT id
FROM orders
WHERE company_id = 100;
```

可以直接从二级索引中获取 id，通常无须回表。

这就是**覆盖索引**。

| 索引 | 是否满足当前查询 |
|---|---|
| `(company_id)` | 满足，前提是 id 为 InnoDB 主键 |
| `(company_id,id)` | 满足，通常无需重复建立 |
| `(id,company_id)` | 不适合当前按企业过滤的访问路径 |

所以之前给出的 `(company_id,id)` 可以进一步简化成 `(company_id)`。

---

### 六、为什么 payment 表建立 (order_id, status) 索引

这是整条 SQL 最重要的优化点。

#### 1. 被驱动表实际上需要执行什么

假设从订单表中查询出了：

```text
id = 1
id = 3
id = 5
```

那么嵌套循环访问 payment 表的逻辑相当于：

第一次查找：

```sql
SELECT amount
FROM payment
WHERE order_id = 1
AND status = 1;
```

第二次查找：

```sql
SELECT amount
FROM payment
WHERE order_id = 3
AND status = 1;
```

第三次查找：

```sql
SELECT amount
FROM payment
WHERE order_id = 5
AND status = 1;
```

每一次查找都有两个已知条件。

```sql
order_id = ?
AND status = 1
```

所以可以建立：

```sql
INDEX(order_id, status)
```

---

#### 2. 情况一：payment 没有任何相关索引

假设 payment 表有300万条数据，orders 过滤后有1000条订单。

如果采用最朴素的嵌套循环，每取出一条订单，都可能需要扫描支付表。

```text
第1个订单 → 扫描300万条支付记录
第2个订单 → 扫描300万条支付记录
第3个订单 → 扫描300万条支付记录
...
第1000个订单 → 扫描300万条支付记录
```

理论上的记录检查次数可能达到：

```text
1000 × 3000000
= 30亿次
```

这是朴素嵌套循环的示意成本。实际 MySQL 优化器可能采用 Hash Join、调整关联顺序等方式避免这种执行方案。

#### 3. 情况二：只建立 order_id 单列索引

```sql
CREATE INDEX idx_order_id
ON payment(order_id);
```

假设二级索引叶子节点如下。

```text
order_id     payment主键id
   1              101
   1              102
   2              103
   3              104
   3              105
   4              106
   5              107
   5              108
```

现在执行：

```sql
SELECT amount
FROM payment
WHERE order_id = 1
AND status = 1;
```

第一步，通过 order_id 索引找到：

```text
(1,101)
(1,102)
```

第二步，由于索引里面没有 status 和 amount，需要通过主键回表。

```text
二级索引                    主键索引

(1,101) ──────────────→ id=101
                         status=0
                         amount=100
                         不符合，丢弃

(1,102) ──────────────→ id=102
                         status=1
                         amount=100
                         符合，返回
```

一共回表2次，最终只返回1条数据。

如果一个订单有100次支付尝试，其中只有一次成功，那么可能需要回表100次才能完成筛选。

---

#### 4. 情况三：建立 (order_id, status) 联合索引

```sql
CREATE INDEX idx_order_status
ON payment(order_id, status);
```

联合索引的叶子节点如下。

```text
order_id    status    payment主键id
   1          0           101
   1          1           102
   2          1           103
   3          0           104
   3          1           105
   4          1           106
   5          0           107
   5          1           108
```

执行：

```sql
WHERE order_id = 1
AND status = 1
```

MySQL 可以直接在联合索引中定位：

```text
(order_id=1, status=1)
```

查询过程如下。

```text
              payment联合索引B+树
                       │
                       ▼
              定位 (order_id=1)
                       │
                       ▼
                匹配 status=1
                       │
                       ▼
                (1, 1, 102)
                       │
                       │ 获得主键102
                       ▼
                 主键索引回表
                       │
                       ▼
                  amount=100
```

这里两个等值字段都可以参与索引定位。

这样就减少了无效记录的扫描和回表。

| 索引 | 匹配100次支付尝试、1次成功时的典型回表次数 |
|---|---:|
| `(order_id)` | 100次 |
| `(order_id,status)` | 1次 |

当然，如果每个订单永远只有一条支付记录，并且 `order_id` 已经拥有唯一索引，那么额外增加 status 的过滤收益就很有限。

---

### 七、还能不能进一步优化？可以建立覆盖索引

重新看原始SQL。

```sql
SELECT o.id, p.amount
FROM orders o
JOIN payment p
    ON o.id = p.order_id
WHERE o.company_id = 100
AND p.status = 1;
```

payment 表一共涉及三个字段。

| 字段 | 用途 |
|---|---|
| order_id | JOIN 关联条件 |
| status | WHERE 过滤条件 |
| amount | SELECT 返回字段 |

既然最终还需要通过主键回表取出 amount，那么能不能直接将 amount 放进索引？

可以。

```sql
CREATE INDEX idx_order_status_amount
ON payment(order_id, status, amount);
```

此时索引结构如下。

```text
order_id   status   amount   payment主键id
   1         0       100         101
   1         1       100         102
   2         1       200         103
   3         0       300         104
   3         1       300         105
   4         1       400         106
   5         0       500         107
   5         1       500         108
```

查询过程：

```text
               payment联合索引
                     │
                     ▼
            order_id=1,status=1
                     │
                     ▼
              (1,1,100,102)
                     │
                     ▼
              直接取出amount
                     │
                     ▼
                  返回100
```

整个查询所需的字段都可以从二级索引中取得，通常可以避免回表。

#### 三种索引的性能对比

假设查询1000个订单，每个订单存在10条支付记录，其中1条支付成功。

| 索引方案 | 匹配的索引记录量 | 典型回表次数 |
|---|---:|---:|
| `(order_id)` | 10000 | 10000 |
| `(order_id,status)` | 1000 | 1000 |
| `(order_id,status,amount)` | 1000 | 0 |

以上是简化后的理论示例，未计算 B+ 树定位、MVCC 可见性检查等额外成本。

覆盖索引也有代价。

- 索引占用空间增加。
- 索引页能容纳的记录减少。
- INSERT 操作维护成本增加。
- amount 更新时需要维护对应索引。

如果这是高频支付流水查询，可以考虑覆盖索引。如果查询频率很低，普通联合索引可能已经足够。

---

### 八、为什么是 (order_id,status)，而不是 (status,order_id)

这是一个非常容易被面试官追问的问题。

#### 1. 两种索引的排列方式

##### 方案一：`(order_id,status)`

```text
order_id    status
   1          0
   1          1
   2          1
   3          0
   3          1
   4          1
   5          0
   5          1
```

相同订单的数据排列在一起。

##### 方案二：`(status,order_id)`

```text
status    order_id
  0          1
  0          3
  0          5
  1          1
  1          2
  1          3
  1          4
  1          5
```

相同状态的数据排列在一起。

#### 2. 对于当前 SQL，两个索引都可以使用

```sql
WHERE order_id = 1
AND status = 1
```

因为两个字段都是等值查询。

```sql
INDEX(order_id, status)
```

可以定位：

```text
(1,1)
```

同样：

```sql
INDEX(status, order_id)
```

也可以定位：

```text
(1,1)
```

**当两个字段都为等值条件时，不能简单认为区分度高的字段放前面就一定更快。两种顺序都可以使用完整的联合索引键进行定位。**

真正需要考虑的是其他业务查询能否复用索引。

| 查询条件 | `(order_id,status)` | `(status,order_id)` |
|---|---|---|
| `order_id = 100` | ✅ | 通常不能直接定位 |
| `status = 1` | 通常不能直接定位 | ✅ |
| `order_id = 100 AND status = 1` | ✅ | ✅ |
| `order_id = 100 AND status > 0` | 两列可参与范围定位 | 通常主要靠 status 范围 |
| `status = 1 AND order_id > 100` | 通常主要靠 order_id 范围 | 两列可参与范围定位 |

在支付系统中，常见的业务通常包括：

```sql
-- 根据订单查询所有支付记录
WHERE order_id = ?

-- 根据订单查询成功支付记录
WHERE order_id = ? AND status = 1

-- 根据订单查询失败支付记录
WHERE order_id = ? AND status = 0
```

因此我更倾向于优先评估：

```sql
INDEX(order_id, status)
```

它可以同时满足以上三种查询。

---

### 九、orders 一定是驱动表吗？

**不一定。**

虽然 SQL 写的是：

```sql
FROM orders o
JOIN payment p
```

但对于 INNER JOIN，MySQL 优化器可以调整两张表的关联顺序。

主要取决于实际过滤效果、索引、统计信息以及整体执行成本。

#### 情况一：orders 作为驱动表

假设数据分布如下。

| 表 | 总数据量 | 过滤后的数据量 |
|---|---:|---:|
| orders | 100万 | 1000 |
| payment | 300万 | 200万 |

执行：

```sql
WHERE company_id = 100
```

只剩下1000条订单。

而执行：

```sql
WHERE status = 1
```

还有200万条支付记录。

此时更可能选择 orders 作为驱动表。

```text
orders
100万条
   │
   │ company_id=100
   ▼
1000条
   │
   │ 进行1000次关联查找
   ▼
payment(order_id,status)
   │
   ▼
返回结果
```

推荐评估的索引：

```sql
orders(company_id)

payment(order_id, status, amount)
```

#### 情况二：payment 作为驱动表

假设数据分布发生变化。

| 表 | 总数据量 | 过滤后的数据量 |
|---|---:|---:|
| orders | 100万 | 50万 |
| payment | 300万 | 100 |

此时只有100条支付记录符合 `status = 1`。

那么就可能先查询 payment。

```text
payment
300万条
   │
   │ status=1
   ▼
100条
   │
   │ 取出order_id
   ▼
orders主键索引
   │
   │ 判断company_id=100
   ▼
返回结果
```

此时可以考虑：

```sql
-- payment表
INDEX(status, order_id, amount)

-- orders表
PRIMARY KEY(id)
```

因为从 payment 表拿到 order_id 后，可以直接通过 orders 的主键查询订单，再判断 company_id 是否符合条件。

这就是为什么经常听到一句话：

> 小表驱动大表。

更准确的理解是，优先考虑**过滤后数据量较少、关联总代价较低的访问路径**，同时看每次查找的成本。

---

### 十、完整的最优执行过程示意图

假设最终选择以下索引，并采用 orders 驱动 payment 的嵌套循环方案。

```sql
-- 订单表，id为主键
CREATE INDEX idx_company
ON orders(company_id);

-- 支付表
CREATE INDEX idx_order_status_amount
ON payment(order_id, status, amount);
```

完整过程如下。

```text
                     SQL执行
                        │
                        ▼
            ┌──────────────────────┐
            │     MySQL优化器       │
            │ 选择orders作为驱动表   │
            └──────────┬───────────┘
                       │
                       ▼
            orders 二级索引 B+树
                (company_id)
                       │
                       │ company_id=100
                       ▼
             ┌─────────────────┐
             │ (100,1)         │
             │ (100,3)         │
             │ (100,5)         │
             └────────┬────────┘
                      │
               直接取得主键ID
                  无须回表
                      │
           ┌──────────┼──────────┐
           ▼          ▼          ▼
         id=1       id=3       id=5
           │          │          │
           ▼          ▼          ▼
     ┌──────────────────────────────────┐
     │       payment 联合索引 B+树       │
     │     (order_id,status,amount)     │
     └──────────────────────────────────┘
           │          │          │
           ▼          ▼          ▼
       (1,1,100)  (3,1,300)  (5,1,500)
           │          │          │
           ▼          ▼          ▼
       amount=100 amount=300 amount=500
           │          │          │
           └──────────┼──────────┘
                      │
                 无须回表
                      │
                      ▼
              ┌──────────────┐
              │ id    amount │
              │  1      100  │
              │  3      300  │
              │  5      500  │
              └──────────────┘
```

这个执行方案的优势是：

- orders 利用 company_id 索引快速过滤。
- orders 利用二级索引中保存的主键直接获取 id。
- payment 利用 order_id 和 status 精确匹配。
- payment 利用 amount 实现覆盖查询。
- 两张表均有机会避免回表。
- 没有额外的排序和分组操作。

---

### 十一、如何通过 EXPLAIN 验证

执行：

```sql
EXPLAIN
SELECT o.id, p.amount
FROM orders o
JOIN payment p
    ON o.id = p.order_id
WHERE o.company_id = 100
AND p.status = 1;
```

理想情况下，可能得到以下执行计划。这里是模拟结果。

| id | table | type | key | ref | rows | Extra |
|---|---|---|---|---|---:|---|
| 1 | o | ref | idx_company | const | 1000 | Using index |
| 1 | p | ref | idx_order_status_amount | o.id,const | 1 | Using index |

#### 第一行 orders

```text
table = o
type  = ref
key   = idx_company
ref   = const
rows  = 1000
Extra = Using index
```

含义为：

- 使用 company_id 普通索引。
- 使用常量100进行查询。
- 预计扫描1000条记录。
- 通过覆盖索引取得订单ID。

#### 第二行 payment

```text
table = p
type  = ref
key   = idx_order_status_amount
ref   = o.id,const
rows  = 1
Extra = Using index
```

其中最重要的是：

```text
ref = o.id,const
```

表示联合索引使用了两个查询条件。

```sql
order_id = o.id
status = 1
```

每次从 orders 中获取一条订单，然后使用订单ID和状态值查找 payment。

预计每次匹配1条记录。

因此总的预计记录访问量可以粗略理解为：

```text
orders扫描1000条
+
payment查询1000次 × 每次1条
=
约2000条记录
```

这里还没有计算 B+ 树内部节点访问等成本。

如果使用 MySQL 8.0.18 以上版本，还可以查看实际执行过程。

```sql
EXPLAIN ANALYZE
SELECT o.id, p.amount
FROM orders o
JOIN payment p
    ON o.id = p.order_id
WHERE o.company_id = 100
AND p.status = 1;
```

重点关注：

```text
Nested loop inner join
    ├── Index lookup on orders
    │       rows=1000 loops=1
    │
    └── Index lookup on payment
            rows=1 loops=1000
```

`loops=1000` 就表示内层支付表的查询节点执行了1000次。实际输出需以真实数据库为准。

---

### 十二、以后遇到多表 JOIN，如何自己设计索引

可以记住下面这套分析方法。

| 步骤 | 分析内容 |
|---|---|
| 第一步 | 找出每张表的 WHERE 条件 |
| 第二步 | 找出每张表的 JOIN 关联条件 |
| 第三步 | 找出 SELECT 需要返回的字段 |
| 第四步 | 判断可能的驱动表和被驱动表 |
| 第五步 | 驱动表优先优化过滤条件 |
| 第六步 | 被驱动表优先优化每一次关联查找 |
| 第七步 | 根据查询频率评估覆盖索引 |
| 第八步 | 使用 EXPLAIN 和实际执行数据验证 |

套用到当前 SQL：

| 分析维度 | orders 表 | payment 表 |
|---|---|---|
| WHERE 条件 | company_id | status |
| JOIN 条件 | id | order_id |
| SELECT 字段 | id | amount |
| 假设角色 | 驱动表 | 被驱动表 |
| 基础候选索引 | `(company_id)` | `(order_id,status)` |
| 覆盖索引方案 | `(company_id)`，隐含主键 | `(order_id,status,amount)` |

**最后记住三句话：**

- **驱动表索引的核心是减少需要参与关联的数据量。**
- **被驱动表索引的核心是降低每一次关联查找的成本。**
- **覆盖索引的核心是减少获取完整数据行所产生的回表成本。**

理解了这三点，你就能够自己分析绝大多数多表 JOIN 的索引设计问题。

---

## SQL 关键字与 MySQL 运行原理

要深入理解 MySQL，建议把每个 SQL 关键字与其背后的**数据结构、执行算法、索引使用、内存消耗和磁盘 IO** 联系起来学习。

我按照 MySQL 8.0.36 官方源码词表中的 751 个名称，整理了 174 组运行原理说明，包含查询、关联、聚合、事务、锁、索引、存储过程以及数据库管理等内容。

**[查看完整《MySQL 关键字与运行原理手册》](#mysql-keywords)**

下面重点讲解 Java 开发和面试中最常用的 SQL 关键字。

### 一、SQL 整体执行原理

假设有这样一条 SQL。

```sql
SELECT o.id, SUM(p.amount) AS paid
FROM orders o
JOIN payment p
    ON p.order_id = o.id
WHERE o.company_id = 100
    AND p.status = 1
GROUP BY o.id
HAVING SUM(p.amount) >= 100
ORDER BY paid DESC, o.id
LIMIT 1;
```

SQL 的书写顺序和逻辑执行顺序存在区别。

```text
FROM
  ↓
JOIN
  ↓
ON
  ↓
WHERE
  ↓
GROUP BY
  ↓
聚合函数
  ↓
HAVING
  ↓
窗口函数
  ↓
SELECT
  ↓
DISTINCT
  ↓
ORDER BY
  ↓
LIMIT / OFFSET
```

可以通过下面的演示逐步观察每个关键字如何改变查询结果。

[交互演示 · 每笔订单的成功支付总额与 SQL 逻辑执行顺序](/posts/mysql-join-index-slow-query/mysql-logical-steps.html)

这里展示的是逻辑执行顺序。实际运行时，MySQL 优化器会进行条件下推、关联重排、索引选择等优化，多个步骤也可能合并执行。

### 二、MySQL 内部执行架构

```text
                 客户端 SQL
                     │
                     ▼
                  连接器
             身份认证、连接管理
                     │
                     ▼
                  解析器
             词法分析、语法分析
                     │
                     ▼
                  预处理
             表名、字段、类型解析
                     │
                     ▼
                  优化器
          ┌──────────┼──────────┐
          ▼          ▼          ▼
       索引选择    JOIN顺序    成本计算
          └──────────┼──────────┘
                     ▼
                  执行器
          ┌──────────┼──────────┐
          ▼          ▼          ▼
         过滤       排序       聚合
          └──────────┼──────────┘
                     ▼
              InnoDB存储引擎
          ┌──────────┼──────────┐
          ▼          ▼          ▼
        B+树      Buffer Pool   MVCC
                     │
                     ▼
                   磁盘
```

理解这个架构后，就可以分析每个 SQL 关键字在哪一层发挥作用。

### 三、SELECT 查询类关键字

#### 1. SELECT —— 字段投影

```sql
SELECT id, name
FROM user;
```

##### 底层执行原理

1. 解析需要返回的字段。
2. 优化器判断索引能否覆盖这些字段。
3. 存储引擎读取记录。
4. 执行器计算需要的表达式。
5. 返回指定字段。

假设存在索引：

```sql
INDEX(name)
```

并且 id 是 InnoDB 主键。

```text
二级索引叶子节点

name       id
张三        1
李四        2
王五        3
```

执行：

```sql
SELECT id, name
FROM user
WHERE name = '张三';
```

可以直接从二级索引获取数据。

如果执行：

```sql
SELECT *
FROM user
WHERE name = '张三';
```

则可能需要回表。

```text
二级索引
   ↓
找到主键 id=1
   ↓
主键索引
   ↓
读取完整记录
```

**底层核心：字段投影、覆盖索引、回表。**

---

#### 2. FROM —— 确定数据来源

```sql
SELECT *
FROM orders;
```

FROM 可以指定：

- 普通表
- 视图
- 临时表
- 派生表
- CTE 公共表表达式

MySQL 会根据表结构、索引和统计信息选择访问方式。

```text
FROM orders
     │
     ▼
   优化器
     │
     ├── 主键查询
     ├── 二级索引查询
     ├── 索引范围扫描
     ├── 全索引扫描
     └── 全表扫描
```

对于 InnoDB，全表扫描通常意味着扫描聚簇索引的叶子节点。

---

#### 3. WHERE —— 行过滤

```sql
SELECT *
FROM orders
WHERE company_id = 100
AND status = 1;
```

WHERE 条件可能通过三种方式处理。

| 处理方式 | 执行位置 | 作用 |
|---|---|---|
| 索引定位 | 存储引擎 | 缩小查找范围 |
| 索引条件下推 ICP | 存储引擎 | 回表前过滤 |
| 剩余条件过滤 | Server 执行器 | 判断返回记录是否满足条件 |

例如存在联合索引：

```sql
INDEX(company_id, status)
```

查询过程：

```text
B+树
  ↓
定位 company_id=100
  ↓
定位 status=1
  ↓
读取匹配记录
  ↓
返回结果
```

如果没有合适索引，就可能逐行扫描和判断。

**WHERE 的优化核心是尽可能减少需要读取和检查的记录。**

---

### 四、条件判断类关键字

#### 4. AND —— 多条件同时满足

```sql
WHERE company_id = 100
AND status = 1
AND amount > 500
```

候选索引：

```sql
INDEX(company_id, status, amount)
```

B+ 树中的数据按照以下顺序排列。

```text
(100, 0, 100)
(100, 0, 200)
(100, 1, 300)
(100, 1, 500)
(100, 1, 600)  ✓
(100, 1, 800)  ✓
(200, 1, 900)
```

MySQL 可以根据多个条件共同确定索引扫描区间。

AND 条件的书写顺序通常不会决定索引使用顺序，优化器可以调整判断方式。

---

#### 5. OR —— 多条件满足任意一个

```sql
SELECT *
FROM user
WHERE phone = '13800000000'
OR email = 'test@example.com';
```

如果两个字段分别存在索引：

```sql
INDEX(phone)
INDEX(email)
```

MySQL 可能使用 Index Merge。

```text
phone索引                email索引
    │                       │
    ▼                       ▼
  id=1                    id=2
  id=3                    id=3
    │                       │
    └───────────┬───────────┘
                ▼
             合并去重
                │
                ▼
            id=1,2,3
                │
                ▼
               回表
```

如果某个分支缺少有效索引，优化器可能选择全表扫描。

优化时可以比较原 SQL 与 UNION 改写方案，但要处理好重复数据。

---

#### 6. IN —— 集合匹配

```sql
SELECT *
FROM user
WHERE id IN (1, 5, 10);
```

对于有索引的字段，MySQL 可能将 IN 转换为多个等值查找范围。

```text
           B+树
             │
      ┌──────┼──────┐
      ▼      ▼      ▼
    id=1   id=5   id=10
```

对于常量集合，也可能对集合进行预处理后查找。

如果是子查询：

```sql
SELECT *
FROM orders
WHERE id IN (
    SELECT order_id
    FROM payment
);
```

优化器可能采用：

- 半连接
- 子查询物化
- 索引查找
- 去重后关联

因此，IN 不一定会逐条执行子查询。

---

#### 7. EXISTS —— 判断是否存在

```sql
SELECT *
FROM orders o
WHERE EXISTS (
    SELECT 1
    FROM payment p
    WHERE p.order_id = o.id
    AND p.status = 1
);
```

逻辑上相当于：

```java
for (Order order : orders) {
    if (existsPayment(order.getId())) {
        result.add(order);
    }
}
```

EXISTS 只需要知道有没有匹配数据。

```text
订单1
  ↓
找到第一条成功支付记录
  ↓
满足条件
  ↓
可以停止继续查找
```

MySQL 还可以将符合条件的 EXISTS 转换为半连接。

| 关键字 | 主要用途 | 是否可能增加外表行数 |
|---|---|---|
| JOIN | 获取关联数据 | 是 |
| EXISTS | 判断是否存在 | 否 |
| IN | 判断是否属于集合 | 否 |

---

#### 8. NOT IN 和 NOT EXISTS

```sql
WHERE id NOT IN (1, 2, NULL)
```

这里涉及 MySQL 的三值逻辑。

```text
TRUE
FALSE
UNKNOWN
```

假设 id 为3。

```sql
3 != 1 AND 3 != 2 AND 3 != NULL
```

结果为：

```text
TRUE AND TRUE AND UNKNOWN
= UNKNOWN
```

WHERE 只保留 TRUE，因此该行不会返回。

当子查询字段允许 NULL 时，需要特别注意 NOT IN 的结果。

```sql
SELECT *
FROM orders o
WHERE NOT EXISTS (
    SELECT 1
    FROM payment p
    WHERE p.order_id = o.id
);
```

NOT EXISTS 可以用于判断没有关联记录的订单，优化器在条件允许时可以进行反连接优化。

---

#### 9. BETWEEN —— 范围查询

```sql
WHERE age BETWEEN 18 AND 30
```

在类型一致的情况下，等价于：

```sql
WHERE age >= 18
AND age <= 30
```

如果存在 age 索引：

```text
B+树定位18
     ↓
18 → 19 → 20 → ... → 30
                       ↓
                      停止
```

底层利用 B+ 树叶子节点之间的有序连接进行范围扫描。

---

#### 10. LIKE —— 字符串模式匹配

```sql
WHERE name LIKE '张%'
```

由于 B+ 树中的字符串按照排序规则排列，可以对固定前缀构造扫描范围。

```text
李四
王五
张三    ✓
张伟    ✓
张明    ✓
赵六
```

不同匹配方式的区别如下。

| 查询方式 | 普通 B+ 树定位能力 |
|---|---|
| `LIKE 'abc%'` | 通常可以 |
| `LIKE 'abc'` | 通常可以 |
| `LIKE '%abc'` | 通常不能 |
| `LIKE '%abc%'` | 通常不能 |
| `LIKE 'abc%def'` | 可以利用固定前缀 |

前置通配符虽然通常无法进行范围定位，但优化器仍可能选择全索引扫描。

---

#### 11. IS NULL —— 空值判断

```sql
WHERE status IS NULL
```

InnoDB 的 B+ 树索引可以保存 NULL。

```text
NULL
NULL
0
0
1
1
2
```

因此：

```sql
IS NULL
IS NOT NULL
```

都有可能使用索引，是否选择索引取决于匹配比例和查询成本。

---

### 五、JOIN 关联类关键字

#### 12. INNER JOIN —— 内连接

```sql
SELECT *
FROM orders o
INNER JOIN payment p
ON o.id = p.order_id;
```

MySQL 可能使用以下关联算法。

##### ① Index Nested-Loop Join

```text
遍历orders
     ↓
取出订单ID
     ↓
通过payment.order_id索引查找
     ↓
返回匹配记录
```

适合外表过滤后数据较少、内表存在合适索引的情况。

##### ② Hash Join

MySQL 8.0.18 开始引入 Hash Join。

```text
构建侧                         探测侧
orders                        payment
   │                             │
   ▼                             │
构建Hash表                       │
   │                             ▼
   │                       计算关联键Hash
   │                             │
   └────────────匹配──────────────┘
                  │
                  ▼
               返回结果
```

Hash Join 会选择一侧建立哈希表，再扫描另一侧进行探测。

适合某些缺少有效关联索引或需要大量数据关联的场景。内存不足时可能使用磁盘。

##### ③ Block Nested-Loop Join

旧版本 MySQL 会将多条外表记录放入 Join Buffer，再批量与内表匹配，减少内表重复扫描。

MySQL 8.0.20 起，原先使用该算法的场景由 Hash Join 等方案接替。

---

#### 13. LEFT JOIN —— 左连接

```sql
SELECT o.id, p.amount
FROM orders o
LEFT JOIN payment p
ON o.id = p.order_id;
```

假设：

```text
orders         payment

id             order_id    amount
1                 1          100
2                 3          300
3
```

执行结果：

```text
id      amount
1        100
2        NULL
3        300
```

左表没有匹配到右表时，会生成右侧字段为 NULL 的结果行。

##### ON 和 WHERE 的区别

```sql
LEFT JOIN payment p
ON o.id = p.order_id
AND p.status = 1
```

保留所有订单，只匹配成功支付的记录。

```sql
LEFT JOIN payment p
ON o.id = p.order_id
WHERE p.status = 1
```

会过滤掉右侧补 NULL 的订单，优化器可能将其转换成 INNER JOIN。

---

#### 14. 其他 JOIN 关键字

| 关键字 | 底层原理 |
|---|---|
| RIGHT JOIN | 保留右表，可转换为左连接处理 |
| CROSS JOIN | 无关联条件时生成笛卡尔积 |
| NATURAL JOIN | 自动使用两表同名字段关联 |
| USING | 使用指定的同名字段进行等值关联 |
| STRAIGHT_JOIN | 限制优化器关联顺序 |
| LATERAL | 派生表允许引用左侧表字段 |
| FULL OUTER JOIN | MySQL 8.0 不直接支持，可以组合查询实现 |

---

### 六、GROUP BY 和聚合类关键字

#### 15. GROUP BY —— 分组

```sql
SELECT company_id, SUM(amount)
FROM orders
GROUP BY company_id;
```

原始数据：

```text
company_id    amount
100            100
200            300
100            200
200            400
300            500
```

分组结果：

```text
company_id    SUM(amount)
100              300
200              700
300              500
```

MySQL 常见的实现方式有以下几种。

##### 方式一：利用有序索引进行分组

假设存在索引：

```sql
INDEX(company_id, amount)
```

索引数据已经有序。

```text
(100,100)
(100,200)
(200,300)
(200,400)
(300,500)
```

MySQL 可以边扫描边累计。

```text
读取100 → 累计100
读取100 → 累计300
读取200 → 输出上一组300
读取200 → 累计700
读取300 → 输出上一组700
```

##### 方式二：使用内部临时表

```text
读取一条订单记录
       ↓
根据company_id查找分组
       ↓
分组是否存在？
    ┌──┴──┐
    是    否
    ↓     ↓
   累加   新建分组
```

如果中间数据较大，可能产生磁盘临时表。

##### 方式三：排序后分组

先对输入数据按照分组字段进行排序，再依次处理相同分组。

另外，特定的 MIN、MAX、DISTINCT 查询还可能使用松散索引扫描，跳过组内大量记录。

---

#### 16. COUNT —— 计数

```sql
SELECT COUNT(*) FROM orders;
```

InnoDB 支持 MVCC，不同事务可能看到不同的数据版本。

因此精确计数通常需要检查当前事务可见的记录。

| 写法 | 运行原理 |
|---|---|
| `COUNT(*)` | 统计所有符合条件的行 |
| `COUNT(1)` | 统计常量1非空的行 |
| `COUNT(id)` | 统计 id 非 NULL 的行 |
| `COUNT(amount)` | 跳过 amount 为 NULL 的记录 |
| `COUNT(DISTINCT id)` | 去重后计数，忽略 NULL |

对于没有过滤条件的 COUNT(*)，优化器通常倾向于扫描较小的可用二级索引。

`COUNT(1)` 一般没有天然的性能优势。

---

#### 17. SUM、AVG、MAX、MIN

| 函数 | 底层运行原理 |
|---|---|
| SUM | 遍历符合条件的记录并累计非空值 |
| AVG | 维护累计和及非空数量，最后计算平均值 |
| MAX | 维护最大值，满足条件时可直接定位索引端点 |
| MIN | 维护最小值，满足条件时可直接定位索引端点 |
| GROUP_CONCAT | 分组内拼接字符串，可能涉及排序和去重 |

例如：

```sql
SELECT MAX(amount)
FROM orders
WHERE company_id = 100;
```

存在索引：

```sql
INDEX(company_id, amount)
```

```text
(100,100)
(100,200)
(100,300)
(100,800)  ← 最大值
(200,100)
```

在适合的执行计划下，可以直接定位对应区间的最大值。

而 SUM 通常仍然需要读取所有匹配金额。

---

#### 18. HAVING —— 分组后过滤

```sql
SELECT company_id, SUM(amount)
FROM orders
GROUP BY company_id
HAVING SUM(amount) > 10000;
```

执行过程：

```text
读取订单
   ↓
按企业分组
   ↓
计算各企业总金额
   ↓
判断总金额是否超过10000
   ↓
返回符合条件的企业
```

| 对比项 | WHERE | HAVING |
|---|---|---|
| 过滤对象 | 原始行 | 分组结果 |
| 逻辑执行阶段 | 分组前 | 分组后 |
| 直接使用聚合结果 | 不可以 | 可以 |
| 索引优化 | 可直接用于定位 | 部分条件可下推 |

例如以下两条 SQL 的业务含义完全不同。

```sql
WHERE amount > 10000
```

筛选单笔超过一万元的订单。

```sql
HAVING SUM(amount) > 10000
```

筛选累计超过一万元的分组。

---

### 七、排序和分页类关键字

#### 19. ORDER BY —— 排序

```sql
SELECT *
FROM orders
WHERE company_id = 100
ORDER BY create_time DESC;
```

##### 方式一：利用索引排序

```sql
INDEX(company_id, create_time)
```

由于联合索引本身有序：

```text
company_id    create_time
100           2026-01-01
100           2026-01-02
100           2026-01-03
100           2026-01-04
```

MySQL 可以反向扫描得到降序结果。

##### 方式二：Filesort

如果没有合适的排序索引：

```text
读取符合条件的数据
         ↓
写入Sort Buffer
         ↓
      内存排序
         ↓
  内存是否足够？
      ┌──┴──┐
      是    否
      ↓     ↓
    返回   分段排序写入磁盘
              ↓
            归并排序
              ↓
            返回结果
```

MySQL 可能采用全字段排序、行标识排序或针对小 LIMIT 的优先队列优化。

执行计划中可能出现：

```text
Using filesort
```

它表示需要额外排序，并不代表一定发生磁盘 IO。

---

#### 20. LIMIT —— 限制返回数量

```sql
SELECT *
FROM orders
LIMIT 10;
```

如果下层查询能够持续提供满足条件的数据，执行器取满10条后就可以停止。

但是：

```sql
SELECT *
FROM orders
ORDER BY amount DESC
LIMIT 10;
```

如果 amount 没有合适索引，MySQL 可能仍然需要扫描全部候选数据，才能确定金额最高的10条。

---

#### 21. OFFSET —— 深分页

```sql
SELECT *
FROM orders
ORDER BY id
LIMIT 1000000, 10;
```

执行过程：

```text
读取第1条
读取第2条
...
读取第1000000条
         ↓
全部跳过
         ↓
读取后续10条
         ↓
返回结果
```

B+ 树可以按照键值定位，通常无法直接按照符合查询条件的第100万条记录定位。

因此可以使用游标分页：

```sql
SELECT *
FROM orders
WHERE id > 1000000
ORDER BY id
LIMIT 10;
```

这里的 1000000 应当是上一页最后一条记录的实际 ID。

---

#### 22. DISTINCT —— 去重

```sql
SELECT DISTINCT company_id
FROM orders;
```

MySQL 可采用：

- 有序索引扫描
- 松散索引扫描
- 内部临时表去重
- 排序后去重

例如索引数据：

```text
100
100
100
200
200
300
```

去重后：

```text
100
200
300
```

如果查询：

```sql
SELECT DISTINCT company_id, status
FROM orders;
```

则针对两个字段的组合进行去重。

---

### 八、集合运算类关键字

#### 23. UNION 和 UNION ALL

```sql
SELECT id FROM orders_2025
UNION
SELECT id FROM orders_2026;
```

假设两边结果为：

```text
A集合          B集合
1              3
2              4
3              5
```

UNION：

```text
读取A集合
   ↓
读取B集合
   ↓
合并并去重
   ↓
1、2、3、4、5
```

UNION ALL：

```text
读取A集合
   ↓
读取B集合
   ↓
保留全部记录
   ↓
1、2、3、3、4、5
```

| 关键字 | 原理 |
|---|---|
| UNION | 合并并去重 |
| UNION ALL | 合并并保留重复行 |
| INTERSECT | 获取两个结果集的交集 |
| EXCEPT | 获取左侧结果集的差集 |

INTERSECT 和 EXCEPT 从 MySQL 8.0.31 开始支持。

---

### 九、窗口函数关键字

#### 24. OVER、PARTITION BY

```sql
SELECT
    company_id,
    amount,
    SUM(amount) OVER (
        PARTITION BY company_id
    ) AS total_amount
FROM orders;
```

执行结果：

```text
company_id   amount   total_amount
100           100         300
100           200         300
200           300         700
200           400         700
```

窗口函数通常需要：

1. 按分区键组织数据。
2. 根据窗口排序要求排序。
3. 确定当前窗口范围。
4. 计算窗口函数。
5. 保留每一条明细记录。

GROUP BY 会将多条记录合并为一个分组结果，窗口函数可以保留原始记录数量。

#### 25. 常用窗口函数

| 函数 | 执行原理 |
|---|---|
| ROW_NUMBER | 按窗口顺序逐行递增编号 |
| RANK | 并列具有相同排名，后续跳号 |
| DENSE_RANK | 并列具有相同排名，后续不跳号 |
| LAG | 获取当前行之前的记录 |
| LEAD | 获取当前行之后的记录 |
| NTILE | 将分区尽量平均划分为多个桶 |
| FIRST_VALUE | 获取窗口帧第一条记录的值 |
| LAST_VALUE | 获取窗口帧最后一条记录的值 |

例如：

| 金额 | ROW_NUMBER | RANK | DENSE_RANK |
|---:|---:|---:|---:|
| 1000 | 1 | 1 | 1 |
| 1000 | 2 | 1 | 1 |
| 800 | 3 | 3 | 2 |
| 500 | 4 | 4 | 3 |

---

### 十、INSERT、UPDATE、DELETE 底层原理

#### 26. INSERT —— 插入数据

```sql
INSERT INTO orders(id, amount)
VALUES (1, 100);
```

InnoDB 内部主要涉及以下操作。

```text
检查字段类型和约束
         ↓
检查主键、唯一键冲突
         ↓
定位目标索引页
         ↓
记录Undo信息
         ↓
修改Buffer Pool中的数据页
         ↓
维护相关二级索引
         ↓
产生Redo Log
         ↓
事务提交
         ↓
后台逐步刷写脏页
```

上述为机制示意，各类日志与页面修改在实际实现中会交错进行。

这也解释了为什么索引建立过多会影响写入性能。

---

#### 27. UPDATE —— 修改数据

```sql
UPDATE account
SET balance = balance - 100
WHERE id = 1;
```

执行过程：

```text
通过索引定位记录
         ↓
获取排他锁
         ↓
记录旧版本信息到Undo Log
         ↓
修改Buffer Pool中的记录
         ↓
维护受影响的二级索引
         ↓
产生Redo Log
         ↓
提交事务
         ↓
释放事务锁
```

如果修改的是索引字段，还需要维护对应的索引记录。

如果修改的是主键，则可能影响所有保存该主键的二级索引。

---

#### 28. DELETE —— 删除数据

```sql
DELETE FROM orders
WHERE id = 1;
```

InnoDB 通常首先对记录做删除标记。

```text
原始记录
    ↓
定位并加锁
    ↓
记录Undo信息
    ↓
设置删除标记
    ↓
事务提交
    ↓
等待旧版本不再被需要
    ↓
Purge后台清理
```

因此，DELETE 大量数据后，表文件占用的磁盘空间不一定立即减少。

#### 29. DELETE、TRUNCATE、DROP

| 对比项 | DELETE | TRUNCATE | DROP |
|---|---|---|---|
| 操作类型 | DML | DDL | DDL |
| 支持 WHERE | 是 | 否 | 否 |
| 删除表结构 | 否 | 否 | 是 |
| 可由用户事务回滚 | InnoDB 可以 | 否 | 普通表不可以 |
| 重置自增值 | 通常不会 | 通常会 | 对象被删除 |
| 底层方式 | 逐行删除 | 通常重建表 | 删除表对象 |
| 触发 DELETE 触发器 | 是 | 否 | 否 |

---

### 十一、事务与锁关键字

#### 30. BEGIN、COMMIT、ROLLBACK

```sql
BEGIN;

UPDATE account
SET balance = balance - 100
WHERE id = 1;

UPDATE account
SET balance = balance + 100
WHERE id = 2;

COMMIT;
```

MySQL 事务主要涉及三类日志。

| 日志 | 所属层 | 核心作用 |
|---|---|---|
| Undo Log | InnoDB | 事务回滚、MVCC |
| Redo Log | InnoDB | 崩溃恢复、持久性 |
| Binlog | Server | 数据复制、时间点恢复 |

在开启 Binlog 的典型 InnoDB 事务中，提交涉及内部两阶段提交。

```text
执行事务
    ↓
Redo Log Prepare
    ↓
写入Binlog
    ↓
Redo Log Commit
    ↓
返回提交成功
```

具体日志刷盘时机受到持久化参数和组提交机制影响。

ROLLBACK 则利用 Undo Log 撤销未提交的修改。

---

#### 31. FOR UPDATE —— 排他锁

```sql
SELECT *
FROM account
WHERE id = 1
FOR UPDATE;
```

InnoDB 会执行锁定读，对相关索引记录加排他锁。

```text
事务A                       事务B

FOR UPDATE
    ↓
获取id=1的锁
    │                       UPDATE id=1
    │                           ↓
    │                         等待
    ↓
COMMIT
    ↓
释放锁 ───────────────────→ 获得锁
                                ↓
                              执行
```

适合余额修改、库存扣减等需要事务内保护的业务。

#### 32. 其他锁相关关键字

| 关键字 | 底层机制 |
|---|---|
| FOR UPDATE | 排他锁定读 |
| FOR SHARE | 共享锁定读 |
| LOCK IN SHARE MODE | 旧式共享锁定读 |
| NOWAIT | 遇到冲突行锁立即失败 |
| SKIP LOCKED | 跳过被锁定的记录 |
| SAVEPOINT | 建立事务内部回滚点 |
| ROLLBACK TO | 回滚到指定保存点 |
| LOCK TABLES | 显式获取表锁 |
| UNLOCK TABLES | 释放显式表锁 |

---

### 十二、其他重要关键字速查

| 关键字 | MySQL 运行原理 |
|---|---|
| WITH | CTE 查询块，可能合并或物化 |
| WITH RECURSIVE | 递归迭代生成中间结果 |
| CASE WHEN | 按条件选择表达式结果 |
| IF | 条件分支计算 |
| IFNULL | 判断空值并返回替代值 |
| COALESCE | 返回第一个非 NULL 的参数 |
| CAST | 显式数据类型转换 |
| CONVERT | 数据类型或字符集转换 |
| REGEXP | 正则表达式匹配 |
| MATCH AGAINST | 基于倒排索引进行全文检索 |
| CREATE INDEX | 构建索引数据结构 |
| UNIQUE | 写入时检查键值唯一性 |
| PRIMARY KEY | InnoDB 聚簇索引 |
| FOREIGN KEY | 通过关联索引检查引用完整性 |
| AUTO_INCREMENT | 分配自增标识 |
| ALTER TABLE | 元数据修改、原地变更或复制重建 |
| CREATE VIEW | 保存查询定义 |
| EXPLAIN | 展示优化器选择的执行计划 |
| EXPLAIN ANALYZE | 实际执行并采集运行指标 |
| ANALYZE TABLE | 更新统计信息 |
| OPTIMIZE TABLE | 视引擎情况重建、整理表及更新统计 |
| SHOW INDEX | 查看索引元数据 |
| SHOW PROCESSLIST | 查看连接线程运行状态 |

### 十三、最后总结：SQL 关键字与底层技术对应关系

| SQL 关键字 | 应重点掌握的底层知识 |
|---|---|
| SELECT | 覆盖索引、回表 |
| FROM | 表访问路径、成本估算 |
| WHERE | B+树、条件下推 |
| AND | 联合索引、最左前缀 |
| OR | Index Merge |
| IN | 多点范围查询、半连接 |
| EXISTS | 半连接、提前终止 |
| BETWEEN | B+树范围扫描 |
| LIKE | 字符串排序、前缀匹配 |
| JOIN | Nested Loop、Hash Join |
| GROUP BY | 有序聚合、临时表 |
| COUNT | MVCC、索引扫描 |
| SUM | 累计计算 |
| MAX、MIN | 索引端点定位 |
| HAVING | 分组结果过滤 |
| ORDER BY | 索引排序、Filesort |
| LIMIT | 提前终止、Top N |
| OFFSET | 跳过记录 |
| DISTINCT | 索引去重、临时表 |
| UNION | 集合合并、去重 |
| OVER | 窗口分区、排序、缓冲 |
| INSERT | B+树插入、页分裂、日志 |
| UPDATE | 行锁、Undo、Redo |
| DELETE | 删除标记、Purge |
| COMMIT | 两阶段提交、组提交 |
| ROLLBACK | Undo Log |
| FOR UPDATE | 记录锁、间隙锁、临键锁 |

**学习 MySQL 底层原理时，建议重点掌握六个模块：B+树、执行计划、JOIN 算法、排序与临时表、MVCC 与锁、三大日志。** 掌握这些模块后，就可以从底层机制推导大部分 SQL 的执行过程和性能瓶颈。

上述内容以 MySQL 8.0.36 和 InnoDB 为基准，执行过程使用教学数据模拟，未连接项目实际数据库。完整手册还包含可独立运行的 SQL 实验和官方源码参考。

---

## MySQL 索引与慢查询优化手册 {#mysql-index}

适用于 MySQL / InnoDB 和 Java / MyBatis。以交易流水、账本和订单为例。项目 POM 中的 5.1.32 是 Connector/J 版本，服务端版本、线上索引和数据分布仍需实测。以下是诊断方法与候选方案，未对项目数据库执行变更或压测。

**阅读路线**　线上突然慢先看第 1、2、8 节。设计索引看第 3、4 节。改写查询看第 5、6 节。仓库实例如第 7 节所示。上线验收看第 9 节。

### 1. 先把慢定位到具体环节

| 观察到的现象 | 用什么确认 | 优先动作 |
|---|---|---|
| 接口慢，数据库单次执行快 | 链路追踪拆开连接池排队、SQL 次数、执行、读结果、映射、序列化、下游耗时 | 查连接泄漏、N+1、一次返回过多、重试及远程调用 |
| 单条很快，高峰整体慢 | 按 SQL 模板累计耗时、调用量和并发排序 | 合并重复查询、批量读、限制并发，检查缓存失效 |
| 查 20 条却检查几十万行 | 慢日志 Rows_examined、实际执行计划的扫描和过滤节点 | 改访问路径、过滤、排序或分页 |
| 只返回 1 行仍要读全表 | 判断是否全量 COUNT、SUM、去重或排序取第一 | 区分必须读的数据和额外扫描，考虑汇总或有序索引 |
| 只在某个商户、某种状态或特定日期慢 | 同一模板换参数，比较实际基数、计划和数据倾斜 | 单独优化大客户、热点状态和宽时间窗 |
| 读行不多，耗时忽高忽低 | 对齐慢请求时间与锁等待、磁盘延迟、CPU、连接数 | 先查等待和并发，保留阻塞证据 |
| 上线、批量导入或升级后突然慢 | 比对旧新 SQL、参数类型、统计信息、计划、索引和配置 | 找出最先变化的节点，验证回退路径 |
| 所有接口同时慢 | 检查数据库主机指标、连接池、备份、DDL、报表、网络 | 优先隔离重任务并按容量限流，避免并发重试 |

优先级兼看关键业务的 P95/P99、超时率和总资源消耗。示例中 20 ms × 100,000 次累计 2,000 秒，3 秒 × 10 次累计 30 秒。累计时间允许并发重叠，并不等于墙钟时间。支付超时等关键故障可优先于累计排名。

#### 1.1 取证 SQL

```sql
SELECT VERSION(), DATABASE(), @@session.time_zone;
SHOW VARIABLES WHERE Variable_name IN
  ('slow_query_log','slow_query_log_file','log_output',
   'long_query_time','min_examined_row_limit','performance_schema');
SHOW CREATE TABLE bpotop_member_trade;
SHOW INDEX FROM bpotop_member_trade;
SHOW FULL PROCESSLIST;
```

慢日志记录达到配置条件且已执行结束的语句。看 Query_time、Lock_time、Rows_examined、Rows_sent 和时间点。Lock_time 无法完整反映 InnoDB 行锁等待。正在卡住的查询另看活动会话与锁视图。检查日志输出目标、阈值和采样周期，调整全局 long_query_time 时注意已有连接的会话值。开启日志前评估磁盘、轮转与脱敏，尤其避免传播支付账号及个人信息。

```sql
-- Performance Schema 已启用并采集摘要时，按累计耗时找高成本模板
SELECT SCHEMA_NAME, DIGEST_TEXT, COUNT_STAR AS calls,
       ROUND(SUM_TIMER_WAIT / 1e12, 2) AS total_s,
       ROUND(AVG_TIMER_WAIT / 1e9, 2) AS avg_ms,
       ROUND(MAX_TIMER_WAIT / 1e9, 2) AS max_ms,
       ROUND(SUM_ROWS_EXAMINED / NULLIF(COUNT_STAR, 0), 1) AS examined_per_call,
       ROUND(SUM_ROWS_SENT / NULLIF(COUNT_STAR, 0), 1) AS sent_per_call,
       SUM_CREATED_TMP_DISK_TABLES AS disk_tmp,
       SUM_SORT_MERGE_PASSES AS merge_passes
FROM performance_schema.events_statements_summary_by_digest
WHERE SCHEMA_NAME = DATABASE() AND DIGEST IS NOT NULL
ORDER BY SUM_TIMER_WAIT DESC
LIMIT 20;
```

先选中目标库。摘要通常跨较长时间累计，按 SCHEMA_NAME、DIGEST 保存两次快照，用计数与总耗时的差值计算区间均值。实例重启或计数重置后重新取基线。最大值不能做差得到区间最大值。摘要合并了不同参数，需从脱敏样本补充真实绑定类型、典型值、返回列、分页插件追加的 COUNT 和最终 SQL。

### 2. 怎么读执行计划

以示意表 orders 为例，主键 id，tenant_id 为租户，status 为字符串，created_at 是非空时间。把示例值换成与目标数据匹配的参数。

```sql
EXPLAIN FORMAT=JSON
SELECT id, created_at
FROM orders
WHERE tenant_id = 42 AND status = 'PAID'
  AND created_at >= '2026-12-01' AND created_at < '2027-01-01'
ORDER BY created_at DESC, id DESC LIMIT 20;
```

普通 EXPLAIN 看估算。MySQL 8.0.18+ 可把上面的 EXPLAIN FORMAT=JSON 换成 EXPLAIN ANALYZE，在可控环境观察实际执行。**ANALYZE 会运行查询**，先确认只读且负载可接受。MySQL 5.7 可结合普通 EXPLAIN、JSON、慢日志和隔离会话的 Handler_read_* 前后差值。

| 字段或现象 | 正确读法 |
|---|---|
| id、select_type、table、partitions | 定位查询块、派生表、相关子查询和实际访问分区。结合树形计划看执行顺序 |
| type = system / const / eq_ref / ref | 单行表、常量唯一查找、外层每行至多匹配一行、按非唯一值查找。ref 也可能匹配很多行 |
| range / index_merge / index / ALL | 范围、合并多个索引、扫描整棵索引的访问方式、全表扫描。LIMIT 可能让扫描提前结束。小表或读大部分数据时全扫可能合理 |
| possible_keys / key | 可用于查找的候选索引和实际选择。为覆盖或排序选的 key 可能不在候选列表中 |
| key_len / ref | 使用的键部分最大字节数及比较对象。可变长度、字符集、可空标记都会影响长度。结合 JSON 的 used_key_parts、范围和剩余条件判断 |
| rows / filtered | 每次访问预计检查行数及通过条件的百分比。嵌套循环中估算每轮产出约为 rows × filtered / 100，再考虑外层轮数 |
| Using index | 通常表示覆盖查询，可从索引取得所需列。仍可能扫描大量索引记录 |
| Using index condition | 索引条件下推 ICP，存储引擎先在索引记录上筛选，再对通过的记录取整行 |
| Using where | 仍有条件需要判断，很常见。关心过滤前后的行数 |
| Using filesort / Using temporary | 额外排序或内部临时表，二者都可能在内存完成。结合输入行数、行宽、磁盘临时表和归并次数判断 |
| Using index for group-by | 特定分组或去重可跳过组内大量键，检查索引前缀、聚合函数及实际读取量 |
| DEPENDENT SUBQUERY / MATERIALIZED | 检查相关子查询重复次数、物化结果行数和复用情况 |
| actual time=a..b rows=r loops=n | 时间单位是毫秒。多轮时通常是每轮平均首行时间、完成时间和输出行数。r × n 近似总输出，父节点时间包含子节点，不能逐层相加 |

**算一遍**　假设内层索引查找显示 rows=25 loops=40000，内层约输出 100 万行。即使每轮只花 0.05 ms，累计也约 2 秒。若业务只需判断是否存在，先验证 EXISTS 能否让每轮早停。若必须返回全部明细，应先缩小外层或聚合，再关联。这些数字仅用于示范。

### 3. 联合索引到底怎么排

InnoDB 主键 B+ 树的叶子保存整行。普通二级索引的叶子包含索引列和定位主键。返回列超出索引时，通常还要按主键回表。联合索引按多个键依次排序，类似先按租户分组，再在组内按状态、时间、主键排序。

#### 3.1 用 (a,b,c) 推演

| 查询 | 常规 B+ 树访问方式 |
|---|---|
| a=1，或 a=1 AND b=2，或三列等值 | 可按连续左前缀定位。WHERE 条件书写次序通常不影响 |
| b=2 或 b=2 AND c=3 | 缺少 a，通常不能直接按连续前缀查找。可能全索引扫描，MySQL 8.0.13+ 特定查询可跳跃扫描 |
| a=1 AND c=3 | 通常先定位 a，跳过的 b 使 c 难以直接缩短扫描区间。c 仍可过滤或覆盖 |
| a=1 AND b>10 AND c=3 | 通常用 a、b 确定范围，c 可能参与 ICP。若 c 高频等值，比较 (a,c,b) |
| a=1 AND b IN (2,3) AND c=4 | 可拆成多个等值范围，c 也可能参与定位。大 IN 列表有额外规划成本 |
| a=1 AND b>=10 ORDER BY b,c | 范围与排序顺序一致，有机会直接有序读取 |
| a=1 AND b>=10 ORDER BY c | 跨多个 b 时 c 只在各组内部有序，通常仍需排序 |
| a=1 ORDER BY b DESC,c DESC | 同方向可反向遍历普通升序索引 |
| a=1 ORDER BY b DESC,c ASC | 混合方向可在 MySQL 8.0 InnoDB 测试 (a,b DESC,c ASC) 或整体反向的对应定义 |

范围之后的列能否参与边界构造，取决于比较运算、边界值和优化器。尤其要区分“参与定位”“在索引上过滤”“覆盖返回列”“提供排序”四件事。

#### 3.2 按查询组合设计

| 高频请求 | 候选索引或方案 | 需要核实 |
|---|---|---|
| 租户内按订单号查单 | (tenant_id, order_no) | 业务确实唯一且字段非空时才建相应唯一约束，先检查重复与 NULL |
| 租户 + 单一状态 + 时间段，按时间倒序 | (tenant_id, status, created_at, id) | 前两项等值，时间范围与排序一致 |
| 租户 + 时间段，状态可省略或多选 | (tenant_id, created_at, id) | 状态放在时间前会分段，跨状态时可能多一次排序 |
| 按全平台时间归档 | (created_at, id) | 租户在首列的索引通常无法直接满足 |
| 扫少量待处理订单 | (status, next_retry_at, id) | 即使状态只有几种，待处理占比极小时也可能有效 |
| 按时间和金额两个范围查 | 比较等值前缀后接时间或金额 | 看哪个范围更小，是否还需要按时间提前取前 N 行 |
| 一对多查子记录 | 子表 (order_id, status) 或带租户的关联键 | 视真实关联条件和唯一范围而定 |
| 只取少量金额做高频汇总 | 评估在过滤索引末尾追加 amount | 少回表能否抵消索引变宽和更新成本 |

等值列都固定时，其相对顺序优先考虑其他查询能复用的前缀。高区分度仅是一个因素。示例显式写出 id 便于说明稳定排序。若 id 为 InnoDB 主键，二级索引本身往往已经带有该后缀，先看现有计划，避免重复建索引。

#### 3.3 索引的成本和特殊类型

- **主键**尽量短、稳定且写入局部性好。长随机主键会放大二级索引与页分裂成本。高并发递增写也要看热点页。
- **普通、唯一与联合索引**可组合使用。唯一索引用于保证约束，MySQL 允许唯一键含多个 NULL。不要为了查询速度擅自改变业务约束。
- **前缀索引**适合很长的字符串。比较不同前缀去重数与完整去重数，注意字符集和字节限制。前缀相同仍要核对原值，通常无法覆盖完整列或保证完整列顺序。唯一前缀约束可能误拒绝不同值。
- **函数索引与生成列**用于固定表达式。MySQL 8.0.13+ 可测试函数键，5.7 可考虑对可索引的生成列建索引。表达式、返回类型与排序规则需匹配。能直接改为原列范围时优先验证范围。
- **全文、空间、JSON**分别评估 FULLTEXT、SPATIAL 和提取字段的生成列。MySQL 8.0.17+ 的 JSON 多值索引可用于部分数组成员查询。全文分词、中文 ngram 和任意子串的匹配语义不同。
- **冗余治理**检查重复定义、左前缀重叠和长期未用索引。较短索引可能更适合高频扫描。核实唯一性、外键、索引提示、月末批处理以及监控是否刚重启。MySQL 8.0 可先评估不可见索引，隐藏后仍有维护开销。

### 4. “索引失效”逐项排查

先区分四种结果。没有可用的查找条件，优化器估算全扫更便宜，只用了部分键列，或者使用了索引但读取量仍然很大。用实际计划区分后再决定是否建索引。

| 条件或场景 | 为什么可能慢 | 可验证的改法 |
|---|---|---|
| DATE(t)=某天、YEAR(t)=某年、DATE_FORMAT(t,...) | 普通索引按原始时间排序 | 在参数端算出起点和下一周期起点，使用左闭右开范围 |
| price * 100 > 500、id + 1 = 20 | 对列做运算可能阻碍定位 | 确认精度、符号和溢出规则后移到常量端 |
| LOWER(name)、TRIM(code)、CAST(col AS ...) | 需要对行计算表达式 | 写入时规范化、用匹配的排序规则或生成列，验证大小写和空格规则 |
| VARCHAR 编号与数字比较 | 可能逐行转数字，前导零也可能丢失 | Java 使用 String，核对 JDBC 绑定类型。反向转换的计划可能不同 |
| JOIN 两边字符集、排序规则或类型不同 | 比较时可能转换索引列 | 统一对应字段定义，核对 signed/unsigned 和字符串比较规则 |
| LIKE 'abc%' | 常可做前缀范围，前缀太短仍可能匹配很多 | 核对实际模式、转义和选择性 |
| LIKE '%abc'、LIKE '%abc%'、正则 | 普通 B+ 树没有固定左前缀 | 纯后缀可评估反转生成列。任意包含先按强条件缩小范围，必要时用专用搜索并校验结果 |
| FIND_IN_SET、逗号串、位掩码 | 单列中混存多个成员，难以逐成员定位 | 关系表及双向访问索引，固定标志可评估生成列 |
| IS NULL、IS NOT NULL | B+ 树可存 NULL，关键是匹配比例 | 少量未处理记录可受益，几乎全表非空时全扫可能更便宜 |
| !=、<>、NOT IN、NOT BETWEEN | 有时可做多个范围，但可能命中大部分记录 | 看频率分布。改正向枚举前验证新增状态与 NULL 的含义 |
| 同列 OR、跨列 OR | 同列可能转换为多点范围，跨列可能 index_merge，缺少合适索引的分支可能拖累全局 | 对比 IN、原计划与拆分后取主键并集。UNION ALL 仅用于分支互斥或业务允许重复 |
| IN 列表很长 | 解析、网络、范围优化内存和随机访问成本增加 | 先去重，测试分批或同类型、唯一键的临时表 JOIN。保留原本的全局排序和分页 |
| IFNULL(col,0)=0 | 包裹列且混合 NULL 和 0 | 对数值列可比较 col=0 OR col IS NULL 的计划 |
| 可选参数写成 (? IS NULL OR col=?) | 参数组合不同，访问路径可能不稳定 | 用 MyBatis if 生成必要条件，严格保留租户与权限范围 |
| 索引很多但各自只有一列 | 可能只用其中一个，或合并代价过大 | 优先为高频组合比较联合索引，核对单列查询需求 |
| 匹配数据太多、表很小、返回整行 | 二级索引回表成本高 | 缩小返回列或范围，允许合理全扫。没有通用的“超过 30% 就失效”阈值 |
| 刚导入数据、参数倾斜、列间高度相关 | 行数估算偏差可能改变驱动表和索引 | 比较估算与实际，评估更新统计信息和 8.0 直方图，单列直方图无法完整表达多列相关性 |
| ORDER BY ... LIMIT 走有序索引却很慢 | 目标值集中在索引另一端，找到足够记录前过滤了大量行 | 比较过滤优先再排序与等值前缀后接排序键，测试无匹配和冷门状态 |
| 明明有索引却未被选用 | 索引不可见、前缀或表达式不匹配、提示限制、统计偏差、成本选择 | 看 SHOW INDEX、SHOW CREATE TABLE 和 EXPLAIN JSON。必要时在测试会话用 optimizer_trace 或索引提示做对照 |

#### 容易改错的逻辑

- **OR 拆分**。同一笔订单可能同时匹配订单号和交易号。按唯一主键 UNION 去重再取详情，保留每支的租户条件，最后统一排序和分页。直接对展示列 UNION 可能把两笔内容相同的订单合成一笔。
- **NOT IN**。子查询可能有 NULL 时，非匹配行的判断可能得到 UNKNOWN。改成 NOT EXISTS 前明确两侧 NULL 如何处理。
- **时间**。结束日按下一天零点排除，可覆盖 23:59:59.999999。若接口传入精确时刻，先确认含不含端点。TIMESTAMP 应核对连接时区，跨夏令时按业务日历推进。
- **模糊匹配**。参数绑定防止值被当作 SQL 片段。若用户需要按字面搜索百分号和下划线，还要处理 LIKE 的通配符与转义符。

### 5. 慢查询按场景改写

#### 5.1 单表列表与深分页

```sql
-- 第一页不加游标条件。下一页带入上一页末行的完整排序值。
SELECT id, created_at, amount
FROM orders
WHERE tenant_id = 42 AND status = 'PAID'
  AND (created_at < '2026-12-10 09:30:00'
       OR (created_at = '2026-12-10 09:30:00' AND id < 98765))
ORDER BY created_at DESC, id DESC
LIMIT 20;
```

候选索引 (tenant_id, status, created_at, id)。游标时间保留原始精度，排序键应稳定、非空，末尾以唯一键决定顺序。若字段允许 NULL，要为 NULL 段单独设计翻页条件。只用时间可能漏掉同一秒的订单。并发更新排序字段仍会导致漂移，严格一致的导出要设计快照或固定数据版本。只要判断有没有下一页，可取 21 条展示 20 条，用第 20 条作为下一次游标。

业务要求跳到任意页时，可以先在窄索引上取一页主键，再查整行。

```sql
SELECT o.id, o.created_at, o.amount, o.order_no
FROM (
    SELECT id, created_at FROM orders
    WHERE tenant_id = 42 AND status = 'PAID'
    ORDER BY created_at DESC, id DESC
    LIMIT 100000, 20
) AS p JOIN orders AS o ON o.id = p.id
ORDER BY p.created_at DESC, p.id DESC;
```

假定 id 全局唯一，所有影响结果集的条件都在内层。延迟关联可减少宽行回表，但仍跳过十万条索引记录。若原计划已经覆盖，收益可能很小。

#### 5.2 多表关联、子查询与重复访问

| 症状 | 优化思路 | 正确性检查 |
|---|---|---|
| 嵌套循环内表反复全扫 | 缩小外层过滤结果，给内表关联键和过滤条件设置合适索引，查看 loops | 驱动成本取决于过滤后的行数、每次匹配数和行宽。8.0 某些查询使用哈希连接，应看实际计划 |
| 只判断是否有成功支付 | 比较 EXISTS、IN 和原 JOIN 的半连接计划 | JOIN 可能重复订单，存在性判断每个订单最多一次 |
| 每笔订单都查一次最新状态 | 评估 (order_id, changed_at, id) 配合有序 LIMIT 1，批量时比较窗口函数 | 并列时间用唯一键决胜，最大 id 未必是最新时间 |
| 两个一对多表相乘 | 各明细表先按订单聚合，再关联主表 | 3 笔支付 × 2 笔退款会生成 6 行。SUM(DISTINCT amount) 会漏掉同额不同笔 |
| LEFT JOIN 后 WHERE 过滤右表 | 确认是否保留没有匹配的主表记录，再决定右表条件放 ON 还是 WHERE | 两者可能改变结果，COUNT(*) 与 COUNT(右表非空键) 含义不同 |
| 相关子查询、CTE 或派生表慢 | 查看是否被合并、物化、重复执行，尽早下推可等价的过滤条件 | LIMIT、聚合、窗口函数和外连接会限制可下推范围 |
| 用 DISTINCT 消除重复 | 先找出是哪次关联放大行数，必要时按主键去重 | 不要删除业务本来需要的重复明细 |
| UNION 去重成本高 | 分支互斥或允许重复时用 UNION ALL | 核实跨分支重复行和最终 ORDER BY、LIMIT |
| MyBatis N+1 | 一次查一页父记录，再按主键集合分批取子记录并组装 | 检查空集合、顺序、租户隔离、子表总行数及快照一致性 |

```sql
-- 仅需要存在成功支付的订单。假设订单 id 全局唯一。
SELECT o.id
FROM orders AS o
WHERE o.tenant_id = 42
  AND EXISTS (
      SELECT 1 FROM payments AS p
      WHERE p.order_id = o.id AND p.status = 'SUCCESS'
  );
```

子表候选 (order_id, status)。如果从极少量成功支付开始过滤更有利，还可对比 (status, order_id)。IN、EXISTS、JOIN 的优劣取决于语义、优化器转换与实际行数。

#### 5.3 排序、分组、统计和报表

| 场景 | 首选检查或改法 |
|---|---|
| ORDER BY + LIMIT | 等值过滤列接排序列，再接唯一键。若过滤极强，对少量结果 filesort 也可能更快 |
| ORDER BY 表达式或多表字段 | 看能否用原始列排序，评估生成列、收窄排序输入或先选主键。只有排序与过滤语义不变时才可提前 LIMIT |
| ORDER BY RAND() | 大表通常需逐行生成随机值并选择结果。可评估预生成随机键或抽样池，验证抽样偏差 |
| GROUP BY、DISTINCT | 尽可能把普通行级过滤提前至 WHERE，聚合条件留在 HAVING。验证索引顺序和临时表大小。需要顺序显式 ORDER BY |
| MIN、MAX、每组最新一条 | 比较等值前缀后有序读一条、松散索引扫描和窗口函数。时间并列时指定规则 |
| 窗口函数 | 先缩小合法输入，减少排序列和行宽，比较分区键与排序键的索引。截断历史数据可能改变排名和累计值 |
| COUNT(*) 慢 | InnoDB 精确计数依赖可见行。检查分页插件的 COUNT 是否带了多余 JOIN、派生表、排序。COUNT(列) 排除 NULL，COUNT(1) 没有固有优势 |
| SUM 或月报反复扫明细 | 按日、商户、状态预聚合，保留明细对账和重算能力。定义冲正、退款、迟到事件、幂等与截止时间 |
| 返回大字段或大批导出 | 列表和详情分开，避免 SELECT *。按稳定键分批，核实 JDBC 是否真的流式读取，限制并发并避免长事务 |
| 模糊搜索与大范围分析 | 强条件先过滤，必要时引入搜索或分析系统，明确同步延迟、权限、失败回退和结果校验 |

### 6. 写入、事务和锁等待

```sql
-- 有相应权限且视图可用时
SELECT trx_id, trx_mysql_thread_id, trx_started, trx_state, trx_rows_locked
FROM information_schema.innodb_trx ORDER BY trx_started;
SELECT * FROM sys.innodb_lock_waits LIMIT 20;
SELECT * FROM sys.schema_table_lock_waits LIMIT 20;
SHOW ENGINE INNODB STATUS;
```

MySQL 8.0 可进一步查 performance_schema.data_lock_waits、data_locks 和 metadata_locks。MySQL 5.7 可查 information_schema.innodb_lock_waits、innodb_locks。阻塞会话可能已空闲但未提交。普通一致性读通常不会等待行级写锁，仍可能受元数据锁或资源争用影响。

| 症状 | 建议 |
|---|---|
| UPDATE、DELETE 或 FOR UPDATE 扫描很多行 | 用普通 EXPLAIN 检查定位条件，缩小扫描和可能加锁的范围。范围锁行为还取决于隔离级别、索引唯一性和实际访问路径 |
| 热点账户同一行反复更新 | 缩短持锁时间，用有条件的原子更新并核对影响行数。按业务键串行化时保留幂等、顺序和对账 |
| 大事务与长快照 | 移出无关远程调用，监测 undo、历史版本和复制延迟。只有允许部分提交时才按稳定键分批 |
| 死锁 | 保存死锁图，统一多行和多表访问顺序，减少锁范围。对可重试错误回滚后有限退避重试整个事务，避免重复扣款 |
| DDL 阻塞 | 检查长事务持有的元数据锁，评估在线变更能力、磁盘余量、等待上限和回退。在线 DDL 也可能短时申请排他元数据锁 |
| 写入吞吐低 | 看冗余索引、随机主键、唯一检查、外键、触发器、redo 和刷盘。测试批次大小，避免超大事务及超大包 |
| 提交慢 | 区分 SQL 执行和 COMMIT，核实 redo、binlog 刷盘、磁盘延迟、半同步复制与并发提交。不要用降低资金数据持久性换取表面提速 |

### 7. 结合当前项目看四种实际情况

以下 XML 文件均相对仓库目录 `…/src/main/resources/mapper/`。行号来自本次读取的代码。仓库的数据库复原文档是草稿，不能据此判定线上缺索引。

#### 7.1 会员交易的日期条件与排序相冲突

`BpotopMemberTradeMapper.xml` 约第 130–139 行按 DATE_FORMAT(bmt.create_time,...) 过滤，随后按 trade_end_time DESC、create_time DESC 排序。参数名含 TradeEndTime，实际过滤的是 create_time。先保留原来按创建日查询的语义，若产品要按完成日查，另行确认。

```xml
<!-- 以下写法保留按自然日筛选及两端可独立缺省的含义 -->
<if test="startTradeEndTime != null">
  AND bmt.create_time >= DATE(#{startTradeEndTime})
</if>
<if test="endTradeEndTime != null">
  AND bmt.create_time &lt; DATE_ADD(DATE(#{endTradeEndTime}), INTERVAL 1 DAY)
</if>
```

假定传入有效日期且 create_time 为时间类型。也可在 Java 端按统一业务时区算好两个边界并绑定。原排序先保留，若要稳定翻页，再核实 id 唯一性并把 id 加入排序和游标。

设 status、del_flag 均按等值传入。下面是两种互相竞争的方案，分别测试，避免一起直接上线。

| 场景 | 对比的索引 | 重点观察 |
|---|---|---|
| 时间范围很窄，或需要汇总所有匹配记录 | (status, del_flag, create_time) | 能否显著缩小扫描量。列表可能还要排序 |
| 时间范围很宽，只取最近完成的前 20 条 | (status, del_flag, trade_end_time, create_time) | 能否按顺序很快取满一页。若查很早的时间段或没有结果，可能扫描大量记录 |

若 status 或 del_flag 经常缺省，需要按真实请求频率重新安排前缀。若 member_no 仍为中间包含搜索，不能假定它是等值列。汇总分支 selectType == 1 外层对派生表做统计，可将共同 WHERE 提取成 MyBatis sql 片段，列表和统计分别 SELECT。无依赖顺序的聚合可去掉内层排序并只读必要列。优化器可能已经消除排序，需先看计划。回归空集上的 NULL、0 和金额精度。

#### 7.2 会员编号、交易号和姓名搜索

同一 Mapper 约第 100–123 行有 `LIKE '%${tradeNo}%'` 等文本拼接。建议值参数绑定，让搜索规则由业务决定。

```xml
<!-- 三选一 -->
AND bmt.trade_no = #{tradeNo}
AND bmt.trade_no LIKE CONCAT(#{tradeNo}, '%')
AND bmt.trade_no LIKE CONCAT('%', #{tradeNo}, '%')
```

第一种是完整编号查单，第二种是前缀查询，第三种保留包含查询。第三种改善参数处理，普通索引通常仍无法直接按该条件定位。编号有前导零时要按实际字符串类型传参。

#### 7.3 公司交易的动态条件与 IN 列表

`BpotopCompanyTradeMapper.xml` 约第 105–147 行按 dateType 选择 create_time 或 trade_end_time，还支持 member_no 的单值与批量筛选。要分别抓取两种日期列和无日期时的最终 SQL。若常见的是单会员查创建时间，可以先对比 (member_no, create_time)。按完成时间查则单独评估 (member_no, trade_end_time)。两个时间列串在一起通常无法同时服务两种独立范围。

foreach 中的值建议使用 `#{memberNo}`。先处理空列表，特别是列表代表允许访问的会员范围时，空集合应返回空结果。大列表可对比去重、分批和带唯一键的临时表。临时表要在同一物理连接中使用，归还连接池前清理。

#### 7.4 账本月报

`BpotopBookMapper.xml` 约第 211–233 行对 trade_time 做月份格式化过滤，另有按月份分组与排序。过滤条件可改为以下形式，保留原分组口径。

```xml
<if test="yearMonthDate != null">
  AND bb.trade_time >= #{monthStart}
  AND bb.trade_time &lt; #{nextMonthStart}
</if>
```

以上需在参数对象中增加并正确计算两个边界。单会员月报先比较 (member_no, trade_time)，全平台月报则看 trade_time 为首列的访问路径。即使只查一个月，也要保留原分组的空集行为。原 companyName 分支同时用了等值和包含匹配，需核实产品预期后再简化。高频跨年报表可按日汇总，检查日界线、补记与冲正逻辑。

### 8. SQL 之外还要看什么

| 层面 | 证据与动作 |
|---|---|
| 应用与连接池 | 对齐连接获取耗时、活跃数、排队数、超时、SQL 次数和事务时长。排查连接泄漏、持有连接做网络调用、重复重试。扩大连接池可能加剧数据库争用 |
| 网络与对象映射 | 对比数据库执行结束、客户端首行和末行到达、MyBatis 映射及 JSON 序列化时间。减少列数和结果体积，检查跨地域调用 |
| CPU 与内存 | 看高峰 CPU、线程并发、排序和临时表。按并发估算会话内存。不要统一大幅提高 sort_buffer_size 和 join_buffer_size |
| 缓冲池与 I/O | 比较时间窗口内物理读、逻辑读、磁盘延迟、队列、脏页刷写。检查扫描挤出热点数据、备份抢 I/O、内存交换。不能只看全局命中率 |
| 计划漂移 | 比对版本、参数、数据倾斜和统计时间。ANALYZE TABLE 会更新统计并可能改变其他计划，安排受控验证。索引提示适合诊断，长期使用需持续回归 |
| 缓存 | 对重复且能接受短暂过期的读取使用缓存，设计失效、请求合并、空值策略和过期抖动。资金校验以权威事务数据为准 |
| 读写分离 | 报表或可容忍延迟的读取分流至副本。写后立即读、扣款状态确认要有一致性保障，监控复制延迟 |
| 冷热分离与分区 | 大历史表可按保留期归档。分区表用 EXPLAIN 核实裁剪，分区内仍要有索引。MySQL 分区键与所有唯一键的约束需提前评估 |
| 分库分表 | 只有容量或吞吐瓶颈明确时再规划。核实路由键、热点商户、全局唯一、跨分片排序与事务、扩容和迁移成本 |

### 9. 验收与上线

1. 记录原始 SQL 模板、真实参数类型、表结构、现有索引、版本、数据量和典型请求占比。脱敏且保留分布特征。
2. 先在代表性环境建立基线。分别测试只改 SQL、只改索引、合并修改，区分收益来源。
3. 覆盖普通和大商户、热门和稀有状态、一天和一年、无结果、可选条件缺省、首尾页、时间并列、NULL、跨月和并发写入。
4. 比较结果集主键及重复次数、顺序、总数、金额、空值、权限边界和翻页连续性。保持同一数据快照或使用可复现数据。
5. 用相同并发与相近缓存条件重复测量，观察高峰延迟和吞吐。不要在生产清空缓存做实验。实际请求延迟需独立压测，EXPLAIN ANALYZE 本身有测量开销。
6. 上线前评估变更算法、元数据锁、临时空间、备份、回滚成本与复制延迟。先小范围发布并监控其他 SQL 回归，再决定是否清理旧索引。

| 指标 | 优化前 | 优化后 | 判断要点 |
|---|---|---|---|
| 结果与金额 | 待测 | 待测 | 语义一致，业务变更单独验收 |
| 访问路径与扫描量 | 待测 | 待测 | 哪个节点减少了多少工作 |
| 每次调用量与总耗时 | 待测 | 待测 | 排除把一次查询拆成大量小查询 |
| P50、P95、P99、超时率、QPS | 待测 | 待测 | 高峰与典型参数均达业务目标 |
| CPU、物理读、临时表、锁等待 | 待测 | 待测 | 没把瓶颈转移到别处 |
| 写入延迟、存储、复制延迟 | 待测 | 待测 | 额外索引成本可接受 |

**面试复述**　先定位慢在连接、执行、等待还是传输。用慢日志和语句摘要找累计成本和长尾，取实际参数看执行计划。根据扫描行数、回表、排序、关联循环和锁等待选择改写或索引。最后用相同数据与并发验证结果、P99、吞吐及写入成本。

### MySQL 官方参考

- [EXPLAIN 输出字段](https://dev.mysql.com/doc/refman/8.0/en/explain-output.html) · [EXPLAIN ANALYZE](https://dev.mysql.com/doc/refman/8.0/en/explain.html)
- [联合索引](https://dev.mysql.com/doc/refman/8.0/en/multiple-column-indexes.html) · [范围优化](https://dev.mysql.com/doc/refman/8.0/en/range-optimization.html) · [索引条件下推](https://dev.mysql.com/doc/refman/8.0/en/index-condition-pushdown-optimization.html)
- [排序优化](https://dev.mysql.com/doc/refman/8.0/en/order-by-optimization.html) · [分组优化](https://dev.mysql.com/doc/refman/8.0/en/group-by-optimization.html)
- [慢查询日志](https://dev.mysql.com/doc/refman/8.0/en/slow-query-log.html) · [语句摘要](https://dev.mysql.com/doc/refman/8.0/en/performance-schema-statement-summary-tables.html) · [InnoDB 锁](https://dev.mysql.com/doc/refman/8.0/en/innodb-locking.html)

---

## MySQL 关键字与运行原理 {#mysql-keywords}

以 MySQL 8.0.36 和 InnoDB 为基准。按 Ctrl+F 查关键字或组合，例如 GROUP BY、ON DUPLICATE KEY UPDATE、FOR UPDATE。按同一机制或语境归纳为 174 条。已对照 MySQL 8.0.36 的 lex.h 中 SYM 与 SYM_HK 两类宏里 751 个由大写字母、数字及下划线组成的名称。这个数字包含非保留词、兼容词和管理选项。另补常用函数、运算符，未枚举每个函数、优化器提示或所有语法组合。低频管理词按功能族概述。

### 先回答三个问题

1. **结果怎么变**。一个订单有两笔成功支付，JOIN 会产生两行，EXISTS 最多保留这个订单一次，GROUP BY 可以把两行汇成一行，窗口函数可以让两行都带着汇总值。
2. **需要读取多少数据**。WHERE 中的等值可能变成索引定位，ORDER BY 可能直接沿索引读取。按 SUM 排序一般要等各组汇总后才能确定前几名。
3. **怎么确认执行方式**。看 EXPLAIN FORMAT=TREE 的树形计划和 EXPLAIN ANALYZE 的实际行数与循环数。以下 SQL 与记录均为教学示例，未在业务库实测。

#### 同一条 SQL 的两种阅读顺序

写法从 SELECT 开始。理解结果时沿着 FROM 与 JOIN → ON 匹配及外连接补空 → WHERE → GROUP BY 与聚合 → HAVING → 窗口函数 → 输出表达式 → DISTINCT → ORDER BY → LIMIT 与 OFFSET。WITH 定义可引用的查询块。多分支集合运算要分清分支内部和最终全局排序、分页。

执行时，解析器识别词和语法，解析列、别名和类型。优化器按成本变换查询，选择连接顺序、访问路径和算法。执行器按需向下层取行，InnoDB 从索引页定位记录并处理可见性。过滤可边读边做，排序、分组、窗口或物化可能需要暂存输入。关键词与物理算子没有固定的一对一关系。

#### 可复现实验 · 不依赖项目表

以下语句仅用 CTE 构造样本，在 MySQL 8.0.36 可单独粘贴。与真实表的统计信息、索引及物理执行计划不同。

```sql
WITH orders (id, company_id) AS (
    SELECT 1,100 UNION ALL SELECT 2,200 UNION ALL SELECT 3,100
    UNION ALL SELECT 4,100 UNION ALL SELECT 5,100
), payment (id,order_id,status,amount) AS (
    SELECT 101,1,1,80  UNION ALL SELECT 102,1,1,120
    UNION ALL SELECT 103,2,1,900 UNION ALL SELECT 104,3,0,300
    UNION ALL SELECT 105,3,1,300 UNION ALL SELECT 106,4,1,60
    UNION ALL SELECT 107,5,0,500
)
SELECT o.id, SUM(p.amount) AS paid
FROM orders o
JOIN payment p ON p.order_id = o.id
WHERE o.company_id = 100 AND p.status = 1
GROUP BY o.id
HAVING SUM(p.amount) >= 100
ORDER BY paid DESC, o.id
LIMIT 1;
```

- 7 条支付都能关联订单。排除公司 200 的 1 条和失败的 2 条，剩 4 条。
- 订单 1 的两笔款合成 200。订单 3 为 300，订单 4 为 60。HAVING 排除 60，降序取首行，预期结果是 (3, 300)。
- 把查询改为按支付行 WHERE p.amount >= 100 会让订单 1 丢掉 80。这解释了为什么聚合阈值不能直接下推到每一行。
- 保留上述两个 CTE，将主查询换为下一段。订单 5 没有成功支付，COUNT(*) 仍为 1，COUNT(p.id) 为 0。若把 p.status = 1 移到 WHERE，订单 5 会消失。

```sql
SELECT o.id, COUNT(*) AS joined_rows, COUNT(p.id) AS successes,
       COALESCE(SUM(p.amount),0) AS paid
FROM orders o
LEFT JOIN payment p ON p.order_id=o.id AND p.status=1
WHERE o.company_id=100
GROUP BY o.id
ORDER BY o.id;
```

#### 在真实表上验证

```sql
SELECT VERSION();
SELECT WORD, RESERVED FROM INFORMATION_SCHEMA.KEYWORDS ORDER BY WORD;
SHOW INDEX FROM orders;
SHOW INDEX FROM payment;
EXPLAIN FORMAT=TREE
SELECT o.id, p.amount
FROM orders o JOIN payment p ON o.id=p.order_id
WHERE o.company_id=100 AND p.status=1;
```

假设 orders.id 是主键。若企业 100 匹配很少的订单，候选路径为 orders(company_id) 读取主键，逐个用 payment(order_id,status) 查找。若需要避免取金额时回表，再评估 payment(order_id,status,amount)。若全库成功支付极少，也可能从 payment(status,order_id) 出发，按主键回查订单。合适时优化器也可能选择哈希连接。

在允许实际执行的环境把 EXPLAIN FORMAT=TREE 换成 EXPLAIN ANALYZE。先读子节点，再读父节点。Index lookup 代表按键查找，Filter 为后续筛选，Aggregate 进行聚合，Sort 排序，Limit 限制输出。多次循环的 rows 通常是每轮平均输出行数，乘 loops 才接近总输出数。该值不能直接当作底层访问页数。父节点时间包含子节点，不要逐层相加。

### 速查目录

- 01 查询块、表与关联
- 02 条件、表达式与三值逻辑
- 03 分组、窗口、排序与分页
- 04 写数据、导入与导出
- 05 事务、版本与锁
- 06 表结构、约束、索引与分区
- 07 类型、排序规则与时间计算
- 08 执行计划、统计与实例运维
- 09 存储程序、游标、事件和异常
- 10 账户、权限和复制
- 11 引擎专用词、兼容语法和保留形式

下面的示例列包含语法片段和示意写法，省略号代表省去的上下文。管理语句与写语句仅用于理解机制。

### 01 查询块、表与关联

| 关键词或相关词 | 语境 | MySQL 如何处理 |
|---|---|---|
| `SELECT` | `SELECT o.id, p.amount` | 定义输出列和表达式。解析时确定列来自哪张表，规划时只保留所需列。执行时可以从覆盖索引读值，也可回表取值。星号会在解析时展开可见列。 |
| `FROM DUAL` | `FROM orders o` | 建立表、视图、派生表或 CTE 的引用并解析别名。优化器选择访问顺序和路径。只算常量时可省略 FROM，也可写 FROM DUAL。 |
| `AS` | `SUM(p.amount) AS paid` | 给表达式或表命名。列别名通常能在 ORDER BY、GROUP BY、HAVING 中解析，同层 WHERE 看不到 SELECT 才定义的别名。别名本身不复制数据。 |
| `JOIN INNER ON` | `JOIN payment p ON p.order_id=o.id` | 每个匹配对都产生一行。内连接可交换、重排和下推条件。常见实现为外层取一行后内层索引查找，或为一侧建哈希表再用另一侧探测。等值键命中后仍检查残余条件。 |
| `LEFT OUTER` | `LEFT JOIN payment p ON ...` | 保留左侧每一行。右侧成功匹配几条就产生几行，完全不匹配则补一行右侧为 NULL 的记录。ON 决定能否匹配，WHERE 继续筛最终行。拒绝补空行的 WHERE 条件可让优化器化简为内连接。 |
| `RIGHT` | `RIGHT JOIN orders o ON ...` | 对称地保留右表。MySQL 可在准备阶段交换左右操作数，改写为左连接，仍按原查询要求组织输出列。 |
| `CROSS` | `CROSS JOIN sizes` | 无连接条件时输出左右行的所有组合，m 行与 n 行可产生 m×n 行。MySQL 允许 CROSS JOIN 带连接条件，效果可与 INNER JOIN 相同。 |
| `USING` | `JOIN b USING (order_id)` | 按两侧同名列做等值连接，SELECT * 中共用列只展示一次。不同于 ON 后保留两侧同名列的星号展开。 |
| `NATURAL` | `NATURAL LEFT JOIN b` | 自动把两侧同名列作为 USING 列。新增同名列可能悄悄改变匹配条件，没有公共列时要警惕笛卡尔积。 |
| `STRAIGHT_JOIN` | `a STRAIGHT_JOIN b ON ...` | 约束连接顺序，使优化器先读取左侧再访问右侧。作为 SELECT 修饰符也可约束表顺序。可能限制半连接等变换，适合有依据的计划对比。 |
| `LATERAL` | `JOIN LATERAL (SELECT …) x ON TRUE` | 允许派生表依赖它左边的表。关联值变化时可能重新物化结果，适合每个订单取最近一条支付。8.0.14 起支持横向派生表。 |
| `OJ` | `{ OJ a LEFT OUTER JOIN b ON ... }` | ODBC 外连接兼容写法。解析器识别外围标记，实际关联仍按对应 JOIN 执行。 |
| `FULL` | `SHOW FULL PROCESSLIST` | 这里要求显示完整语句。MySQL 8.0.36 没有原生 FULL OUTER JOIN。模拟时可用左连接加仅右侧未匹配行的 UNION ALL，注意重复行。 |
| `WITH RECURSIVE` | `WITH RECURSIVE tree AS (...)` | 普通 CTE 可以合并进外层或物化后复用。递归 CTE 先算初始集，再用上一轮产生的记录继续求值，直到无新行或达到限制。循环关系需显式终止条件。 |
| `TABLE` | `TABLE orders` | 8.0.19 起可独立读取表的可见列，类似 SELECT *。在 CREATE TABLE 中同一个词指明对象种类。 |

### 02 条件、表达式与三值逻辑

| 关键词或相关词 | 语境 | MySQL 如何处理 |
|---|---|---|
| `WHERE` | `WHERE o.company_id=100` | 只有 TRUE 通过，FALSE 和 UNKNOWN 均被过滤。可转成索引定位、在存储引擎用索引记录提前过滤，或取行后由执行器判断。三者可能同时存在。 |
| `AND` | `order_id=7 AND status=1` | 两个条件都真才通过。优化器可拆分条件、推给不同表或拼成多列索引范围。不要依赖从左到右求值来防止表达式报错。 |
| `OR` | `status=0 OR status=1` | 任一为真就通过。同列比较可变成多点范围，跨列可合并索引或全扫。拆成 UNION ALL 时要防止同时满足两支的行被重复输出。 |
| `XOR` | `a XOR b` | 两项真值不同才真，任一为 NULL 时结果为 NULL。通常作为表达式过滤。 |
| `NOT` | `NOT (status=1)` | 反转 TRUE 和 FALSE，保留 UNKNOWN。优化器可做逻辑等价改写。注意 NOT、AND、OR 的优先级，复杂表达式用括号。 |
| `IS NULL UNKNOWN TRUE FALSE` | `x IS NULL、x IS UNKNOWN` | NULL 参与普通比较通常产生 UNKNOWN。IS NULL 可按索引定位，IS TRUE 或 IS FALSE 执行真值测试。MySQL 中 TRUE 与 FALSE 对应数值 1 和 0，IS TRUE 对非零值都成立。 |
| `<=>` | `a <=> b` | NULL 安全等值比较。两侧都为空也匹配，只有一侧为空返回 0。与普通等值关联的结果可能不同。 |
| `BETWEEN` | `amount BETWEEN 10 AND 20` | 在类型一致时等价于同时满足大于等于下界、小于等于上界，可用闭区间扫描。按自然日查时间戳通常用左闭右开范围。 |
| `IN` | `id IN (2,5,8)` | 常量列表可做多个索引点查，或对常量做集合查找。子查询形式可做半连接、物化或相关探测。列表里重复的值不会复制外层行。 |
| `EXISTS` | `WHERE EXISTS (SELECT 1 FROM payment p WHERE p.order_id=o.id)` | 判断子查询能否产出行。符合条件的查询可转半连接，使用首次命中停止、去重、松散扫描或物化。SELECT 1 里的 1 通常不影响存在性。 |
| `NOT IN / NOT EXISTS` | `x NOT IN (1,NULL)` | x=2 时该表达式为 UNKNOWN。NOT EXISTS 只检查有没有匹配行。可空性影响反连接变换，先明确两侧 NULL 的业务含义。 |
| `ANY SOME ALL` | `x > ALL (SELECT amount FROM payment)` | ANY 和 SOME 只需一次比较为真，ALL 要全部为真。空集上 ANY 为假、ALL 为真。可用查找或极值等变换，但要保留空集和 NULL 语义。SELECT ALL 保留重复。 |
| `LIKE ESCAPE` | `code LIKE 'AB%'` | 有固定前缀时可能构造 B+ 树范围再核对完整模式。% 匹配任意长度，_ 匹配一个字符。ESCAPE 指定转义符。排序规则影响大小写和重音。 |
| `REGEXP RLIKE` | `code REGEXP '^AB[0-9]+'` | 两个操作符同义，8.0 采用 ICU 正则。通常要检查候选字符串，可先用等价的必要前缀条件减少输入。 |
| `MATCH AGAINST BOOLEAN EXPANSION` | `MATCH(title) AGAINST ('mysql' IN BOOLEAN MODE)` | 全文索引依靠词项找到文档。布尔模式解析必选、排除等条件。WITH QUERY EXPANSION 用第一轮高相关结果扩充查询再检索，结果受分词器和停用词影响。 |
| `SOUNDS` | `a SOUNDS LIKE b` | 比较两个字符串的 SOUNDEX 编码，偏向英语发音，普通原值索引通常不能直接定位。 |
| `MEMBER OF ARRAY` | `7 MEMBER OF (doc->'$.ids')` | 在 JSON 数组中测试元素，数字 7 与字符串 7 不等同。8.0.17 起，合适的 CAST(... AS ... ARRAY) 多值索引可为同一行的多个元素建索引项。 |
| `CASE WHEN THEN ELSE END` | `CASE WHEN status=1 THEN amount ELSE 0 END` | 依次匹配分支并返回命中值，未命中且无 ELSE 时为 NULL。结果类型会综合各分支确定。常用于条件聚合。 |
| `IF COALESCE` | `COALESCE(p.amount,0)` | COALESCE 返回第一个非 NULL 参数。IF 选择真、假分支，IFNULL 只替换 NULL。放在过滤列上可能妨碍普通索引定位。COALESCE PARTITION 另指缩减哈希分区。 |
| `CAST CONVERT` | `CAST(code AS UNSIGNED)` | 执行数值、时间、字符串等类型转换，CONVERT 也可转换字符集。隐式转换可能改变相等关系并阻碍索引定位。优先让绑定参数与列类型匹配。 |
| `DIV MOD` | `17 DIV 5、17 MOD 5` | 分别求向零截断的整数商及余数。直接对列运算通常需要逐项求值。除零行为还受语句和 SQL 模式影响。 |
| `ROW` | `ROW(a,b)=ROW(1,2)` | 按行构造器比较多个值。大小比较采用字典序，NULL 会影响结果。复合游标分页要核对实际索引使用列。 |

### 03 分组、窗口、排序与分页

| 关键词或相关词 | 语境 | MySQL 如何处理 |
|---|---|---|
| `GROUP BY` | `GROUP BY o.id` | 相同键的输入归一组，维护每组聚合状态。可按索引顺序流式聚合、先排序再聚合或用内部临时表。特定 MIN/MAX 查询可跳过组内大段键。8.0 不保证分组结果有序。 |
| `COUNT` | `COUNT(*)、COUNT(p.id)` | 前者计行，后者跳过表达式为 NULL 的行。COUNT(DISTINCT x) 还要去重。InnoDB 精确计数依赖事务可见性，全表 COUNT(*) 常扫描较窄的二级索引。空集计 0。 |
| `SUM AVG` | `SUM(amount)、AVG(amount)` | SUM 累加非空值。AVG 同时维护和与非空计数。无非空值返回 NULL。精确数值与浮点数采用不同结果类型，金额宜用 DECIMAL。 |
| `MIN MAX` | `MAX(created_at)` | 记录当前极值。前导索引列为常量且后续键有序时可能只读端点，分组极值也可能用松散索引扫描。最大时间与最大 ID 未必来自同一行。 |
| `GROUP_CONCAT SEPARATOR` | `GROUP_CONCAT(id ORDER BY id SEPARATOR ',')` | 每组拼接非空值，内部排序与去重可额外耗费内存，结果受 group_concat_max_len 限制。外层 ORDER BY 不控制组内顺序。 |
| `WITH ROLLUP GROUPING` | `GROUP BY company_id,status WITH ROLLUP` | 按分组前缀增加小计和总计。GROUPING(col) 可区分汇总产生的 NULL 与真实空值。CUBE 语法在此版本未实现。 |
| `HAVING` | `HAVING SUM(p.amount)>=200` | 对每一个组应用条件。引用聚合值时要等组结果可用。只涉及分组键的安全条件有机会提前过滤。没有 GROUP BY 的全局聚合也可使用 HAVING。 |
| `OVER WINDOW PARTITION` | `SUM(amount) OVER (PARTITION BY company_id)` | 窗口计算保留输入行数。先按分区和顺序组织数据，再按窗口求值。WINDOW 命名可重用定义，执行时可能排序或缓冲。窗口 PARTITION 和物理分区是不同概念。 |
| `ROW_NUMBER RANK DENSE_RANK` | `RANK() OVER (ORDER BY amount DESC)` | 并列两行后接第三行，三种编号分别为 1/2/3、1/1/3、1/1/2。ROW_NUMBER 需要唯一决胜列来保证稳定。给 RANK 加唯一列会改变并列语义。 |
| `CUME_DIST PERCENT_RANK NTILE` | `NTILE(4) OVER (ORDER BY amount)` | 累计分布计入所有同值行，百分比排名用 (rank−1)/(分区行数−1)，单行时为 0。NTILE 尽量均匀分桶，大桶在前。常需知道分区总行数。 |
| `LAG LEAD` | `LAG(amount) OVER (ORDER BY id)` | 读分区内相对当前行的前一行或后一行，也可指定偏移和越界默认值。跨行访问可能需要缓冲，不能跨分区取值。 |
| `FIRST_VALUE LAST_VALUE NTH_VALUE` | `LAST_VALUE(amount) OVER w` | 按当前窗口帧取首、尾或第 N 个值。有 ORDER BY 且未显式写帧时，适用帧的函数默认到当前同值组，LAST_VALUE 可能取不到分区末尾。 |
| `ROWS` `RANGE` `UNBOUNDED` `PRECEDING` `CURRENT` `FOLLOWING` | `ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW` | ROWS 按行位置划帧，RANGE 按排序值划帧，同值行可能共享累计结果。UNBOUNDED FOLLOWING 可延伸至分区末尾。没有窗口 ORDER BY 时默认帧为整个分区。 |
| `RESPECT NULLS` | `FIRST_VALUE(x) RESPECT NULLS OVER w` | 默认保留 NULL 的位置。8.0.36 不支持 IGNORE NULLS。GROUPS、EXCLUDE 和 FROM LAST 等标准窗口语法也不可依赖。 |
| `DISTINCT DISTINCTROW` | `SELECT DISTINCT order_id` | 针对最终所选列组合去重，NULL 在此场景可合并。可能借助有序索引、临时表或排序。若同时选了唯一行号通常无法合并重复行。 |
| `ORDER BY ASC DESC` | `ORDER BY paid DESC, id ASC` | 以所有排序键确定输出顺序，键完全相同的行顺序未指定。索引顺序可用时顺序或反向读，否则 filesort。小 LIMIT 可能用优先队列保留前 N，内存不足时可能分段落盘归并。 |
| `LIMIT OFFSET` | `LIMIT 20 OFFSET 10000` | 跳过前 10000 行再取 20 行，等价于 LIMIT 10000,20。下层可按序供数时取满即可停。聚合、去重或排序可能仍要读大量输入。深分页考虑稳定复合游标。 |
| `UNION` | `a UNION ALL b` | ALL 保留两边所有行，满足条件时可直接依次输出。默认 UNION DISTINCT 对整行去重。列按位置对齐并统一类型，全局 ORDER BY 作用于合并结果。 |
| `INTERSECT EXCEPT` | `a EXCEPT b` | 8.0.31 起支持交集和差集。默认去重，ALL 形式分别保留两侧出现次数的较小值或左侧次数减右侧次数且下限为 0。INTERSECT 优先级更高。 |
| `SQL_SMALL_RESULT` `SQL_BIG_RESULT` `SQL_BUFFER_RESULT` | `SELECT SQL_BUFFER_RESULT ...` | 前两个修饰符向优化器提示分组或去重的结果规模，影响临时表或排序策略。BUFFER_RESULT 要求先缓冲结果，有额外存储成本。 |
| `SQL_CALC_FOUND_ROWS SQL_NO_CACHE` | `SELECT SQL_CALC_FOUND_ROWS ... LIMIT 20` | 前者计算忽略 LIMIT 的命中总数，会妨碍提前停止，自 8.0.17 已弃用。SQL_NO_CACHE 在移除查询缓存的 8.0 无实际缓存控制效果。 |

### 04 写数据、导入与导出

| 关键词或相关词 | 语境 | MySQL 如何处理 |
|---|---|---|
| `INSERT INTO VALUES VALUE` | `INSERT INTO payment(order_id,amount) VALUES (7,20)` | 构造行、做类型和默认值处理并检查约束。InnoDB 插入聚簇索引并维护二级索引，产生事务日志。INSERT ... SELECT 的数据来自查询。VALUES ROW(...) 还可独立构造行集。 |
| `ON DUPLICATE KEY UPDATE` | `INSERT ... ON DUPLICATE KEY UPDATE ...` | 插入触发主键或唯一键冲突时，尝试更新冲突的旧行。多唯一键冲突时要核对更新对象，自增值也可能产生空洞。 |
| `IGNORE` | `INSERT IGNORE ...` | 部分可忽略错误被降为警告，可能跳过行或修正值。结果应检查影响行数和 SHOW WARNINGS。IGNORE INDEX 则限制候选索引。 |
| `REPLACE` | `REPLACE INTO ...` | 按插入语义处理唯一键冲突，效果相当于删除冲突行再插入，可能影响多个旧行、级联、触发器和默认值。存储引擎在等价时能优化实现。 |
| `UPDATE SET` | `UPDATE account SET balance=balance-20 WHERE id=7 AND balance>=20` | 按访问路径寻找并锁定记录，判断条件，修改聚簇记录及受影响的二级索引，记录 undo 和 redo。并发扣款要核对影响行数。单表 SET 赋值通常从左到右。 |
| `DELETE` | `DELETE FROM payment WHERE id=8` | 按条件定位并加锁，InnoDB 对记录做删除标记。旧版本不再被需要时由 purge 清理。可回滚，删除行不保证立即缩小数据文件。 |
| `TRUNCATE` | `TRUNCATE TABLE staging` | 按 DDL 路径清空整表，InnoDB 通常重建表并重置自增计数，不逐行触发 DELETE 触发器。会隐式提交，受外键限制。 |
| `LOAD DATA INFILE LOCAL XML` | `LOAD DATA LOCAL INFILE ...` | 按输入格式解析记录、转换并写入表。LOCAL 从客户端传文件，否则由服务器读取。LOAD XML 按 XML 行映射。字符集、约束和错误处理会影响结果。 |
| `FIELDS` `LINES` `TERMINATED` `ENCLOSED` `ESCAPED` `OPTIONALLY` `STARTING` | `FIELDS TERMINATED BY ','` | 定义字段分隔、包围字符、转义及行首行尾识别。解析器据此分割文本。OPTIONALLY ENCLOSED 用于区分导出时哪些字段需加引号。 |
| `OUTFILE DUMPFILE FILE` | `SELECT ... INTO OUTFILE ...` | 服务器写文件。OUTFILE 按字段和行格式导出，DUMPFILE 写单行原始值。受 FILE 权限和 secure_file_priv 等约束。SELECT ... INTO 变量则要求至多一行。 |
| `LOW_PRIORITY` `HIGH_PRIORITY` `CONCURRENT` `DELAYED` `QUICK` | `INSERT HIGH_PRIORITY ...` | 优先级和并发插入主要针对表锁引擎。DELAYED 在 8.0 不提供延迟写入，DELETE QUICK 针对 MyISAM 索引叶节点整理，不能用来缩短 InnoDB 行锁等待。 |

### 05 事务、版本与锁

| 关键词或相关词 | 语境 | MySQL 如何处理 |
|---|---|---|
| `BEGIN START TRANSACTION WORK` | `START TRANSACTION` | 开始显式事务。开启 autocommit 时普通独立 DML 通常各自提交。存储程序里的 BEGIN ... END 是语句块，事务起点与一致性快照建立时点可能不同。 |
| `CONSISTENT SNAPSHOT ONLY READ WRITE` | `START TRANSACTION WITH CONSISTENT SNAPSHOT` | InnoDB 在 REPEATABLE READ 可立即建立一致性视图。READ ONLY 限制持久表写入并可减少事务开销，READ WRITE 允许读写。普通快照读和锁定读的可见性规则不同。 |
| `ISOLATION` `LEVEL` `UNCOMMITTED` `COMMITTED` `REPEATABLE` `SERIALIZABLE` | `SET TRANSACTION ISOLATION LEVEL READ COMMITTED` | READ UNCOMMITTED 允许脏读。READ COMMITTED 每次一致性读获取新快照。默认 REPEATABLE READ 通常沿用首次一致性读的快照。SERIALIZABLE 在关闭自动提交时可把普通读转成共享锁定读。 |
| `FOR` `UPDATE` `FOR` `SHARE` `LOCK` `IN` `SHARE` `MODE` | `SELECT ... FOR UPDATE` | 锁定读按较新的可用版本读取并对索引记录加锁。FOR UPDATE 取排他锁，FOR SHARE 或旧式 LOCK IN SHARE MODE 取共享锁。RR 下范围搜索可能有间隙锁。跨语句保护需显式事务。 |
| `NOWAIT SKIP LOCKED` | `FOR UPDATE SKIP LOCKED` | 遇到冲突行锁，NOWAIT 立即报错，SKIP LOCKED 跳过该行。适合任务领取，但结果集可能不完整。元数据锁等其他等待仍可能发生。 |
| `COMMIT CHAIN RELEASE` | `COMMIT AND CHAIN` | 结束并提交事务，释放事务持有的锁。InnoDB 协调 redo 和启用的 binlog，持久化受刷盘策略影响，数据页可稍后写回。CHAIN 续开事务，RELEASE 可断开连接。 |
| `ROLLBACK SAVEPOINT TO` | `ROLLBACK TO SAVEPOINT s` | 利用 undo 撤销未提交的行修改。回到保存点保留事务和更早的工作，部分锁仍可能保留。RELEASE SAVEPOINT 只删除标记，不能撤销已经隐式提交的 DDL。 |
| `LOCKS TABLES UNLOCK` | `LOCK TABLES ... READ` | 显式表锁在会话范围内限制并发，UNLOCK TABLES 释放。与 InnoDB 自动加的行锁、意向锁及 Server 的元数据锁不同，注意隐式提交。 |
| `XA` `XID` `SUSPEND` `MIGRATE` `RESUME` `PHASE` `RECOVER` | `XA START ... 到 XA PREPARE、XA COMMIT` | 外部协调器用事务标识管理分支。准备后资源可能继续被占用，RECOVER 枚举已准备分支。ONE PHASE 用于满足条件的一阶段提交。一些分支挂起、迁移、恢复选项仅兼容语法，不能假定均实现。 |

### 06 表结构、约束、索引与分区

| 关键词或相关词 | 语境 | MySQL 如何处理 |
|---|---|---|
| `CREATE DATABASE SCHEMA` | `CREATE DATABASE demo` | 创建逻辑数据库并记录默认字符集等元数据。SCHEMA 在 MySQL 中是 DATABASE 的同义词。IF NOT EXISTS 只处理存在性，不校验已有定义一致。 |
| `CREATE TABLE TEMPORARY` | `CREATE TEMPORARY TABLE t (...)` | 普通表登记数据字典并分配所需存储结构。显式临时表仅当前会话可见，连接断开自动清理。临时表建删通常不隐式提交，但其创建和删除本身也不能回滚。 |
| `ALTER` `ADD` `DROP` `MODIFY` `CHANGE` `RENAME` `COLUMN` `FIRST` `AFTER` | `ALTER TABLE t ADD COLUMN flag INT` | 修改结构。ADD 增加，DROP 删除，MODIFY 改定义，CHANGE 可同时改名，RENAME 改名，FIRST/AFTER 控制列位置。DROP TABLE 删除整表定义和数据。普通 DDL 通常隐式提交。 |
| `ALGORITHM NONE SHARED EXCLUSIVE` | `ALGORITHM=INSTANT、INPLACE、COPY` | INSTANT 仅改元数据等少量信息，INPLACE 也可能重建表，COPY 复制数据。LOCK=NONE 允许并发 DML 的前提是该操作支持，仍需元数据锁。原子 DDL 保证故障一致性，不等于能由用户回滚。 |
| `PRIMARY KEY UNIQUE` | `PRIMARY KEY(id)` | InnoDB 主键组织聚簇索引。未定义主键时找首个合适的非空唯一键，再无则生成隐藏行 ID。UNIQUE 写入时检查重复，可空唯一键允许多个 NULL。KEY 常作 INDEX 同义词。 |
| `INDEX INDEXES KEYS BTREE` | `CREATE INDEX ix ON t(a,b)` | 普通 InnoDB 索引以 B+ 树按键排序。二级叶保存定位聚簇记录所需的键，查询列齐全时通常可覆盖。建索引可能扫描、排序现有记录，并增加后续写入维护量。 |
| `FORCE USE IGNORE` | `USE INDEX (ix)` | USE 缩小候选集，IGNORE 排除指定索引，FORCE 还提高全扫估算成本。无法提供有效访问路径时仍可能全扫。单独 USE db 切换默认库。 |
| `VISIBLE INVISIBLE` | `ALTER INDEX ix INVISIBLE` | 不可见索引默认不参与计划选择，但仍维护、占空间且执行唯一性检查。不可见列默认不出现在星号列表，可显式引用。 |
| `FULLTEXT PARSER` | `FULLTEXT(title) WITH PARSER ngram` | 通过分词器建立倒排索引，查询由词项回查文档。中文 ngram 的切分粒度会影响召回和索引大小。 |
| `SPATIAL RTREE SRID` | `SPATIAL INDEX(location)` | 空间索引用 R 树组织最小外包矩形，先筛候选再验证空间关系。列的空间参考系约束影响优化器能否用该索引。 |
| `FOREIGN REFERENCES CONSTRAINT` | `FOREIGN KEY(order_id) REFERENCES orders(id)` | InnoDB 借助索引核对父子行，写入时检查引用关系并可能锁定相关记录。CONSTRAINT 为约束命名。外键检查通常即时发生。 |
| `CASCADE RESTRICT NO ACTION` | `ON DELETE CASCADE` | 父行删除或键值变化时，CASCADE 传播变更，SET NULL 需要可空子列。InnoDB 中 RESTRICT 与 NO ACTION 通常立即阻止留下无效引用的变更。 |
| `CHECK ENFORCED` | `CHECK (amount>0)` | 8.0.16 起真正执行 CHECK。写入时表达式为 FALSE 违反约束，UNKNOWN 可通过。要排除 NULL 另加 NOT NULL。NOT ENFORCED 仅保留定义。 |
| `DEFAULT AUTO_INCREMENT SERIAL` | `id BIGINT AUTO_INCREMENT` | 省略列时取默认值。自增列由引擎分配标识，并发、失败、回滚都可能留下空号。SERIAL 是 BIGINT UNSIGNED NOT NULL AUTO_INCREMENT UNIQUE 的别名。 |
| `GENERATED ALWAYS VIRTUAL STORED` | `amount DECIMAL(18,2) GENERATED ALWAYS AS (...) STORED` | 虚拟生成列通常读时求值，存储生成列在写入时计算并保存。虚拟列的二级索引也需维护计算后的键。函数索引由隐藏的虚拟生成列支持。 |
| `VIEW` `MERGE` `TEMPTABLE` `UNDEFINED` `CASCADED` | `CREATE VIEW v AS SELECT ...` | 普通视图保存定义。MERGE 尝试合并查询块，TEMPTABLE 物化，UNDEFINED 交给服务器选择。WITH LOCAL 或 CASCADED CHECK OPTION 决定写入视图时检查哪些层级的条件。 |
| `PARTITIONING` `PARTITIONS` `SUBPARTITION` `SUBPARTITIONS` `HASH` `LINEAR` `LIST` `LESS` `THAN` `MAXVALUE` | `PARTITION BY RANGE (...)` | RANGE 用小于上界分段，MAXVALUE 兜底，LIST 按枚举值，HASH 按表达式，KEY 由服务器散列。LINEAR 改变映射。可先做分区裁剪再访问分区内索引。物理子分区可进一步划分。 |
| `REORGANIZE` `EXCHANGE` `WITHOUT` `VALIDATION` `REMOVE` `REBUILD` | `ALTER TABLE ... EXCHANGE PARTITION ...` | 重组会改变分区边界并可能搬动数据。交换把分区与匹配结构的独立表互换。跳过校验须自行保证行属于目标分区。REMOVE PARTITIONING 保留数据并取消分区，REBUILD 重建。 |
| `ENGINE` `ENGINES` `STORAGE` `COLUMN_FORMAT` `ENGINE_ATTRIBUTE` | `ENGINE=InnoDB` | 选定存储引擎，决定索引、事务和存储能力。列格式、介质及引擎扩展属性依赖引擎实现，不能假定所有选项对 InnoDB 生效。 |
| `ROW_FORMAT` `COMPACT` `REDUNDANT` `COMPRESSED` `DYNAMIC` `FIXED` | `ROW_FORMAT=DYNAMIC` | 行格式决定页内布局及长字段溢出行为。DYNAMIC 可把长列大部分内容放到页外。COMPACT、REDUNDANT 是较老布局，COMPRESSED 使用压缩页，FIXED 主要针对其他引擎。 |
| `KEY_BLOCK_SIZE` `COMPRESSION` `ENCRYPTION` `PAGE` `BLOCK` | `COMPRESSION='zlib'` | 压缩页、透明页压缩与表空间加密工作在不同层次。块大小影响压缩和页布局。支持情况取决于表空间、文件系统、引擎与密钥服务。 |
| `TABLESPACE` `DATAFILE` `AUTOEXTEND_SIZE` `INITIAL_SIZE` `MAX_SIZE` `EXTENT_SIZE` `DIRECTORY` `DISK` | `CREATE TABLESPACE ...` | 表空间承载数据与索引页。文件、初始尺寸、扩展步长和目录选项控制物理分配，其中部分选项仅适用于特定引擎。 |
| `UNDO` `UNDOFILE` `LOGFILE` `REDO_BUFFER_SIZE` `UNDO_BUFFER_SIZE` | `CREATE UNDO TABLESPACE ...` | InnoDB 的 undo 支持回滚与一致性读，redo 支持崩溃恢复。LOGFILE GROUP、UNDOFILE 和部分缓冲区建表选项属于 NDB 语法，不能据此调节 InnoDB。 |

### 07 类型、排序规则与时间计算

| 关键词或相关词 | 语境 | MySQL 如何处理 |
|---|---|---|
| `TINYINT` `INT1` `SMALLINT` `INT2` `MEDIUMINT` `MIDDLEINT` `INT3` `INT` `INTEGER` `INT4` `BIGINT` `INT8` | `BIGINT UNSIGNED` | 整数按 1、2、3、4、8 字节存放，INT 后面的数字别名指字节数。主键越宽，每棵 InnoDB 二级索引的主键部分也可能越大。 |
| `BIT` `BOOL` `BOOLEAN` `SIGNED` `UNSIGNED` `ZEROFILL` | `BOOLEAN、BIT(8)` | BOOL 和 BOOLEAN 是 TINYINT(1) 的别名，不能自行强制值域仅 0/1。BIT 存位串，符号属性改变值域和运算规则。ZEROFILL 是已弃用的补零显示属性。 |
| `DEC` `DECIMAL` `NUMERIC` `FLOAT` `FLOAT4` `DOUBLE` `FLOAT8` `REAL` `PRECISION` | `DECIMAL(18,2)` | DECIMAL 使用压缩十进制表示精确数值。FLOAT、DOUBLE 是二进制近似数。REAL 受 REAL_AS_FLOAT 模式影响。比较、求和和舍入精度随类型变化。 |
| `CHAR` `CHARACTER` `VARCHAR` `VARCHARACTER` `VARYING` `NATIONAL` `NCHAR` `NVARCHAR` `ASCII` `UNICODE` `BYTE` | `VARCHAR(64)` | 字符列受字符集和排序规则控制。CHAR 有固定字符长度和填充语义，VARCHAR 保存变长值和长度。NATIONAL、ASCII、UNICODE 等为字符集简写或兼容形式，BYTE 可指定二进制属性。 |
| `BINARY` `VARBINARY` `BLOB` `TINYBLOB` `MEDIUMBLOB` `LONGBLOB` `LONG` `TEXT` `TINYTEXT` `MEDIUMTEXT` `LONGTEXT` | `VARBINARY(32)、TEXT` | 二进制串按字节比较，TEXT 按字符排序规则比较。BINARY(n) 会补零字节。长值可放页外，读取全值会增加 I/O。TINY、MEDIUM、LONG 系列有不同长度上限。 |
| `ENUM SET` | `ENUM('new','paid')` | ENUM 将成员编码为序号，默认依定义顺序排序。SET 类型可把多个成员编码为位集合。SET 语句另用于赋值。 |
| `CHARSET` `COLLATE` `COLLATION` `WEIGHT_STRING` `NAMES` | `SET NAMES utf8mb4` | 字符集决定编码，排序规则决定比较、排序、分组和唯一性。SET NAMES 影响连接字符集转换。WEIGHT_STRING 可观察比较权重，8.0.23 起弃用。 |
| `LEADING BOTH TRAILING` | `TRIM(LEADING '0' FROM code)` | 分别控制从首端、两端或末端重复去掉指定片段。对列逐行裁剪会改变原有搜索键。 |
| `DATE` `DATETIME` `TIME` `TIMESTAMP` `YEAR` `ZONE` | `TIMESTAMP(6)` | DATE 存日期，DATETIME 存日历值，TIMESTAMP 写入与读取按会话时区和 UTC 转换。TIME 也可表示时长，YEAR 保存年份。时区会影响日期边界。 |
| `CURRENT_DATE` `CURRENT_TIME` `CURRENT_TIMESTAMP` `LOCALTIME` `LOCALTIMESTAMP` `UTC_DATE` `UTC_TIME` `UTC_TIMESTAMP` | `CURRENT_TIMESTAMP(6)` | 当前时间类通常在同一语句中稳定。LOCALTIME 与 LOCALTIMESTAMP 是 NOW 的同义形式，UTC 系列按协调世界时返回。 |
| `INTERVAL` `TIMESTAMPADD` `TIMESTAMPDIFF` `GET_FORMAT` | `TIMESTAMPDIFF(DAY,a,b)` | 按指定单位加减或计算完整间隔。月末加月可能调整到目标月末。GET_FORMAT 返回格式字符串。按天查索引列时优先把换算放在边界参数侧。 |
| `MICROSECOND` `SECOND` `MINUTE` `HOUR` `DAY` `WEEK` `MONTH` `QUARTER` `YEAR` | `INTERVAL 1 MONTH` | 单一时间单位，按函数语境决定日历运算或提取含义。自然月长度不固定，不能一律换成 30 天。 |
| `DAY_HOUR` `DAY_MICROSECOND` `DAY_MINUTE` `DAY_SECOND` `HOUR_MICROSECOND` `HOUR_MINUTE` `HOUR_SECOND` `MINUTE_MICROSECOND` `MINUTE_SECOND` `SECOND_MICROSECOND` `YEAR_MONTH` | `INTERVAL '1-2' YEAR_MONTH` | 复合单位决定如何把输入字符串拆为多个时间分量，再执行日期计算。示例表示一年两个月。 |
| `SQL_TSI_SECOND` `SQL_TSI_MINUTE` `SQL_TSI_HOUR` `SQL_TSI_DAY` `SQL_TSI_WEEK` `SQL_TSI_MONTH` `SQL_TSI_QUARTER` `SQL_TSI_YEAR` | `TIMESTAMPADD(SQL_TSI_DAY,1,d)` | ODBC 兼容时间单位，与相应普通单位共用函数计算逻辑。 |
| `JSON` `JSON_VALUE` `RETURNING` `EMPTY` `ERROR` | `JSON_VALUE(doc,'$.id' RETURNING UNSIGNED)` | JSON 以二进制格式保存。路径取标量后按 RETURNING 转型。ON EMPTY、ON ERROR 分别控制路径无值和求值错误。这里的 RETURNING 不代表支持通用 DML RETURNING。 |
| `JSON_TABLE` `NESTED` `PATH` `ORDINALITY` `COLUMNS` | `JSON_TABLE(doc,'$[*]' COLUMNS (...))` | 把 JSON 路径匹配项展开为关系行，列定义确定类型和取值方式。NESTED PATH 继续展开子项，FOR ORDINALITY 生成序号。展开后要留意行数放大。 |
| `GEOMETRY` `GEOMCOLLECTION` `GEOMETRYCOLLECTION` `POINT` `LINESTRING` `POLYGON` `MULTIPOINT` `MULTILINESTRING` `MULTIPOLYGON` | `POINT SRID 4326` | 点、线、面及其多对象和集合类型限制可存几何对象。空间函数按几何表示和空间参考系求值。 |

### 08 执行计划、统计与实例运维

| 关键词或相关词 | 语境 | MySQL 如何处理 |
|---|---|---|
| `EXPLAIN DESCRIBE FORMAT EXTENDED` | `EXPLAIN FORMAT=TREE SELECT ...` | 普通 EXPLAIN 展示计划估算。TREE 看算子依赖，JSON 可看使用键列和残余条件。DESCRIBE 表名显示列定义。旧版 EXTENDED 的扩展信息在现代版本通常已内置。 |
| `ANALYZE HISTOGRAM BUCKETS` | `EXPLAIN ANALYZE SELECT ...` | 8.0.18 起实际执行并记录算子时间、行数、循环数。ANALYZE TABLE 则更新统计信息。UPDATE HISTOGRAM 根据指定桶数估计列分布，可能改变后续计划。 |
| `SHOW` `DATABASES` `SCHEMAS` `ENGINES` `TABLES` `INDEXES` `KEYS` `VARIABLES` `STATUS` | `SHOW SESSION STATUS` | 从字典、配置或运行时计数器读取信息。VARIABLES 看参数，STATUS 看活动指标，SHOW INDEX 的 Cardinality 是估算。SHOW CREATE TABLE 可核实当前定义。 |
| `PROCESS` `PROCESSLIST` `KILL` `CONNECTION` `QUERY` | `SHOW FULL PROCESSLIST` | 从活动线程看执行状态与耗时。PROCESS 影响可见范围。KILL QUERY 请求中断语句，KILL CONNECTION 结束会话，回滚可能继续耗时。 |
| `PROFILE` `PROFILES` `CPU` `IO` `IPC` `MEMORY` `CONTEXT` `SWITCHES` `SWAPS` `FAULTS` `BLOCK` | `SHOW PROFILE CPU, BLOCK IO` | 旧式会话性能剖析用阶段时间及系统计数观察 CPU、上下文切换、换页等。已弃用，优先查 Performance Schema 的 statements、stages 和 waits。 |
| `STATS_AUTO_RECALC` `STATS_PERSISTENT` `STATS_SAMPLE_PAGES` `OPTIMIZER_COSTS` | `STATS_PERSISTENT=1` | 控制 InnoDB 统计自动重算、持久化和采样页数。FLUSH OPTIMIZER_COSTS 重新读取优化器成本表，新会话可使用更新后的成本。 |
| `CHECKSUM` `TABLE_CHECKSUM` `OPTIMIZE` `REPAIR` `FAST` `MEDIUM` `CHANGED` `UPGRADE` `USE_FRM` | `CHECK TABLE t、OPTIMIZE TABLE t` | CHECK 检查对象，CHECKSUM 计算或读取校验值。OPTIMIZE 对普通 InnoDB 表常走重建和统计更新路径。REPAIR 和部分检查级别主要针对 MyISAM 等，不能用于通用 InnoDB 修复。 |
| `CACHE` `FLUSH` `RELOAD` `NO_WRITE_TO_BINLOG` `EXPORT` | `FLUSH TABLES ... FOR EXPORT` | 根据对象刷新日志、表缓存或统计等。FOR EXPORT 为可传输表空间建立一致的导出状态。RELOAD 是相关权限。NO_WRITE_TO_BINLOG 对支持的管理语句抑制写入 binlog。CACHE INDEX 主要针对 MyISAM。 |
| `GLOBAL SESSION PERSIST PERSIST_ONLY` | `SET SESSION ...` | SESSION 改当前连接。GLOBAL 改实例运行值，许多会话变量仅在新建连接时继承。PERSIST 同时持久化，PERSIST_ONLY 写入持久配置而不立即修改运行值。 |
| `PREPARE EXECUTE DEALLOCATE` | `PREPARE s FROM ...` | 服务端保存预处理语句。EXECUTE 绑定值并执行，元数据变化时可能重新准备。参数标记不能替换表名或排序方向。DEALLOCATE PREPARE 释放会话资源。 |
| `GENERAL` `SLOW` `LOGS` `BINLOG` `PURGE` `ROTATE` | `SHOW BINARY LOGS` | 通用日志记录接收的操作，慢日志记录达到条件的已完成语句，binlog 记录用于复制和恢复的事件。PURGE 影响历史日志可用性，ROTATE 也用于密钥轮换等管理上下文。 |
| `RESOURCE VCPU THREAD_PRIORITY SYSTEM` | `CREATE RESOURCE GROUP ...` | 资源组为线程配置 CPU 亲和性和优先级，SYSTEM 指系统线程类别。能力受平台与权限影响。 |
| `CLONE` `INSTANCE` `BACKUP` `RESTART` `SHUTDOWN` `KEYRING` | `LOCK INSTANCE FOR BACKUP` | 实例备份锁限制影响物理备份的操作。Clone 插件复制实例数据，重启或关闭作用于服务器。密钥环提供密钥存储。此类管理词不参与行过滤。 |
| `PLUGIN` `PLUGINS` `PLUGIN_DIR` `COMPONENT` `INSTALL` `UNINSTALL` `SONAME` | `SHOW PLUGINS` | 插件或组件扩展服务器能力，安装和卸载会改变实例可用功能。SONAME 标识动态库，目录和权限受实例配置约束。 |
| `SECONDARY` `SECONDARY_ENGINE` `SECONDARY_ENGINE_ATTRIBUTE` `SECONDARY_LOAD` `SECONDARY_UNLOAD` | `ALTER TABLE ... SECONDARY_LOAD` | 辅助引擎选项定义查询卸载目标、属性与加载状态。需部署相应引擎，普通 InnoDB 二级索引不经过此流程。 |
| `IMPORT DISCARD` | `ALTER TABLE ... IMPORT TABLESPACE` | 表空间导入或分离影响物理数据文件与表定义的关联，依赖结构兼容性。DISCARD 有数据丢失风险，另有账户丢弃旧密码等语境。 |

### 09 存储程序、游标、事件和异常

| 关键词或相关词 | 语境 | MySQL 如何处理 |
|---|---|---|
| `PROCEDURE` `FUNCTION` `ROUTINE` `CALL` `INOUT` `OUT` `RETURNS` `RETURN` `LANGUAGE` `SQL` | `CALL settle(7)` | CALL 运行存储过程，IN、OUT、INOUT 分别传入、传出或双向传递。函数声明返回类型并用 RETURN 返回值。放在逐行表达式中的函数可能被反复调用。 |
| `DETERMINISTIC` `CONTAINS` `MODIFIES` `READS` | `READS SQL DATA` | 例程声明描述相同输入的确定性与数据读写特性，影响例程创建、复制等判断。服务器不会据此自动缓存所有结果，声明也不能替代实现审查。 |
| `DECLARE` `ELSEIF` `WHILE` `LOOP` `REPEAT` `UNTIL` `ITERATE` `LEAVE` `DO` | `REPEAT ... UNTIL ... END REPEAT` | DECLARE 建立局部变量等。IF/ELSEIF 选择语句块。WHILE 先判条件，REPEAT 后判。ITERATE 继续下一轮，LEAVE 退出标签块，DO 可执行表达式并丢弃结果集。 |
| `CURSOR` `OPEN` `FETCH` `CLOSE` `ASENSITIVE` `INSENSITIVE` `SENSITIVE` | `FETCH cur INTO v` | 存储程序游标只读、向前、asensitive。OPEN 准备结果，FETCH 逐行赋值，CLOSE 释放。不能假定能反向滚动或保证底层修改可见。另两种敏感性声明并非可选实现。 |
| `HANDLER` `CONDITION` `CONTINUE` `EXIT` `FOUND` `SQLEXCEPTION` `SQLWARNING` `SQLSTATE` | `DECLARE CONTINUE HANDLER FOR NOT FOUND ...` | 条件处理器由错误类别或状态码触发。CONTINUE 继续，EXIT 离开声明块。NOT FOUND 可处理游标耗尽。独立 HANDLER 语句另可用存储引擎接口取行。 |
| `SIGNAL` `RESIGNAL` `GET` `DIAGNOSTICS` `STACKED` `MESSAGE_TEXT` `MYSQL_ERRNO` `RETURNED_SQLSTATE` `NUMBER` `ROW_COUNT` `ERRORS` `WARNINGS` | `GET DIAGNOSTICS n = ROW_COUNT` | SIGNAL 抛出条件，RESIGNAL 在处理器中继续传播。诊断区保存条件数、影响行数、状态码、错误号和消息。STACKED 读取进入处理器时保存的诊断信息。 |
| `CATALOG_NAME` `CLASS_ORIGIN` `COLUMN_NAME` `CONSTRAINT_CATALOG` `CONSTRAINT_NAME` `CONSTRAINT_SCHEMA` `CURSOR_NAME` `SCHEMA_NAME` `SUBCLASS_ORIGIN` `TABLE_NAME` | `GET DIAGNOSTICS CONDITION 1 ...` | 条件诊断项标识来源、列、约束、游标、库和表等。可用值取决于错误来源，部分字段可能为空。 |
| `TRIGGER` `TRIGGERS` `BEFORE` `EACH` `OLD` `NEW` `FOLLOWS` `PRECEDES` | `BEFORE UPDATE ON t FOR EACH ROW` | 触发器按受影响行触发。OLD 是旧值，NEW 是新值。BEFORE 可按规则修改 NEW，AFTER 在行操作后但仍在该事务内执行。FOLLOWS 和 PRECEDES 指定同类触发器次序。 |
| `EVENT` `EVENTS` `SCHEDULE` `EVERY` `STARTS` `ENDS` `AT` `PRESERVE` `COMPLETION` `ENABLE` `DISABLE` | `ON SCHEDULE EVERY 1 DAY` | 事件调度器按指定时刻或周期执行语句。STARTS、ENDS 限定区间，ON COMPLETION PRESERVE 决定执行期结束后是否保留定义。启用调度器和事件后才会自动运行。 |

### 10 账户、权限和复制

| 关键词或相关词 | 语境 | MySQL 如何处理 |
|---|---|---|
| `USER` `ACCOUNT` `HOST` `IDENTIFIED` `AUTHENTICATION` `CURRENT_USER` | `CURRENT_USER()` | 账户由用户名与主机部分共同标识。认证插件核实身份，权限检查使用生效账户。在定义者上下文中 CURRENT_USER 可返回对象定义者，与客户端连接身份不同。 |
| `GRANT` `GRANTS` `REVOKE` `PRIVILEGES` `ROLE` `USAGE` `PROXY` `SUPER` `ADMIN` `OPTION` | `SHOW GRANTS` | 授权与撤权影响账户或角色的允许操作。角色需生效才贡献权限。USAGE 不新增对象权限，PROXY 涉及代理身份。GRANT OPTION 允许转授相应权限，ADMIN OPTION 作用于角色。 |
| `DEFINER INVOKER SECURITY` | `SQL SECURITY INVOKER` | 视图及例程可按调用者或定义者的权限访问底层对象。触发器和事件使用定义者上下文。 |
| `PASSWORD` `EXPIRE` `NEVER` `RETAIN` `HISTORY` `REUSE` `RANDOM` `FAILED_LOGIN_ATTEMPTS` `PASSWORD_LOCK_TIME` | `ALTER USER ...` | 账户选项管理口令过期、重用历史、随机生成、双口令过渡和失败后临时锁定。对登录及凭证变更起作用。 |
| `FACTOR` `INITIAL` `REGISTRATION` `INITIATE` `FINISH` `CHALLENGE_RESPONSE` `UNREGISTER` `GENERATE` | `多因素认证` | 注册过程在账户与认证插件之间建立认证因素，初始身份验证和挑战应答依插件而定。它们不属于 SELECT 计划。 |
| `SSL` `TLS` `X509` `REQUIRE` `CIPHER` `ISSUER` `SUBJECT` | `REQUIRE X509` | 账户可要求加密连接、受信任客户端证书、指定颁发者、主体或加密套件。条件在认证连接时核对。 |
| `MAX_CONNECTIONS_PER_HOUR` `MAX_QUERIES_PER_HOUR` `MAX_UPDATES_PER_HOUR` `MAX_USER_CONNECTIONS` `USER_RESOURCES` | `账户资源上限` | 分别限制单位时间内连接、语句、修改语句次数及并发连接。FLUSH USER_RESOURCES 可重置相关的小时计数。 |
| `REPLICATION` `SOURCE` `MASTER` `REPLICA` `REPLICAS` `SLAVE` `CHANNEL` `RELAY` `RELAYLOG` `IO_THREAD` `SQL_THREAD` `RELAY_THREAD` `STOP` | `SHOW REPLICA STATUS` | 复制接收线程从源端取 binlog，写入本地 relay log，应用线程重放变更。CHANNEL 区分多个来源。MASTER 和 SLAVE 是旧术语，具体同义语法随版本变化。 |
| `GROUP_REPLICATION` `GTID_ONLY` `ASSIGN_GTIDS_TO_ANONYMOUS_TRANSACTIONS` `IGNORE_SERVER_IDS` | `复制事务标识` | 组复制按组成员协议协调事务。GTID_ONLY 降低复制元数据对文件位置持久化的依赖。匿名事务可分配标识。来源 ID 过滤与 GTID 模式有兼容限制。 |
| `FILTER` `REPLICATE_DO_DB` `REPLICATE_IGNORE_DB` `REPLICATE_DO_TABLE` `REPLICATE_IGNORE_TABLE` `REPLICATE_WILD_DO_TABLE` `REPLICATE_WILD_IGNORE_TABLE` `REPLICATE_REWRITE_DB` | `CHANGE REPLICATION FILTER` | 应用端可按数据库、精确表名或通配符筛选事件，并可重写目标库名。基于语句与基于行的日志语义存在差异。 |
| `REQUIRE_ROW_FORMAT` `REQUIRE_TABLE_PRIMARY_KEY_CHECK` `PRIVILEGE_CHECKS_USER` | `复制通道校验` | 对应用事件设置行格式、主键检查或权限上下文要求，不符合约束的事件可能停止应用。 |
| `SQL_AFTER_GTIDS` `SQL_BEFORE_GTIDS` `SQL_AFTER_MTS_GAPS` `IO_AFTER_GTIDS` `IO_BEFORE_GTIDS` `RELAY_LOG_FILE` `RELAY_LOG_POS` | `START REPLICA UNTIL ...` | 应用线程可在 GTID 集边界、并行应用间隙补齐或日志位置处停止。IO_AFTER_GTIDS 和 IO_BEFORE_GTIDS 是词表中的保留形式，不应直接推断语法可用。 |
| `NETWORK_NAMESPACE` `SOURCE_CONNECTION_AUTO_FAILOVER` | `复制连接管理` | 指定连接使用的网络命名空间，或在受支持的 GTID 场景下启用源连接故障切换。 |
| `SOURCE_HOST` `SOURCE_PORT` `SOURCE_USER` `SOURCE_PASSWORD` `SOURCE_BIND` `MASTER_HOST` `MASTER_PORT` `MASTER_USER` `MASTER_PASSWORD` `MASTER_BIND` | `源端连接` | 配置源端地址、端口、认证账户与本地绑定接口。 |
| `SOURCE_AUTO_POSITION` `SOURCE_LOG_FILE` `SOURCE_LOG_POS` `MASTER_AUTO_POSITION` `MASTER_LOG_FILE` `MASTER_LOG_POS` | `复制起点` | GTID 自动定位按已处理的事务集合协商缺失部分，文件和位置方式按字节偏移确定起点。 |
| `SOURCE_CONNECT_RETRY` `SOURCE_RETRY_COUNT` `SOURCE_DELAY` `SOURCE_HEARTBEAT_PERIOD` `MASTER_CONNECT_RETRY` `MASTER_RETRY_COUNT` `MASTER_DELAY` `MASTER_HEARTBEAT_PERIOD` | `复制节奏` | 连接失败时控制重试间隔与次数。心跳检测连接存活，延迟参数用于推迟事件应用。 |
| `SOURCE_COMPRESSION_ALGORITHMS` `SOURCE_ZSTD_COMPRESSION_LEVEL` `MASTER_COMPRESSION_ALGORITHMS` `MASTER_ZSTD_COMPRESSION_LEVEL` | `传输压缩` | 配置复制连接可协商的压缩算法及 zstd 等级，影响 CPU 和带宽。 |
| `SOURCE_SSL` `SOURCE_SSL_CA` `SOURCE_SSL_CAPATH` `SOURCE_SSL_CERT` `SOURCE_SSL_CIPHER` `SOURCE_SSL_CRL` `SOURCE_SSL_CRLPATH` `SOURCE_SSL_KEY` `SOURCE_SSL_VERIFY_SERVER_CERT` `SOURCE_TLS_CIPHERSUITES` `SOURCE_TLS_VERSION` `MASTER_SSL` `MASTER_SSL_CA` `MASTER_SSL_CAPATH` `MASTER_SSL_CERT` `MASTER_SSL_CIPHER` `MASTER_SSL_CRL` `MASTER_SSL_CRLPATH` `MASTER_SSL_KEY` `MASTER_SSL_VERIFY_SERVER_CERT` `MASTER_TLS_CIPHERSUITES` `MASTER_TLS_VERSION` | `复制 TLS` | 配置安全连接、信任链、客户端证书、密钥、吊销列表、主机身份校验和协议套件。 |
| `SOURCE_PUBLIC_KEY_PATH` `MASTER_PUBLIC_KEY_PATH` `GET_SOURCE_PUBLIC_KEY` `GET_MASTER_PUBLIC_KEY` | `认证公钥` | 配置复制认证所用的 RSA 公钥位置。GET_SOURCE_PUBLIC_KEY 和旧式 GET_MASTER_PUBLIC_KEY 控制是否向源请求公钥。 |

### 11 引擎专用词、兼容语法和保留形式

| 关键词或相关词 | 语境 | MySQL 如何处理 |
|---|---|---|
| `AVG_ROW_LENGTH` `MAX_ROWS` `MIN_ROWS` `FILE_BLOCK_SIZE` `PACK_KEYS` `DELAY_KEY_WRITE` `INSERT_METHOD` | `存储布局提示` | 行长与容量参数用于特定引擎的空间规划。文件块大小影响表空间。键压缩和延迟键写入常见于 MyISAM，INSERT_METHOD 影响 MERGE 表的写入目标。 |
| `NDB` `NDBCLUSTER` `NODEGROUP` `WAIT` `NO_WAIT` | `集群存储` | NDB 的节点组与部分 DDL 等待选项针对分布式存储引擎。与 InnoDB 的 NOWAIT 行锁选项分开理解。 |
| `SERVER` `WRAPPER` `HOST` `PORT` `SOCKET` `OWNER` | `CREATE SERVER ... FOREIGN DATA WRAPPER ...` | 记录外部服务器连接定义和属性，供支持的引擎如 FEDERATED 使用。PORT 和 SOCKET 分别标识网络端口与本地套接字。 |
| `CLIENT DEFAULT_AUTH OPTIONS OPTIONAL` | `连接和导入选项` | 默认认证插件、客户端身份、可选项等由对应的连接或管理命令解释。它们不能决定 JOIN 的执行方式。 |
| `ATTRIBUTE` `COMMENT` `NAME` `DESCRIPTION` `DEFINITION` | `对象元数据` | 为账户、对象、插件等提供属性、注释、名称或描述。元数据影响展示和对象管理，通常不构成读取行的算子。 |
| `HELP CODE RESET HOSTS` | `HELP 'SELECT'` | HELP 查服务器帮助表。SHOW PROCEDURE CODE 依赖调试能力。RESET 的作用取决于具体对象，有些形式会清理持久状态。SHOW SLAVE HOSTS 为旧式副本登记列表。 |
| `FIRST LAST NEXT PREV` | `HANDLER ... READ ...` | 底层表接口可按受支持的索引顺序从首尾开始或前后取行。ALTER TABLE 的 FIRST 是列位置，同一词的行为取决于语法环境。 |
| `ACTIVE INACTIVE READ_ONLY READ_WRITE` | `表空间与实例状态` | 例如将 InnoDB undo 表空间置为 INACTIVE 可让其逐渐停止分配并排空。带下划线的状态名要按具体管理命令理解，事务语法使用 READ ONLY 和 READ WRITE。 |
| `AGGREGATE SIMPLE PARTIAL` | `扩展函数和外键兼容语法` | AGGREGATE 可声明可加载的聚合函数。外键的 MATCH SIMPLE、PARTIAL 和 FULL 等语法在 MySQL 里不按标准完整执行，避免依赖这些修饰符。 |
| `CUBE GROUPS EXCLUDE OTHERS TIES` | `标准 SQL 的预留形式` | 8.0.36 不支持标准 GROUP BY CUBE、GROUPS 窗口帧或 EXCLUDE TIES 等完整写法。预留词可以出现在词法表中而没有对应的可用执行路径。 |
| `BULK` `STREAM` `URL` `STRING` `TYPE` `TYPES` `ORGANIZATION` `REFERENCE` | `格式或对象属性` | 这些名称可能用于专用选项、类型描述或预留语法。是否有效取决于完整命令、发行版与引擎。不能从单个词推导读写算法。 |
| `ACCESSIBLE` `LEAVES` `MUTEX` `OFF` `ONE` `RESTORE` `REVERSE` `SPECIFIC` | `保留、兼容或上下文名称` | 单独出现时没有统一的行处理步骤。例子包括 ONE PHASE 作为 XA 提交修饰，REVERSE(str) 作为字符串反转函数，以及旧式或预留管理词。词法识别不保证某条拼出的命令有效。 |

### 版本与资料

- [MySQL 8.0.36 词法表 lex.h](https://github.com/mysql/mysql-server/blob/mysql-8.0.36/sql/lex.h) 与 [语法规则 sql_yacc.yy](https://github.com/mysql/mysql-server/blob/mysql-8.0.36/sql/sql_yacc.yy)
- [关键字与保留字](https://dev.mysql.com/doc/refman/8.0/en/keywords.html) · [SELECT](https://dev.mysql.com/doc/refman/8.0/en/select.html) · [查询优化](https://dev.mysql.com/doc/refman/8.0/en/select-optimization.html)
- [执行计划](https://dev.mysql.com/doc/refman/8.0/en/explain.html) · [半连接与反连接](https://dev.mysql.com/doc/refman/8.0/en/semijoins.html) · [窗口函数](https://dev.mysql.com/doc/refman/8.0/en/window-functions.html)
- [InnoDB 事务模型](https://dev.mysql.com/doc/refman/8.0/en/innodb-transaction-model.html) · [隐式提交的语句](https://dev.mysql.com/doc/refman/8.0/en/implicit-commit.html)
