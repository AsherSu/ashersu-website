---
title: "Mybatis 的格式转换"
date: 2025-04-19T15:06:57+08:00
lastmod: 2025-04-23T16:53:03+08:00
description: "MyBatis 里的“格式转换”到底指什么？ 在 MyBatis 中， 一共有两条必须解决的转换链 ： | 场景 | 方向 | 关键组件 | 默认行为 | | -------- | ----------- | ---------------------------------------------------------- | -----------..."
categories: ["开发"]
tags: []
draft: false
toc: true
legacyId: 227
legacyFeatured: false
legacyTop: false
---
## MyBatis 里的“格式转换”到底指什么？

在 MyBatis 中，**一共有两条必须解决的转换链**：



| 场景     | 方向        | 关键组件                                                   | 默认行为                               |
| -------- | ----------- | ---------------------------------------------------------- | -------------------------------------- |
| **写库** | Java → JDBC | `TypeHandler#setParameter()`                               | 按 Java 类型自动找合适的 `TypeHandler` |
| **读库** | JDBC → Java | `TypeHandler#getNullableResult()` / `ResultMap`/自动映射 | 根据列 JDBC 类型＋目标属性类型自动匹配 |

理解这两条链之后，你就能把常见的“格式不对”“值为 null 报错”“JSON 读出来是字符串”等问题逐个击破。


### 1. 内置 `TypeHandler` 速览

MyBatis 已内置 **80+** 种 `TypeHandler`，覆盖了常用 Java／JDBC 类型，例如：

- `StringTypeHandler`、`IntegerTypeHandler`
- Java 8 时间：`LocalDateTimeTypeHandler`、`InstantTypeHandler` 等（3.5.4+）[mybatis.org](https://mybatis.org/mybatis-3/apidocs/org/apache/ibatis/type/LocalDateTimeTypeHandler.html?utm_source=chatgpt.com)
- `BlobTypeHandler` / `ClobTypeHandler`
- 枚举：`EnumTypeHandler`（按 **name** 存） 与 `EnumOrdinalTypeHandler`（按 **ordinal** 存）

所有内置处理器都注册在 **`TypeHandlerRegistry`**，当你给参数或 `ResultMap` 指定了 Java 类型 / JDBC Type，MyBatis 会先来这里找匹配项。官方配置文档有完整列表[mybatis.org](https://mybatis.org/mybatis-3/configuration.html?utm_source=chatgpt.com)。

### 2. 自定义 `TypeHandler` 三步曲

有三种典型场景需要自定义：

- 数据库存的是 **JSON / CSV / 加密串**，想直接映射成对象或集合；
- 用第三方库的 **Value Object**（Money、Email 等）；
- 枚举持久化策略与默认不符（例如存自定义 code）。

> **步骤一：写类**

```
java复制编辑@MappedTypes(List.class)                 // 对应的 Java 类型
@MappedJdbcTypes(JdbcType.VARCHAR)       // 对应的列类型
public class JsonListTypeHandler extends BaseTypeHandler<List<Foo>> {
    @Override
    public void setNonNullParameter(PreparedStatement ps, int i,
                                    List<Foo> parameter, JdbcType jdbcType) throws SQLException {
        ps.setString(i, objectMapper.writeValueAsString(parameter));
    }
    @Override
    public List<Foo> getNullableResult(ResultSet rs, String column) throws SQLException {
        String json = rs.getString(column);
        return json == null ? null : objectMapper.readValue(json, new TypeReference<>() {});
    }
}
```

> **步骤二：注册**

```
xml复制编辑<!-- mybatis-config.xml -->
<typeHandlers>
  <typeHandler handler="com.example.JsonListTypeHandler"/>
  <!-- 或者 <package name="com.example.handler"/>  -->
</typeHandlers>
```

> **步骤三：在映射文件中声明（可选）**

```
xml复制编辑<result column="items" property="items" 
        typeHandler="com.example.JsonListTypeHandler"/>
```

> **偷懒方案**
>  如果你只是想把 JSON ↔️ 对象交给 Jackson，MyBatis‑Plus 已带现成的 `JacksonTypeHandler`，引入后直接配置即可​[javadoc](https://javadoc.io/doc/com.baomidou/mybatis-plus-extension/3.5.3/com/baomidou/mybatisplus/extension/handlers/JacksonTypeHandler.html?utm_source=chatgpt.com)。

------

### 3. 列名 ↔️ 属性名的“格式”转换



| 功能               | 打开的地方                                                   | 效果                                                         |
| ------------------ | ------------------------------------------------------------ | ------------------------------------------------------------ |
| 下划线 → camelCase | `<setting name="mapUnderscoreToCamelCase" value="true"/>`    | `user_name` → `userName`（无需写 `resultMap`）[Stack Overflow](https://stackoverflow.com/questions/29359561/a-behavior-of-mapunderscoretocamelcase-in-mybatis?utm_source=chatgpt.com) |
| 别名               | SQL 里直接写 `SELECT user_name AS \"userName\" ...`          | 最终也是走自动映射                                           |
| 严格匹配           | `<setting name="autoMappingBehavior" value="FULL/PARTIAL/NONE"/>` | 控制是否必须列⇔属性同名                                      |

> ☕ **TIPS**
>
> 1. `mapUnderscoreToCamelCase` 只影响 **自动映射**，手写了 `resultMap` 就以 `resultMap` 为准。
> 2. 如果你的属性名与列名差异很大（比如多语言字段），建议显式写 `resultMap`，否则调试会痛苦。


### 4. 枚举的多种保存方式



| 处理器                   | 存表值           | 读表值 | 适用场景                             |
| ------------------------ | ---------------- | ------ | ------------------------------------ |
| `EnumTypeHandler` (默认) | `enum.name()`    | ↔️      | 追求可读性                           |
| `EnumOrdinalTypeHandler` | `enum.ordinal()` | ↔️      | 紧凑存储，**慎用**（调整顺序即灾难） |
| 自定义                   | `enum.getCode()` | ↔️      | 绝大多数公司业务枚举                 |

示例自定义：

```
java复制编辑@MappedTypes(Status.class)
public class StatusCodeHandler extends BaseTypeHandler<Status> {
    @Override public void setNonNullParameter(...) { ps.setInt(i, parameter.getCode()); }
    @Override public Status getNullableResult(ResultSet rs, int col) { return Status.of(rs.getInt(col)); }
}
```

### 5. 常见“坑 & 急救”



| 症状                                                         | 可能原因                            | 解决办法                                                     |
| ------------------------------------------------------------ | ----------------------------------- | ------------------------------------------------------------ |
| `org.apache.ibatis.type.TypeException: Could not set parameter` | JDBC Type 不明确 & null             | 在 `<parameter>` 或 `<if>` 里补 `jdbcType="VARCHAR"` 等      |
| 读出结果全是 `null`                                          | 自动映射失败                        | 打开 `logImpl=STDOUT_LOGGING` 看列⇔属性名；必要时写 `resultMap` |
| Kotlin/Scala 数据类构造器映射错位                            | 构造注入按 **参数顺序** 对应 #1200  | 给参数加 `@Param` 或改用 setter 注入 （或升级 3.5.7+ 已修）[GitHub](https://github.com/mybatis/mybatis-3/issues/1200?utm_source=chatgpt.com) |
| Java 8 时间被当作 `Timestamp` 读/写异常                      | 老版本缺 `LocalDateTimeTypeHandler` | 升级 ≥ 3.5.4 或自行注册 JSR‑310 处理器                       |


## 一张脑图帮你选方案

```
pgsql复制编辑┌── 自动满足? ──► 内置 TypeHandler / mapUnderscoreToCamelCase
│
├── 列值 ↔️ Java 对象需特殊解析? ─► 自定义 TypeHandler
│       └─ JSON/加密/枚举/VO
│
└── 只是列名不匹配? ─► resultMap or SQL AS
```


### 进一步阅读

- **官方手册 – Configuration / TypeHandler 部分**（最新版 3.5.19）[mybatis.org](https://mybatis.org/mybatis-3/configuration.html?utm_source=chatgpt.com)
- **MyBatis‑Plus 指南 – 字段类型处理器**（含 `JacksonTypeHandler`、`FastjsonTypeHandler`）[MyBatis-Plus](https://baomidou.com/en/guides/type-handler/?utm_source=chatgpt.com)
