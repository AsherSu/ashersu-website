---
title: "Caffeine 缓存库指南：原理、用法与最佳实践"
date: 2026-11-24T00:05:00+08:00
description: "系统介绍 Caffeine 本地缓存的 W-TinyLFU 淘汰机制、同步与异步缓存用法、过期刷新策略和工程实践。"
categories:
  - Java
tags:
  - Caffeine
  - 本地缓存
  - W-TinyLFU
  - Java
  - 性能优化
draft: false
---

## 1. 概念

- **Caffeine 是什么？**
    
    一款基于 Java 8+ 的高性能、本地（in‑process）缓存库，主打极低延迟与高吞吐。可视作 Google Guava Cache 的继任者与性能升级版。
    
- **适用场景**
    
    需要毫秒级读写、在 JVM 内缓存热点数据、避免跨进程/网络开销，但不要求分布式一致性的场景。
    
- **核心优势**
    - W‑TinyLFU 驱动的智能淘汰策略，高命中率。
    - 精细化到纳秒级别的过期控制。
    - 与 Guava Cache API 高度兼容，迁移成本低。
    - 可观测性：内置统计、JFR 事件、Meters 集成。

---

## 2. 原理

| 机制 | 说明 |
| --- | --- |
| **数据结构** | 并发哈希表 + 多级条目队列（window → probation → protected） |
| **淘汰算法** | **W‑TinyLFU**：结合 Window LRU 与 Segmented LRU + TinyLFU 高频计数器。兼顾高频与近期访问。 |
| **并发控制** | 无锁读 (volatile + Unsafe) + 分段 CAS 写，最大化并行度。 |
| **时间特性** | 纳秒级计时器，支持 expireAfterWrite / expireAfterAccess / refreshAfterWrite。 |
| **容量约束** | maximumSize / maximumWeight（自定义 Weigher）与自动驱逐。 |
| **异步化** | AsyncCache & CompletableFuture，适配非阻塞加载与刷新。 |

**运行流程**：

1. **写入**：条目先进入 *window queue*；超过窗口后按频次竞争进入 *probation/protected* 区。
2. **访问**：命中时提升频次计数；高频但较老的条目会被保留。
3. **淘汰**：容量超限时，候选条目与受保护条目经 TinyLFU 高频比较，低频者被驱逐。

---

## 3. 简单使用

> Maven
> 

```xml
<dependency>
  <groupId>com.github.ben-manes.caffeine</groupId>
  <artifactId>caffeine</artifactId>
  <version>3.2.6</version>
</dependency>

```

> 创建同步缓存
> 

```java
Cache<String, User> cache = Caffeine.newBuilder()
    .maximumSize(10_000)
    .expireAfterWrite(Duration.ofMinutes(10))
    .build();

// 写入
cache.put("u:42", user);
// 读取，可能为 null
User u = cache.getIfPresent("u:42");

```

> 使用 LoadingCache 自动加载
> 

```java
LoadingCache<Long, Article> articles = Caffeine.newBuilder()
    .expireAfterAccess(Duration.ofMinutes(5))
    .build(id -> db.fetchArticle(id));

Article a = articles.get(123L); // 缓存未命中时自动调用 loader

```

---

## 4. 复杂使用

### 4.1 异步缓存

```java
AsyncCache<String, Profile> asyncCache = Caffeine.newBuilder()
    .maximumSize(50_000)
    .expireAfterWrite(Duration.ofHours(1))
    .buildAsync();

CompletableFuture<Profile> future = asyncCache.get("jane", k -> api.fetchProfileAsync(k));

```

### 4.2 自定义权重 & 写透/读穿

```java
Cache<String, byte[]> imageCache = Caffeine.newBuilder()
    .maximumWeight(100, MemoryUnit.MB)
    .weigher((k, v) -> v.length)
    .writer(CacheWriter.disabledWriter()) // 配合 DB 写穿
    .build();

```

### 4.3 刷新与策略组合

```java
LoadingCache<Long, Price> prices = Caffeine.newBuilder()
    .refreshAfterWrite(Duration.ofMinutes(2))
    .expireAfterAccess(Duration.ofMinutes(10))
    .executor(Executors.newFixedThreadPool(4))
    .build(id -> pricingService.fetch(id));

```

### 4.4 监听 & 指标

```java
cache.policy().expireAfterWrite().ifPresent(policy -> ...);
CacheStats stats = cache.stats();
registry.gauge("cache.hitRate", stats::hitRate);

```

---

## 5. 最佳实践

1. **容量优先级**：
    - 若条目大小大致相等，用 `maximumSize`；大小差异大则用 `maximumWeight + weigher`。
2. **过期策略**：
    - `expireAfterWrite` 用于数据写后失效；`expireAfterAccess` 用于热点保活。
    - 同时使用时，取两者中较早者失效。
3. **刷新 vs 失效**：
    - **高可用场景**选 `refreshAfterWrite`，避免同步请求打穿底层。Loader 应幂等且可重入。
4. **异步加载**：
    - 推荐默认 `buildAsync()` + `CompletableFuture`，避免阻塞线程池。
5. **避坑提示**：
    - 切勿缓存 `null`，使用 `Optional` 或自定义 sentinel。
    - 不要在 loader 内部再次同步调用 `cache.get`，防止递归。
    - 对大型对象（≥1 MB）考虑轻量代理或外部化存储。
6. **监控与压测**：
    - 开启 `recordStats()` 并定期分析命中率、负载因子。
    - 压测重点关注 GC 时间与堆占用，评估容量大小。
7. **迁移自 Guava**：
    - API 基本兼容；若使用 `CacheBuilder`, 替换为 `Caffeine.newBuilder()` 即可。
    - 注意 `refreshAfterWrite` 语义：Caffeine 默认异步刷新，不阻塞读。

---

### 参考资料

- Ben Manes. *Caffeine: A high performance caching library for Java*.
- ACMQueue Article: "TinyLFU: A Highly Efficient Cache Admission Policy".
- 官方 Wiki & Javadoc。

> 有任何疑问或想深入讨论，可在下方评论或提出修改建议。
>
