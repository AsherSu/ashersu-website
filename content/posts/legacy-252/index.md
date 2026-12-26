---
title: "Java9 的新特性模块化"
date: 2025-04-27T14:02:26+08:00
description: "Java 9 模块化（Project Jigsaw）概述 Java 9 最重要的新特性就是 模块系统（Java Platform Module System, JPMS） 。它把过去只有 包-级 封装的 Java 平台，提升到了 模块-级 封装与依赖管理，让 JDK 和你的应用都能够： 显式声明依赖 ——编译期即可验证缺失或循环依赖 强封装 ——只导出..."
categories: ["开发"]
tags: []
draft: false
toc: true
legacyId: 252
legacyFeatured: false
legacyTop: false
---
### Java 9 模块化（Project Jigsaw）概述
Java 9 最重要的新特性就是 **模块系统（Java Platform Module System, JPMS）**。它把过去只有 *包-级* 封装的 Java 平台，提升到了 *模块-级* 封装与依赖管理，让 JDK 和你的应用都能够：

* **显式声明依赖**——编译期即可验证缺失或循环依赖  
* **强封装**——只导出真正需要的 API，内部实现不可见  
* **可裁剪**——借助 `jlink` 生成只含必需模块的精简运行时  
* **可维护**——更清晰的边界、更易于演进和重构

---

### 1. 核心概念一览

| 概念 | 关键字 | 说明 |
|------|--------|------|
| **模块（module）** | `module` | 一组包的集合及其依赖声明 |
| **模块描述符** | `module-info.java` | 位于模块根目录，声明导出/依赖/服务等 |
| **导出包** | `exports` | 向其他模块公开的 API 包 |
| **依赖模块** | `requires` | 声明编译与运行所需的其他模块 |
| **传递依赖** | `requires transitive` | 下游依赖者自动获得该依赖 |
| **可选依赖** | `requires static` | 仅编译期需要，运行期可缺失 |
| **反射开放** | `opens` | 运行时反射可访问的包（JAXB、JSON 绑定等必需） |
| **服务加载** | `uses` / `provides … with` | JPMS 化的 ServiceLoader 机制 |
| **模块路径** | `--module-path` | 替代 classpath 的搜索路径 |
| **未命名模块** |  –  | 传统 classpath 上的类自动落入此模块，便于渐迁 |
| **自动模块** | JAR 文件名 | 未携带模块描述符的普通 JAR，被推断为模块（不推荐长期依赖） |


### 2. 一个最小示例

```
src/
└─ com.example.greeting/
   ├─ module-info.java
   └─ com/example/greeting/Greeter.java
```

**module-info.java**

```java
module com.example.greeting {
    exports com.example.greeting;   // 只导出 API 包
}
```

**Greeter.java**

```java
package com.example.greeting;

public class Greeter {
    public static String hello(String name) {
        return "Hello, " + name;
    }
}
```

**编译并运行**

```bash
# 编译成模块
javac -d mods/com.example.greeting \
      src/com.example.greeting/module-info.java \
      src/com.example.greeting/com/example/greeting/Greeter.java

# 运行（--module <模块名>/<主类>）
java --module-path mods \
     --module com.example.greeting/com.example.greeting.Greeter
```

### 3. 与类路径的对比

| 特性 | classpath | module-path |
|------|-----------|-------------|
| 可显式声明依赖 | ✗ | ✓ |
| 编译期缺失包报错 | ✗（运行时 `NoClassDefFoundError`） | ✓ |
| 循环依赖检测 | ✗ | ✓ |
| 访问控制粒度 | `public` 对所有可见 | 只有导出包对依赖者可见 |
| 服务注册 | 约定 `META-INF/services` | 模块描述符中的 `uses/provides` |
| 版本冲突（JAR Hell） | 容易发生 | 通过图解析及强封装减少冲突 |

### 4. 迁移与兼容

1. **保留 classpath**  
   旧代码可直接运行在未命名模块中，无需立刻重写。
2. **逐步模块化**  
   - 给自家 JAR 加 `module-info.java`→成为真实模块  
   - 对第三方尚未模块化的 JAR，可临时放在 classpath 或自动模块上
3. **工具支持**  
   - `jdeps` 检查依赖与模块化建议  
   - `jlink` 拼装定制运行时镜像  
   - `jmod` 打包平台-相关模块归档


### 5. 服务加载示例

```java
module com.example.spi {
    exports com.example.spi;
}

module com.example.impl {
    requires com.example.spi;
    provides com.example.spi.GreetingService with
             com.example.impl.ChineseGreeting;
}

module com.example.app {
    requires com.example.spi;
    uses     com.example.spi.GreetingService;
}
```

运行时 `ServiceLoader.load(GreetingService.class)` 即可拿到所有提供者，实现了 **松耦合扩展点**。


### 6. 典型坑点 & 提示

| 场景 | 解决思路 |
|------|---------|
| **反射失败**：`IllegalAccessException` | 在导出包之外使用反射 → `opens` 包或 `--add-opens` |
| **split-package 冲突** | 同一包被不同模块包含 → 重命名或合并 |
| **深层库未模块化** | 继续走 classpath，或在 `--patch-module` 中临时合并 |
| **第三方框架依赖反射** | 给其包加 `opens`，或使用命令行参数 `--add-opens` |


### 7. 与后续版本的关系

* **Java 11–17**：模块系统语义基本稳定，仅工具和标准模块更新  
* **Java 21 (LTS)**：继续以模块形式交付 JDK，JPMS 依然是平台基石  
* **静态插件/Native Image**：GraalVM 等依赖 JPMS 元数据进行闭包分析

## 小结

* **模块化 ≠ OSGi**——JPMS 深度集成在编译器、运行时、工具链与 JDK 本身  
* 把“依赖”“封装”“服务”“镜像”四件事一次性解决  
* 迁移可循序渐进：从 *零改动* 兼容到 *全模块化*，工具链全程护航

如果你想看更完整的实战示例（例如 Gradle/Maven 构建、jlink 镜像脚本或如何在 Spring Boot 中启用模块化），告诉我一声，我可以进一步演示。
