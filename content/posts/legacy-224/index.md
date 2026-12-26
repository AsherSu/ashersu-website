---
title: "Java Stream 使用详解"
date: 2025-04-18T10:24:16+08:00
lastmod: 2025-04-23T16:00:00+08:00
description: "1 | 核心模型与执行时机 | 术语 | 含义 | | ------------------------ | ------------------------------------------------------------ | | 数据源 Source | 可被遍历的结构： Collection 、数组、 Files.lines Path 、生..."
categories: ["开发"]
tags: []
draft: false
toc: true
legacyId: 224
legacyFeatured: false
legacyTop: false
---
## 1 | 核心模型与执行时机



| 术语                     | 含义                                                         |
| ------------------------ | ------------------------------------------------------------ |
| **数据源 (Source)**      | 可被遍历的结构：`Collection`、数组、`Files.lines(Path)`、生成器等 |
| **流水线 (Pipeline)**    | **零到多**个 *中间操作* + **一个** *终端操作* 组成；所有中间操作 *惰性* 计算，直到终端操作触发 |
| **无状态 vs. 有状态**    | `map/filter` 不依赖前序元素；`sorted/distinct` 需要缓冲整个批次 |
| **短路 (Short‑circuit)** | `anyMatch/findFirst/limit` 等遇到满足条件即提前终止          |

流水线每处理一个元素时，会按 *链式回调* 自顶向下执行，避免额外集合创建。[Oracle 文档](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/stream/Stream.html)

## 2 | 打开一条流：常用创建方式

```java
// 集合与数组
Stream<String> s1 = list.stream();
IntStream s2 = Arrays.stream(intArr);

// 静态工厂
Stream<String> s3 = Stream.of("A", "B");
Stream<Integer> oneOrNone = Stream.ofNullable(possibleNull);

// 迭代 / 生成无限流
Stream<BigInteger> powers2 = Stream.iterate(BigInteger.ONE, n -> n.shiftLeft(1));
Stream<Double> randoms   = Stream.generate(Math::random);

// Builder + try‑with‑resources
try (Stream<String> lines = Files.lines(Path.of("log.txt"))) { ... }
```

`Stream::builder` 适合动态拼装元素，而 `generate/iterate` 产生的无限流一定要配合 `limit` 等短路操作，否则会跑到 “天荒地老”。[Oracle 文档](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/stream/Stream.html)

## 3 | 中间操作精讲

### 3.1 常用无状态操作

```java
map       // 一对一映射
filter    // 过滤
flatMap   // 一对多展开
mapMulti  // JDK 16：手写 one‑to‑many，避免产生中间 Stream（详见下例）
peek      // 调试用，带副作用
```

#### `mapMulti` 示例

```java
Stream.of("root:/a/b", "tmp:/x")
      .mapMulti((path, sink) ->  // sink = Consumer
          Path.of(path).forEach(p -> sink.accept(p.toString())))
      .forEach(System.out::println);
```

`mapMulti` 由调用者控制 “往下游喂几个元素”，比 `flatMap` 少一层 `Stream` 包装，GC 压力更低。[Medium](https://medium.com/@vikas.taank_40391/understadning-mapmulti-afa4bdd965f2?utm_source=chatgpt.com)[Baeldung](https://www.baeldung.com/java-mapmulti?utm_source=chatgpt.com)

### 3.2 有状态&短路操作



| 操作                          | 说明             | 版本 |
| ----------------------------- | ---------------- | ---- |
| `distinct`, `sorted`, `boxed` | 需全局或批次缓冲 | 8    |
| `limit/skip`                  | 截断             | 8    |
| `takeWhile/dropWhile`         | 按条件截断       | 9    |

> **性能提醒**：`sorted().limit(N)` 会先排序整个流，再截断；若你只想保留 Top‑N，考虑 `Collector.of`+`PriorityQueue`。

### 3.3 ✨ JDK 22 Preview：Gatherers

*Gatherer* 是 “自定义 **中间** 操作” 的正式扩展点，类似 `Collector` 之于终端操作。可用来实现窗口、zip 等库里没有而你又想要的操作：

```java
Gatherer<Integer, ?, List<Integer>> windows =
        Gatherer.ofSequential(
                () -> new ArrayDeque<Integer>(),
                (q, i, next) -> { q.add(i); if (q.size() == 3) next.accept(List.copyOf(q)); },
                q -> {});           // finisher

stream.gather(windows)   // <-- 新方法
      .forEach(System.out::println);
```

要启用需在编译/运行时加 `--enable-preview --release 22`。[OpenJDK](https://openjdk.org/jeps/461?utm_source=chatgpt.com)[Oracle 文档](https://docs.oracle.com/en/java/javase/22/core/stream-gatherers.html?utm_source=chatgpt.com)


## 4 | 终端操作 & Collectors



| 类别          | 代表方法                                              | Tips                                                         |
| ------------- | ----------------------------------------------------- | ------------------------------------------------------------ |
| **遍历/消费** | `forEach`, `forEachOrdered`                           | 有并发写时请用同步容器                                       |
| **缩减**      | `reduce`, `anyMatch`, `findFirst`                     | 注意可并行化的 *associative* 约束                            |
| **收集**      | `collect`, `toList()` (JDK 16+), `toSet()`, `joining` | `Stream.toList()` 直接返回 *不可变 List*；不再需要 `collect(Collectors.toList())`。[blogs.oracle.com](https://blogs.oracle.com/javamagazine/post/the-hidden-gems-in-java-16-and-java-17-from-streammapmulti-to-hexformat?utm_source=chatgpt.com) |
| **统计**      | `count`, `summaryStatistics()`                        | `Collectors.summarizingInt/Long/Double` 一步拿到 min/max/avg 等 |

#### `teeing` 例：一次遍历求平均值与个数 (JDK 12+)

```java
var result = list.stream()
    .collect(Collectors.teeing(
        Collectors.averagingDouble(Person::score),
        Collectors.counting(),
        (avg, cnt) -> Map.of("avg", avg, "count", cnt)));
```


## 5 | 并行流：何时加 `.parallel()`？

- **CPU‑密集**、任务均匀且数量 ≫ CPU 核心时收益最大。
- Spliterator 应准确报告 `CHARACTERISTICS.SIZED`，让 Fork/Join 能均衡拆分。
- 切忌混入锁、I/O、数据库调用，否则线程争用让速度 “负优化”。
- 自行测量：`Serial vs. Parallel` 的分界点受数据量、核心数、JVM 参数多因素影响。

## 6 | 易踩坑速查

1. **Stream 用过即关**：执行完终端操作后流被 *consumed*，不能复用；否则抛 `IllegalStateException`。
2. **带副作用的 `peek/forEach`**：在并行流 + 非线程安全容器场景容易数据错乱。
3. **装箱 / 拆箱**：`IntStream` 等原始类型流可避免 `Integer` 的装箱成本。
4. **`Collectors.toList()` 返回不可变**：若要可变列表请用 `toCollection(ArrayList::new)`。
5. **无限流忘记短路**：忘掉 `limit` 会让程序永远跑下去。

## 7 | 进阶：写你自己的 Collector / Gatherer

### 7.1 Collector 五件套

```java
Collector<T,A,R> of(
    Supplier<A> container,
    BiConsumer<A,T> accumulator,
    BinaryOperator<A> combiner,
    Function<A,R> finisher,
    Characteristics... cs)
```

- 若 `finisher` 是恒等函数，可加 `IDENTITY_FINISH` 让并行流跳过一次拷贝。
- 想做 “Top N” 排序可在 `accumulator` 里维护 `PriorityQueue`，并在 `combiner` 合并。

### 7.2 Gatherer 场景举例

- *zip*：把两个数据源拉链式合并
- *window*：滑动窗口求平均
- *peekOrdered*：带顺序保证的调试

官方 JEP 461 给出了完整 API 及更多示例，值得通读一遍。[Blog | Payara](https://blog.payara.fish/introducing-stream-gatherers-jep-461-for-enhanced-java-stream-operations?utm_source=chatgpt.com)[Gunnar Morling](https://www.morling.dev/blog/zipping-gatherer/?utm_source=chatgpt.com)


## 8 | 参考与延伸阅读

- **JEP 461 – Stream Gatherers (Preview)** (概念、SPI 设计)[OpenJDK](https://openjdk.org/jeps/461?utm_source=chatgpt.com)
- **Oracle Stream API 文档（JDK 21）** (权威接口说明)[Oracle 文档](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/stream/Stream.html)
- **Oracle Java Magazine：Hidden Gems in Java 16/17** ( `toList`, `mapMulti` 等)[blogs.oracle.com](https://blogs.oracle.com/javamagazine/post/the-hidden-gems-in-java-16-and-java-17-from-streammapmulti-to-hexformat?utm_source=chatgpt.com)
- **Baeldung / Medium 系列文章** ( `mapMulti` 实战、流式编程常见模式)
