---
title: "Mysql explain 命令详解"
date: 2025-04-28T20:46:23+08:00
lastmod: 2025-04-28T20:48:23+08:00
description: "1. 传统 EXPLAIN 各列含义 | 列名 | 说明 | 优化重点 | |----------|------|---------| | id | 查询块的编号；数字越大越“里层”。 | 观察子查询或 UNION 层级。 | | select type | SIMPLE 、 PRIMARY 、 SUBQUERY 、 DERIVED …反映语句结构。..."
categories: ["开发"]
tags: []
draft: false
toc: true
legacyId: 258
legacyFeatured: false
legacyTop: false
---
## 1. 传统 `EXPLAIN` 各列含义

| 列名     | 说明 | 优化重点 |
|----------|------|---------|
| **id** | 查询块的编号；数字越大越“里层”。 | 观察子查询或 `UNION` 层级。 |
| **select_type** | `SIMPLE`、`PRIMARY`、`SUBQUERY`、`DERIVED`…反映语句结构。 | 看到 **DEPENDENT** 说明存在相关子查询，可考虑重写。 |
| **table** | 本行对应的表（或派生表/物化子查询）。 | `<derived N>` / `<subquery N>` 提醒你关注子查询物化。 |
| **partitions** | 使用了哪些分区（分区表才会出现）。 | 未命中分区时会是 `NULL`，可能需要分区裁剪或调整分区键。 |
| **type** | *连接/访问类型*，从好到坏大致为：`system` → `const` → `eq_ref` → `ref` → `range` → `index` → `ALL` ([MySQL :: MySQL 8.4 Reference Manual :: 10.8.2 EXPLAIN Output Format](https://dev.mysql.com/doc/en/explain-output.html)) | 出现 `ALL`（全表扫描）或 `index`（全索引扫描）要优先优化。 |
| **possible_keys** | 理论上可用的索引列表。 | 若为 `NULL` 表示没有可用索引。 |
| **key** | 实际选用的索引。 | 与 **possible_keys** 不一致时，可检查统计信息或强制索引。 |
| **key_len** | 索引中实际参与比较的字节数（反映前缀长度）。 | 非常短往往意味着只利用了复合索引的前几列。 |
| **ref** | 用于与索引列比较的列或常量。 | `const` 或 `func` 暗示常量或表达式计算。 |
| **rows** | 估算需读取的行数。 | 多表连接时，将所有 **rows** 相乘可快速估算工作量 ([MySQL :: MySQL 8.4 Reference Manual :: 10.8.2 EXPLAIN Output Format](https://dev.mysql.com/doc/en/explain-output.html))。 |
| **filtered** | 估算当前表还有多少行能通过本表的条件（百分比）。实际传递给下一张表的行数≈`rows×filtered/100` ([MySQL EXPLAIN EXTENDED filtered column (obviously it's not a percentage) - Stack Overflow](https://stackoverflow.com/questions/22969672/mysql-explain-extended-filtered-column-obviously-its-not-a-percentage))。 |
| **Extra** | 其他关键信息，如 `Using index`、`Using where`、`Using filesort`、`Using temporary`，以及 `Using join buffer (…)` 等 ([MySQL :: MySQL 8.4 Reference Manual :: 10.8.2 EXPLAIN Output Format](https://dev.mysql.com/doc/en/explain-output.html))。 | 看到 `Using filesort` 或 `Using temporary` 通常要优化 `ORDER BY` / `GROUP BY`。 |

> **`FORMAT=JSON`**  
> `EXPLAIN FORMAT=JSON` 会把以上列转成 JSON 属性（如 `access_type`、`table_name` 等），并在 `query_block` 里附带更多细节（条件、cost、attached_condition 等），特别适合脚本化分析。

### 常见“访问类型”速查

```bash
system  （单行常量表）
const   （主键/唯一键等值，最多一行）
eq_ref  （主键/唯一键等值连接，每次只取一行）
ref     （普通非唯一等值连接，可能多行）
range   （范围扫描：>, <, BETWEEN, IN(...), LIKE 'abc%'）
index   （全索引扫描，仍未到表数据页）
ALL     （全表扫描）
```

从 **`eq_ref`** 以后开始性能逐级下降，当看到 `index`/`ALL` 时优先考虑建索引或改写 SQL。

## 2. `EXPLAIN ANALYZE` —— 让 MySQL 真跑一遍

⚡ **区别**  
- `EXPLAIN` 只“预测”执行计划；  
- `EXPLAIN ANALYZE`（8.0.18+）会**实际执行语句**，在输出的 **TREE**（默认）或 **JSON** 中加入 *实际耗时*、*实际行数*、*loops* 等度量，用来对比估算值。 ([MySQL 9.2 Reference Manual :: 15.8.2 EXPLAIN Statement](https://dev.mysql.com/doc/refman/9.2/en/explain.html?utm_source=chatgpt.com), [MySQL 9.1 Reference Manual :: 15.8.2 EXPLAIN Statement](https://dev.mysql.com/doc/refman/9.1/en/explain.html?utm_source=chatgpt.com))  

### 2.1 TREE 格式核心字段

```
-> Hash join (t2.c2 = t1.c1)  (cost=3.5 rows=5)
   (actual time=0.121..0.131 rows=1 loops=1)
```

| 字段 | 意义 |
|------|------|
| **cost** | Optimizer 估算的累计成本 |
| **rows** | 估算返回行数 |
| **actual time=⟨first..last⟩** | 第一行 / 最后一行耗时（毫秒） |
| **rows=⟨n⟩** | 实际输出行数 |
| **loops=⟨n⟩** | 该迭代器被调用的次数（嵌套循环时尤其有用） |

> 若 **估算行数** 与 **actual rows** 差距巨大，说明统计信息不准或谓词在运行期缩水/放大，需要 `ANALYZE TABLE`、增加直方图、或重写谓词。

### 2.2 JSON 格式亮点

```sql
EXPLAIN ANALYZE FORMAT=JSON INTO @plan
SELECT …;
SELECT JSON_PRETTY(@plan)\G
```

- 每个 `iterator` 节点同时给出 `estimates` 与 `actuals`，便于可视化对比  
- 8.3+ 的 **新 JSON schema** 还包含 `data_mem_mb`、`peak_mem_mb` 等内存指标 ([New JSON format for EXPLAIN - MySQL :: Developer Zone](https://dev.mysql.com/blog-archive/new-json-format-for-explain/?utm_source=chatgpt.com))  

## 3. 实战示例：一步步定位慢查询

```sql
-- 场景：客户表 + 订单表，想拿到最近 10 笔订单及客户名
EXPLAIN ANALYZE FORMAT=TREE
SELECT  o.order_id, o.created_at, c.name
FROM    orders o
JOIN    customers c ON c.id = o.customer_id
WHERE   o.created_at >= '2025-01-01'
ORDER BY o.created_at DESC
LIMIT 10;
```

假设输出（删减版）：

```
-> Limit: 10 row(s)  (cost=102 rows=10)
   (actual time=18.52..18.55 rows=10 loops=1)
   -> Sort: o.created_at DESC  (cost=102 rows=1.2M)
       (actual time=18.51..18.53 rows=10 loops=1)
       -> Nested loop
          -> Table scan on orders  (cost=85 rows=1.2M)
             (actual time=0.30..17.80 rows=1.2M loops=1)
          -> Single-row lookup on customers
             using index PRIMARY (customer_id=o.customer_id)
```

**解读与优化思路**

1. **瓶颈定位**  
   - `Table scan on orders` 实际读了 120 万行，而我们只要最近 10 条。  
   - `Sort` 也耗时 18 ms；全表扫描 + 排序是主因。  

2. **方案一：覆盖索引**  
   ```sql
   ALTER TABLE orders ADD INDEX idx_created_at (created_at DESC, customer_id, order_id);
   ```  
   让 `WHERE + ORDER BY` 直接用 `idx_created_at`，`EXPLAIN` 应显示 `range` 扫描且没有 `Sort`。

3. **方案二：分区/分表**  
   若订单量持续增长，可考虑 `RANGE` 分区或按年月拆表，缩小扫描范围。

4. **再次验证**  
   重新 `EXPLAIN ANALYZE`，若 `Table scan` 变为 `range`, `rows≈10`, `actual time` 显著下降，说明优化成功。


## 4. 快速排查清单

| 现象 | 可能原因 | 快速动作 |
|------|----------|---------|
| `type = ALL` | 无可用索引 | 建索引 / 重写谓词 |
| `Using filesort` | 无法利用索引排序 | 覆盖索引 / 提前限制行数 |
| `Using temporary` | 复杂 `GROUP BY` / `DISTINCT` | 调整字段顺序或索引 |
| `actual rows ≫ estimated` | 统计信息失准 | `ANALYZE TABLE` 或直方图 |
| `loops` 很大 | 嵌套循环导致指数放大 | 考虑改写为 `EXISTS`/ `IN` 或引入派生表 |
