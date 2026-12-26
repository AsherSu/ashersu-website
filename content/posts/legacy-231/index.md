---
title: "Mysql 操作json"
date: 2025-04-19T20:24:43+08:00
lastmod: 2025-04-23T16:49:37+08:00
description: "1. JSON 数据类型 - JSON 列 - MySQL 在内部使用二进制格式存储 JSON，支持高效的查询和修改。 2. 插入与更新 JSON - 直接插入 JSON 文本 - 修改 JSON 文档 - JSON SET json doc, path, val , path, val … ：设置或新增键值 - JSON REPLACE json d..."
categories: ["开发"]
tags: []
draft: false
toc: true
legacyId: 231
legacyFeatured: false
legacyTop: false
---
## 1. JSON 数据类型

- **JSON 列**

```sql
  CREATE TABLE t1 (
    id   INT AUTO_INCREMENT PRIMARY KEY,
    data JSON
  );
  ```

- MySQL 在内部使用二进制格式存储 JSON，支持高效的查询和修改。

## 2. 插入与更新 JSON

- **直接插入 JSON 文本**

```sql
  INSERT INTO t1 (data) VALUES ('{"a":1,"b":[2,3]}');
  ```

- **修改 JSON 文档**

- `JSON_SET(json_doc, path, val[, path, val]…)`：设置或新增键值

```sql
    UPDATE t1
    SET data = JSON_SET(data, '$.c', 4);
    ```

- `JSON_REPLACE(json_doc, path, val[, path, val]…)`：仅在 path 存在时替换

- `JSON_INSERT(json_doc, path, val[, path, val]…)`：仅在 path 不存在时插入

- `JSON_REMOVE(json_doc, path[, path]…)`：删除指定路径

- `JSON_ARRAY_APPEND(json_doc, path, val[, val]…)`：在数组末尾追加

- `JSON_ARRAY_INSERT(json_doc, path, val[, val]…)`：在数组指定位置插入
```

## 3. 访问与检索

- **路径运算符**

- `->`：返回 JSON 子文档（JSON 类型）

	```sql
    
	SELECT data->'$.b[0]' FROM t1;
    ```

- `->>`：返回纯文本（标量值）

    ```sql
    SELECT data->>'$.a' AS a_val FROM t1;
    ```

- **函数方式**

- `JSON_EXTRACT(json_doc, path[, path]…)`：同 `->`
  - `JSON_UNQUOTE(json_val)`：去除引号
  - `JSON_KEYS(json_doc[, path])`：返回指定路径下的键名数组
  - `JSON_LENGTH(json_doc[, path])`：返回数组长度或对象键数
  - `JSON_TYPE(json_val)`：返回数据类型，如 `OBJECT`、`ARRAY`、`INTEGER` 等
  - `JSON_DEPTH(json_doc)`：文档最大嵌套深度


## 4. 查找与匹配

- `JSON_CONTAINS(target, candidate[, path])`
   检查 `candidate` 是否存在于 `target`

```sql
  SELECT * FROM t1
  WHERE JSON_CONTAINS(data, '2', '$.b');
  ```

- `JSON_CONTAINS_PATH(json_doc, 'one'|' all', path[, path]…)`
   检查指定路径是否存在

- `JSON_SEARCH(json_doc, 'one'|' all', target[, escape_char, path]…)`
   返回匹配目标值的路径列表

------

## 5. 数组与对象构造

- `JSON_ARRAY(val[, val]…)`：构造 JSON 数组
- `JSON_OBJECT(key, val[, key, val]…)`：构造 JSON 对象
- `JSON_ARRAYAGG(expr)`：聚合成数组
- `JSON_OBJECTAGG(key_expr, val_expr)`：聚合成对象

> 适用于将查询结果生成 JSON 集合。

## 6. 合并与拼接

- `JSON_MERGE_PATCH(doc1, doc2[, docN]…)`：以“覆盖”方式合并（RFC 7396）
- `JSON_MERGE_PRESERVE(doc1, doc2[, docN]…)`：以“保留”方式合并（已废弃，8.0.3 以上不推荐）

## 7. 实用工具函数

- `JSON_VALID(json_text)`：检查文本是否为合法 JSON
- `JSON_QUOTE(str)`：将字符串转义并加引号
- `JSON_PRETTY(json_text)`：格式化输出
- `JSON_REMOVE()`、`JSON_REPLACE()` 等前述函数的组合使用

------

## 8. 表格化查询：JSON_TABLE（MySQL 8.0+）

```sql
SELECT *
FROM t1,
     JSON_TABLE(
       data,
       '$.b[*]' COLUMNS (
         idx FOR ORDINALITY,
         val INT PATH '$'
       )
     ) AS jt;
```

将 JSON 数组或对象“扁平化”成关系型行列。

## 9. 索引与性能优化

- **虚拟（生成）列**

```sql
  ALTER TABLE t1
  ADD COLUMN a_val INT AS (JSON_UNQUOTE(data->>'$.a')) VIRTUAL,
  ADD INDEX idx_a_val (a_val);
  ```

- 可对生成列建索引，加速基于 JSON 字段的过滤和排序。

## 10. 综合示例

```mysql
-- 创建表并插入
CREATE TABLE orders (
  id INT AUTO_INCREMENT PRIMARY KEY,
  info JSON
);

INSERT INTO orders (info) VALUES
  ('{"customer":"Alice","items":[{"sku":"A1","qty":2},{"sku":"B2","qty":1}],"total":59.99}'),
  ('{"customer":"Bob","items":[{"sku":"A1","qty":1}],"total":19.99}');

-- 查询 Bob 的订单总额
SELECT info->>'$.total' AS total
FROM orders
WHERE info->>'$.customer'='Bob';

-- 追加优惠字段
UPDATE orders
SET info = JSON_SET(info, '$.discount', 5.00)
WHERE info->>'$.customer' = 'Alice';

-- 展开商品明细
SELECT o.id, jt.idx, jt.sku, jt.qty
FROM orders AS o
JOIN JSON_TABLE(
       o.info,
       '$.items[*]' COLUMNS (
         idx FOR ORDINALITY,
         sku VARCHAR(10) PATH '$.sku',
         qty INT PATH '$.qty'
       )
     ) AS jt
```
