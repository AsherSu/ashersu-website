---
title: "Jackson 的 Mix-in 机制"
date: 2025-04-27T19:41:54+08:00
description: "1. 如何使用 1. 定义一个 Mix-in 接口或抽象类 ，在它上面写 Jackson 注解： 2. 在 ObjectMapper 上注册 ： 3. 正常序列化／反序列化 User ，Jackson 会把 UserMixin 上的注解当成写在 User 本身上一样识别。 2. 底层原理概览 1. Mix-in 注册 - ObjectMapper 持有..."
categories: ["开发"]
tags: []
draft: false
toc: true
legacyId: 254
legacyFeatured: false
legacyTop: false
---
## 1. 如何使用

1. **定义一个 Mix-in 接口或抽象类**，在它上面写 Jackson 注解：  
   ```java
   public abstract class UserMixin {
     @JsonProperty("user_id")
     abstract String getId();

     @JsonIgnore
     abstract String getPassword();
   }
   ```
2. **在 `ObjectMapper` 上注册**：  
   ```java
   ObjectMapper mapper = new ObjectMapper();
   // 第一个参数是目标类型，第二个参数是你写的 Mixin
   mapper.addMixIn(User.class, UserMixin.class);
   ```
3. **正常序列化／反序列化 `User`**，Jackson 会把 `UserMixin` 上的注解当成写在 `User` 本身上一样识别。


## 2. 底层原理概览

1. **Mix-in 注册**  
   - `ObjectMapper` 持有一个 `SimpleMixInResolver`（或自定义的 `MixInResolver`）实例。  
   - `addMixIn(Target.class, Mixin.class)` 时，`SimpleMixInResolver` 在内部维护一个 `Map<Class<?>, Class<?>>`，键是目标类，值是对应的 Mix-in 类。

2. **注解扫描阶段**  
   - 当 Jackson 需要为某个类型（例如 `User.class`）构建序列化／反序列化的“描述”时，会调用 `AnnotationIntrospector`。  
   - Jackson 有一个 `AnnotationCollector`，它会针对同一个程序元素（类、字段、方法）**从多个来源收集注解**：  
     - 目标类本身的注解  
     - 目标类父类／接口的注解  
     - 如果有注册 Mix-in，还会去 `MixInResolver` 找到对应的 Mixin 类，把它上面的注解也收集进来  
   - 最终，AnnotationCollector 会合并、覆盖（Mixin 注解优先级高于目标类本身）后生成一个 `AnnotationMap`。

3. **合并策略**  
   - 对于同一个注解类型（例如 `@JsonIgnore`），**Mixin 的配置会覆盖**目标类中已有的。  
   - 如果目标类有注解而 Mixin 没写，对应的注解仍然保留；Mixin 只“补充”或“覆盖”，不删掉目标类其它的注解。

4. **应用到序列化／反序列化**  
   - 完成注解合并后，Jackson 会根据合并后的注解信息来决定：  
     - 哪些字段要序列化  
     - 字段的 JSON 名称  
     - 日期、数字格式化规则  
     - 多态类型处理（`@JsonTypeInfo`）  
     - ……

整个流程，都是在 Jackson 内部的 **注解扫描（introspection）** 阶段动态完成的：在构造 `BeanDescription`、`BeanSerializer` 或 `BeanDeserializer` 时，就会拿到合并好的注解集合，之后就跟普通给类里写注解没两样了。
