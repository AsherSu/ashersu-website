---
title: "Jackson 使用详解"
date: 2025-04-19T17:15:57+08:00
lastmod: 2025-04-23T17:01:50+08:00
description: "1 Jackson 是什么？（概念） | 模块 | 作用 | Maven 坐标 | | ------------------- | ------------------------------------------- | ------------------------------------------------ | | jackson-core..."
categories: ["开发"]
tags: []
draft: false
toc: true
legacyId: 229
legacyFeatured: false
legacyTop: false
---
## 1 Jackson 是什么？（概念）



| 模块                | 作用                                        | Maven 坐标                                       |
| ------------------- | ------------------------------------------- | ------------------------------------------------ |
| jackson-core        | 事件流/Token 级读写                         | `com.fasterxml.jackson.core:jackson-core`        |
| jackson-databind    | POJO ↔ JSON 映射                            | `com.fasterxml.jackson.core:jackson-databind`    |
| jackson-annotations | 常用注解定义                                | `com.fasterxml.jackson.core:jackson-annotations` |
| jackson-module-*    | 扩展（Java 8 Time、Kotlin、JDK17 records…） | `com.fasterxml.jackson.datatype:*`               |

> **一句话理解**
>  Jackson = *可插拔的 JSON 处理框架*：底层流式解析 + 上层对象绑定 + 若干扩展模块。

------

## 2 它怎么做到的？（原理）

1. **流式解析器 / 生成器（Streaming API）**
   - 类似 SAX 事件流。核心接口 `JsonParser`（读）和 `JsonGenerator`（写）。
   - 优点：内存恒定 O(1)，适合超大文件/高吞吐。
2. **树模型（Tree Model）**
   - 类似 DOM。`JsonNode` 表示一棵可遍历的节点树。
   - 举例：配置中心读取、动态字段处理。
3. **数据绑定（Data‑Binding）**
   - 通过反射 + 注解，把 JSON ↔ POJO。核心类 `ObjectMapper`。
   - 解析时先走 Token 扫描，再根据目标字段类型做类型转换、构造器/Setter 注入。
4. **模块化插件机制**
   - `Module` SPI 扩展：自定义序列化器、反序列化器、注解处理器。
   - 例如 `JavaTimeModule` 把 `LocalDateTime` ↔ ISO‑8601。

------

## 3 最常用的 4 种调用姿势（使用方法）

### 3.1 纯流式（低级）

```java
try (JsonParser jp = JsonFactory.builder().build().createParser(jsonInputStream)) {
    while (jp.nextToken() != JsonToken.END_OBJECT) {
        if (jp.currentNameEquals("id")) {
            jp.nextToken();
            long id = jp.getLongValue();
        }
    }
}
```

> 用于日志采集、ETL 流水线等极端性能场景。

### 3.2 树模型

```java
ObjectMapper mapper = new ObjectMapper();
JsonNode root = mapper.readTree(jsonString);
int age = root.path("user").path("age").asInt();
```

### 3.3 简单数据绑定（最常见）

```java
ObjectMapper mapper = new ObjectMapper()
        .registerModule(new JavaTimeModule())        // Java 8 时间
        .disable(SerializationFeature.WRITE_DATES_AS_TIMESTAMPS);

User user = mapper.readValue(jsonStr, User.class);
String out = mapper.writerWithDefaultPrettyPrinter().writeValueAsString(user);
```

> 配合注解
>
> ```
> java复制编辑@Data
> public class User {
>     @JsonProperty("user_id")
>     private Long id;
> 
>     @JsonFormat(pattern="yyyy-MM-dd HH:mm:ss")
>     private LocalDateTime createdAt;
> }
> ```

### 3.4 自定义序列化器/反序列化器

```java
public class MoneySerializer extends StdScalarSerializer<BigDecimal> {
    public MoneySerializer() { super(BigDecimal.class); }
    @Override
    public void serialize(BigDecimal value, JsonGenerator gen, SerializerProvider sp)
            throws IOException {
        gen.writeString(value.setScale(2, RoundingMode.HALF_UP).toPlainString());
    }
}

// 注册
SimpleModule m = new SimpleModule();
m.addSerializer(BigDecimal.class, new MoneySerializer());
mapper.registerModule(m);
```


## 4 项目中如何封装 Jackson？（落地建议）



| 关注点                    | 建议做法                                                     | 原因                                              |
| ------------------------- | ------------------------------------------------------------ | ------------------------------------------------- |
| **ObjectMapper 生命周期** | 建立 *单例*（或 Spring Bean `@Configuration` + `@Bean`)      | 创建代价高，线程安全                              |
| **全局配置集中化**        | 提供 `JsonConfig` 类统一：`TimeZone`、`Locale`；`SerializationFeature` / `DeserializationFeature`；常用模块注册 | 保证序列化行为可预测，可源控制出差异              |
| **跨模块共享**            | 对外暴露 `JsonUtils`：`toJson(Object)`、`fromJson(String, TypeReference<T>)` | 减少重复 try‑catch，隐藏异常处理                  |
| **异常体系**              | 统一包装为 `JsonException` / `BusinessException.JSON_PARSE_ERROR` | 保持业务层语义清晰                                |
| **外部接口稳定性**        | DTO 显式加 `@JsonProperty`，禁止字段重命名靠默认策略         | 防止 refactor 影响 JSON 兼容                      |
| **版本升级策略**          | 锁定 `jackson-bom` 的 *minor* 版本，定期升级并跑回归         | Jackson 偶尔有安全补丁（CVE）                     |
| **大型文件**              | 提供 `Stream<JsonNode>` 或 `Spliterator<User>` 工具，内部用 Streaming API | 既保 Streaming 的低内存，又给调用者 Iterable 语义 |
| **多格式支持**            | 同一套封装内可按需要再引入 `jackson-dataformat-xml`, `jackson-dataformat-yaml` 等；通过 *Factory* 返回正确 `ObjectMapper` | 保持一致的使用体验                                |

> **一条口号**：*“只让业务代码看见 Utils，别让它直接 new ObjectMapper”*。这样改配置、换实现模块、甚至迁移到 Moshi/Gson 也只动一处。


### 参考配置片段（Spring Boot）

```java
@Configuration
public class JacksonConfig {

    @Bean
    public ObjectMapper objectMapper() {
        return JsonUtils.buildDefaultMapper();   // 把细节藏到工具类
    }
}

public final class JsonUtils {
    private static final ObjectMapper DEFAULT;

    static {
        DEFAULT = new ObjectMapper();
        DEFAULT.registerModules(
            new JavaTimeModule(),
            new Jdk8Module(),
            new ParameterNamesModule()
        );
        DEFAULT.disable(SerializationFeature.WRITE_DATES_AS_TIMESTAMPS);
        DEFAULT.setTimeZone(TimeZone.getTimeZone("Asia/Shanghai"));
    }

    public static ObjectMapper buildDefaultMapper() {
        return DEFAULT.copy(); // 每次给出干净副本，线程安全
    }

    public static String toJson(Object o) {
        try { return DEFAULT.writeValueAsString(o); }
        catch (JsonProcessingException e) { throw new JsonException(e); }
    }

    public static <T> T fromJson(String s, Class<T> t) {
        try { return DEFAULT.readValue(s, t); }
        catch (IOException e) { throw new JsonException(e); }
    }
}
```


## 小结

1. **核心模型**：Streaming → Tree → Data‑Binding，按场景选用。
2. **ObjectMapper 是门面**：全局单例 + 模块化扩展。
3. **封装三件事**：集中配置、异常统一、API 简单。
4. **性能与安全**：大文件流式、依赖版本跟进 CVE。
