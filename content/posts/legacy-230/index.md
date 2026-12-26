---
title: "Mybatis 映射相关知识"
date: 2025-04-19T18:45:30+08:00
lastmod: 2025-04-23T16:52:03+08:00
description: "1 · 执行链路：SQL 是怎么“映射”到 Java 对象的？ | 组件 | 责任 | 关键类 | 可扩展点 | | -------------------- | -------------------------- | ------------------------ | ---------------- | | MapperProxy | 把接口方..."
categories: ["开发"]
tags: []
draft: false
toc: true
legacyId: 230
legacyFeatured: false
legacyTop: false
---
## 1 · 执行链路：SQL 是怎么“映射”到 Java 对象的？

```markdown
Mapper接口 → SqlSession → Executor → StatementHandler
                             ↘︎           ↙︎
                      ParameterHandler   ResultSetHandler
                                  ↘︎   ↙︎
                               TypeHandler
```



| 组件                 | 责任                       | 关键类                   | 可扩展点         |
| -------------------- | -------------------------- | ------------------------ | ---------------- |
| MapperProxy          | 把接口方法→MappedStatement | MapperProxyFactory       | 插件             |
| SqlSession           | 提供增删改查 API           | DefaultSqlSession        | 插件             |
| Executor             | 一级/二级缓存、事务        | Simple/Reuse/Batched     | 插件             |
| StatementHandler     | 预编译 + 占位符赋值        | PreparedStatementHandler | 插件             |
| **ParameterHandler** | `#{} 参数映射`             | DefaultParameterHandler  | 可自定义         |
| **ResultSetHandler** | `resultMap → 对象`         | DefaultResultSetHandler  | 可自定义         |
| **TypeHandler**      | JDBC ↔︎ Java 类型细粒度转换 | BaseTypeHandler          | *自定义转换重点* |

> **流程小结**
>
> 1. `Mapper.xml` 在启动时解析为 `MappedStatement`。
> 2. 调用接口方法 → `SqlSession` 找到对应 `MappedStatement` 并交给 `Executor`。
> 3. `Executor` 生成 `StatementHandler`，它内部持有 `ParameterHandler` 与 `ResultSetHandler`。
> 4. JDBC `ResultSet` 每列会查表找到 **TypeHandler**，将列值映射成 Java 字段，再注入目标对象。


## 2 · 全局与局部配置速查

### 2.1  `mybatis-config.xml`（全局）

```xml
<configuration>
  <!-- 辅助工具 -->
  <settings>
    <!-- 开启驼峰自动映射（user_name → userName） -->
    <setting name="mapUnderscoreToCamelCase" value="true"/>
    <!-- 关闭/开启二级缓存 -->
    <setting name="cacheEnabled" value="true"/>
  </settings>

  <!-- 类别名 -->
  <typeAliases>
    <package name="com.example.domain"/>
    <!-- 或者 <typeAlias alias="User" type="com.example.domain.User"/> -->
  </typeAliases>

  <!-- 自定义类型处理器 -->
  <typeHandlers>
    <package name="com.example.handler"/>
    <!-- 或者 <typeHandler handler="com.example.handler.JsonTypeHandler"/> -->
  </typeHandlers>

  <!-- 环境/数据源 -->
  <environments default="dev">
    <environment id="dev">
      <transactionManager type="JDBC"/>
      <dataSource type="POOLED">
        <property name="driver" value="com.mysql.cj.jdbc.Driver"/>
        <property name="url"    value="jdbc:mysql://localhost:3306/demo"/>
        <property name="username" value="root"/>
        <property name="password" value="root"/>
      </dataSource>
    </environment>
  </environments>

  <!-- Mapper XML 或包扫描 -->
  <mappers>
    <package name="com.example.mapper"/>
    <!-- <mapper resource="mapper/UserMapper.xml"/> -->
  </mappers>
</configuration>
```

### 2.2 `Mapper.xml`（局部）

```xml
<mapper namespace="com.example.mapper.UserMapper">

  <!-- 公共 SQL 片段 -->
  <sql id="Base_Column_List">id, user_name, email, status, extra_json</sql>

  <!-- resultMap: 复杂字段或列名不一致时必备 -->
  <resultMap id="UserRM" type="User">
    <id     column="id"        property="id"/>
    <result column="user_name" property="userName"/>
    <!-- association / collection 可做一对一、一对多 -->
    <association property="profile" javaType="Profile"
                 column="id" select="selectProfileByUserId"/>
  </resultMap>

  <!-- 查询 -->
  <select id="selectById" parameterType="long" resultMap="UserRM">
    SELECT <include refid="Base_Column_List"/> FROM user WHERE id = #{id}
  </select>

  <!-- 插入：使用自定义 TypeHandler 处理 JSON -->
  <insert id="insert" parameterType="User" useGeneratedKeys="true" keyProperty="id">
    INSERT INTO user(user_name,email,status,extra_json)
    VALUES(#{userName},#{email},#{status},#{extraJson, typeHandler=com.example.handler.JsonTypeHandler})
  </insert>
</mapper>
```

**#{} vs ${}**

- `#{}` 安全预编译 → 使用 **ParameterHandler** 设置参数。
- `${}` 直接字符串拼接 → **千万别**拼接用户输入，容易 SQL 注入。

## 3 · 自定义转换：TypeHandler、ObjectFactory 等

### 3.1 自定义 `TypeHandler`

```java
@MappedJdbcTypes(JdbcType.VARCHAR)   // 可缺省，运行期自动推断
@MappedTypes(JsonNode.class)         // 把哪种 Java 类型映射给它
public class JsonTypeHandler extends BaseTypeHandler<JsonNode> {

    private static final ObjectMapper MAPPER = new ObjectMapper();

    @Override
    public void setNonNullParameter(PreparedStatement ps, int i,
                                    JsonNode parameter, JdbcType jdbcType) throws SQLException {
        ps.setString(i, parameter.toString());
    }

    @Override
    public JsonNode getNullableResult(ResultSet rs, String columnName) throws SQLException {
        String json = rs.getString(columnName);
        return json == null ? null : MAPPER.readTree(json);
    }

    // 其他 getNullableResult 重载同理
}
```

> **注册方式**
>
> 1. **包扫描**：`<typeHandlers><package name="com.example.handler"/></typeHandlers>`
> 2. **单独声明**：`<typeHandler handler="com.example.handler.JsonTypeHandler"/>`
> 3. **注解**：`@Results({
  @Result(column="extra_json", property="extraJson",
          typeHandler=com.example.handler.JsonTypeHandler.class)
})`

### 3.2 针对枚举的转换

```java
@MappedTypes(Status.class)
public class StatusEnumTypeHandler extends BaseTypeHandler<Status> {
  @Override
  public void setNonNullParameter(PreparedStatement ps, int i, Status status, JdbcType jdbcType) throws SQLException {
      ps.setInt(i, status.getCode());
  }
  @Override
  public Status getNullableResult(ResultSet rs, String columnName) throws SQLException {
      int code = rs.getInt(columnName);
      return Status.of(code);    // 自己写个 of(int) 方法
  }
}
```

*JDK 17 起可以用记录类或 `Enum.valueOf()` 做简化，但自己写 Handler 仍更灵活。*

### 3.3 ObjectFactory / ObjectWrapperFactory

- **ObjectFactory**：决定 *实例化* 策略（如使用 Builder, Lombok @Builder、immutable 对象）。

- **ObjectWrapperFactory**：决定 *包装行为*，常用于 Map → Bean 的特殊场景。

  ```xml

  <objectFactory type="com.example.factory.ImmutableObjectFactory"/>
  ```


## 4 · 小抄：常见痛点 & 最佳实践



| 场景                   | 建议                                                         |
| ---------------------- | ------------------------------------------------------------ |
| **驼峰 / 下划线**      | `<setting name="mapUnderscoreToCamelCase" value="true"/>` 足够；复杂列名再写 `resultMap`。 |
| **返回自增主键**       | `<insert useGeneratedKeys="true" keyProperty="id">`。别忘了数据库必须支持返回自增（MySQL、PostgreSQL）。 |
| **动态 SQL**           | `<where> … <if test="name!=null">AND name=#{name}</if> … </where>`；尽量抽公共片段到 `<sql>`，降低重复。 |
| **分页**               | MyBatis Plus / PageHelper 更省事；手写时用 `LIMIT #{offset}, #{size}` 并把两参数声明为 `long/int` 保证预编译。 |
| **多数据源**           | Spring Boot + MyBatis：用 `@MapperScan(basePackages, sqlSessionFactoryRef="db1SessionFactory")`；或阿里 Druid + ShardingSphere。 |
| **自动生成代码**       | MyBatis Generator 或 MyBatisX 插件。生成后把领域复杂度高的部分(自定义 SQL) 再手工优化。 |
| **大字段 / JSON 字段** | 建议自定义 `TypeHandler`（如上 JsonTypeHandler），千万别在 Mapper 里手工 `new ObjectMapper`。 |
| **全局插件**           | 典型如乐观锁、性能分析器、数据权限插件；实现 `Interceptor` 并注册 `<plugins>`。注意顺序和可重复度。 |
