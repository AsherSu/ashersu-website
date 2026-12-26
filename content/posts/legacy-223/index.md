---
title: "Java 函数式入参"
date: 2025-04-18T10:23:48+08:00
lastmod: 2025-04-23T16:01:08+08:00
description: "1 | 底层原理：为什么 Java 能“传函数”？ | 关键点 | 说明 | | ------------------------------------- | ------------------------------------------------------------ | | SAM（Single Abstract Method）类型 |..."
categories: ["开发"]
tags: []
draft: false
toc: true
legacyId: 223
legacyFeatured: false
legacyTop: false
---
## 1 | 底层原理：为什么 Java 能“传函数”？



| 关键点                                | 说明                                                         |
| ------------------------------------- | ------------------------------------------------------------ |
| **SAM（Single Abstract Method）类型** | 任意只含 1 个抽象方法的接口都能当“函数类型”使用；这类接口称为 *函数式接口*。 |
| **`@FunctionalInterface`**            | 可选注解，用来显式声明“我就是 SAM”；编译器会帮你检查只有一个抽象方法。 |
| **Lambda → `invokedynamic`**          | 编译期产生一段 *调用点（CallSite）记号*，运行期用`LambdaMetafactory`生成真正的实现类；因此 **非捕获式 Lambda ≈ 单例**，创建成本极低。 |
| **捕获 vs. 非捕获**                   | Lambda 里若引用了外部变量，就会变成“捕获式”（capture）；JVM 会把这些变量存进隐藏字段，等价于创建一个普通对象。 |

> ⚙️ 结论：绝大多数场景不用担心 Lambda 建对象的开销；只有在**极端高频或低延时**场景才需要关注捕获式 Lambda 的额外分配。


## 2 | 常用函数式接口一览

```java
Supplier<T>        // ()      -> T
Consumer<T>        // T       -> void
Predicate<T>       // T       -> boolean
Function<T,R>      // T       -> R
BiFunction<T,U,R>  // (T, U)  -> R
UnaryOperator<T>   // T       -> T      (Function 的特化)
BinaryOperator<T>  // (T, T)  -> T      (BiFunction 的特化)
```

除了 java.util.function 包，你还经常会遇到 **Runnable / Callable**（并发）和 **Comparator**（排序）等“历史遗留”函数式接口。


## 3 | 使用教程：把函数当作参数的 4 种典型写法

### 3.1 直接传 Lambda

```java
List<String> names = List.of("bob", "Alice", "David");

/* 把行为注入方法 */
names.forEach(s -> System.out.println(s.toUpperCase()));
```

### 3.2 方法引用 (Method Reference)

```java
// 静态方法
Stream.generate(Math::random).limit(3).forEach(System.out::println);

// 实例方法（已知接收者）
BufferedReader br = new BufferedReader(new FileReader("demo.txt"));
br.lines().map(String::trim).forEach(System.out::println);
```

### 3.3 自定义高阶函数

```java
// 定义：接收一个 Predicate，返回过滤后的列表
public static <T> List<T> filter(List<T> src, Predicate<T> cond) {
    return src.stream().filter(cond).toList();
}

// 调用：把“条件”逻辑注入
List<Integer> evens = filter(List.of(1,2,3,4), n -> n % 2 == 0);
```

### 3.4 组合与柯里化

```java
Predicate<String> nonEmpty = s -> !s.isEmpty();
Predicate<String> longerThan3 = s -> s.length() > 3;

// 组合
Predicate<String> valid = nonEmpty.and(longerThan3);

// 柯里化（BiFunction ➜ Function）
BiFunction<Integer,Integer,Integer> add = Integer::sum;
Function<Integer, IntUnaryOperator> adder = x -> y -> add.apply(x, y);
```


## 4 | 进阶技巧



| 技巧                   | 示例 / 说明                                                  |
| ---------------------- | ------------------------------------------------------------ |
| **函数合成**           | `Function<A,B> f; Function<B,C> g; Function<A,C> h = g.compose(f);` |
| **异常包装**           | Java 的函数式接口不允许抛受检异常，可写工具包装 `Function<T,R> sneaky = t -> { try { return dangerous(t);} catch(Exception e){ throw new RuntimeException(e);} };` |
| **泛型界限**           | `Comparator<? super T>`、`Function<? super T, ? extends R>` 能让 API 更灵活 |
| **并行流**             | `list.parallelStream().map(...).reduce(...)` ：并发传参天然适用 |
| **记录模式 (JDK 22+)** | `case Point(var x, var y) -> handler.apply(x, y)`：结合模式匹配解构后直接把字段当实参 |

## 5 | 常见坑与性能提醒

1. **捕获式 Lambda 重复创建**

   ```java
	for (int i = 0; i < 1_000_000; i++) {
       list.forEach(e -> sink.accept(e * scale)); // scale 每次循环都会捕获 → GC 压力
   }
   ```

   ➜ 把 `e -> e * scale` 提前提取到循环外或改为非捕获式。

2. **不要在公开 API 返回 Lambda 的实现类**
    Lambda 编译后类名形如 `Main$$Lambda$1/0x0000...`，非稳定；对外请返回接口类型。

3. **受检异常困境**
    标准接口不带受检异常；如果无法包 RuntimeException，可自定义 `<T,R, E extends Exception>` 的接口。

4. **链式调用可读性**
    超 3 层时考虑拆行或抽取命名函数，否则调试堆栈会很痛苦。

## 6 | 小结 & 建议阅读路径

1. **JLS §4.3** “Functional Interfaces” —— 语言规范视角
2. **《Java 8 in Action》Ch.3‑4** —— 上手 Lambda、Stream
3. **JEP 323 / 354 / 420** —— 了解 `var` Lambda 参数、Switch & Record Patterns 的演进
4. 多翻 `java.util.function`，IDE ⌘‑B 一路进去，看 JDK 源码的默认实现模式。


想把这些概念真正吃透，很好的练手方式是**写一个小工具库**：把你项目中重复出现的 if/for 提炼成接受 Lambda 的通用方法，然后再做一次“没有 Lambda”与“有 Lambda”版的对比 ☕️。

如果你有具体业务场景或 Java 版本限制，告诉我，我可以针对性给出实现示例或性能衡量方案！
