---
title: "Caffeine 原理详解"
date: 2025-04-21T12:40:06+08:00
lastmod: 2025-04-23T17:18:57+08:00
description: "1. Caffeine 简介与特点 - 高性能与高并发 Caffeine 设计时充分考虑了多线程环境，通过使用非阻塞算法、无锁数据结构和高效的内部策略，保证了在高并发场景下的稳定表现。 - 灵活的缓存配置 Caffeine 支持多种缓存失效策略和配置选项，如： - 大小限制 ：通过 maximumSize 或 maximumWeight 限制缓存大小，..."
categories: ["开发"]
tags: []
draft: false
toc: true
legacyId: 235
legacyFeatured: false
legacyTop: false
---
## 1. Caffeine 简介与特点

- **高性能与高并发**
   Caffeine 设计时充分考虑了多线程环境，通过使用非阻塞算法、无锁数据结构和高效的内部策略，保证了在高并发场景下的稳定表现。
- **灵活的缓存配置**
   Caffeine 支持多种缓存失效策略和配置选项，如：
  - **大小限制**：通过 `maximumSize` 或 `maximumWeight` 限制缓存大小，并采用类似 Window-TinyLFU 的缓存淘汰算法。
  - **时间失效**：支持基于写入/访问时间的失效策略，如 `expireAfterWrite` 与 `expireAfterAccess`。
  - **刷新机制**：可配置 `refreshAfterWrite` 以实现缓存更新而非淘汰。
  - **弱引用/软引用**：支持 `weakKeys`、`weakValues` 和 `softValues` 对象引用策略，方便在内存紧张时进行回收。
- **同步与异步加载**
   Caffeine 提供了同步加载（`LoadingCache`）和异步加载（`AsyncCache`）两种加载方式，满足不同场景的数据加载需求。
- **设计灵感与优势**
   Caffeine 的设计灵感部分借鉴于 Guava Cache，但在性能、灵活性及配置上有显著提升，尤其在大并发访问或大缓存规模场景中表现更佳。


## 2. 工作原理与架构

- **缓存算法策略**
   Caffeine 采用了基于 Window-TinyLFU 的缓存淘汰策略。该策略综合了 LFU（Least Frequently Used）与 LRU（Least Recently Used）思想，首先通过一个短期缓存窗口捕捉最近访问的数据，再利用 TinyLFU 机制进行长期存储的数据淘汰判断，使得缓存命中率得到提升。
- **数据加载流程**
   对于 `LoadingCache`，当缓存中不存在请求的 key 时，会调用预先设置的加载函数（Loader）来生成缓存数据。通过这种方式，业务逻辑可以完全依赖缓存库来实现自动加载数据的机制。
- **失效与刷新机制**
  - **失效策略**：配置的失效时间到达后，缓存中的条目将被自动移除或标记失效。
  - **刷新策略**：与失效不同，刷新策略允许在条目过期前后台异步更新数据，从而避免请求时的较长延时。
- **并发控制**
   内部通过无锁算法和细粒度同步技术实现高效的并发处理，降低了线程竞争和锁开销，确保在多核环境下有较好的扩展性。


## 3. 常用示例

### 示例 1：创建一个简单的 Cache

利用 `Caffeine.newBuilder()` 构建一个简单的 Cache，对应键不存在时返回 null。

```
java复制import com.github.benmanes.caffeine.cache.Cache;
import com.github.benmanes.caffeine.cache.Caffeine;

import java.util.concurrent.TimeUnit;

public class SimpleCacheExample {
    public static void main(String[] args) {
        // 构建一个基本的 Cache，缓存大小限制为100个条目，写入后10分钟失效
        Cache<String, String> cache = Caffeine.newBuilder()
                .maximumSize(100)
                .expireAfterWrite(10, TimeUnit.MINUTES)
                .build();

        // 添加数据
        cache.put("key1", "value1");

        // 获取数据，若不存在则返回 null
        String value = cache.getIfPresent("key1");
        System.out.println("Retrieved value: " + value);
    }
}
```

### 示例 2：使用 LoadingCache 自动加载数据

`LoadingCache` 支持在缓存中不存在对应 key 时自动调用加载函数获取数据。

```
java复制import com.github.benmanes.caffeine.cache.LoadingCache;
import com.github.benmanes.caffeine.cache.Caffeine;

import java.util.concurrent.TimeUnit;

public class LoadingCacheExample {
    public static void main(String[] args) {
        // 构建一个 LoadingCache，当 key 不存在时，会自动调用指定的加载函数来生成数据
        LoadingCache<String, String> loadingCache = Caffeine.newBuilder()
                .maximumSize(100)
                .expireAfterWrite(10, TimeUnit.MINUTES)
                .build(key -> { 
                    // 模拟加载数据：可以是从数据库、远程服务中加载
                    return "Data for " + key; 
                });
        
        // 通过 get 方法自动加载数据
        String data = loadingCache.get("user123");
        System.out.println("Loaded data: " + data);
    }
}
```

### 示例 3：使用 AsyncCache 实现异步加载

对于高延迟数据加载场景，异步缓存可以将数据加载过程放在后台，减少调用阻塞时间。

```java
java复制import com.github.benmanes.caffeine.cache.AsyncCache;
import com.github.benmanes.caffeine.cache.Caffeine;

import java.util.concurrent.CompletableFuture;
import java.util.concurrent.ExecutionException;
import java.util.concurrent.TimeUnit;

public class AsyncCacheExample {
    public static void main(String[] args) {
        // 构建一个异步缓存
        AsyncCache<String, String> asyncCache = Caffeine.newBuilder()
                .maximumSize(100)
                .expireAfterWrite(10, TimeUnit.MINUTES)
                .buildAsync();

        // 异步加载数据
        CompletableFuture<String> future = asyncCache.get("user456", key -> {
            // 模拟耗时加载，返回异步结果
            return "Async Data for " + key;
        });

        // 等待结果并输出
        try {
            String asyncData = future.get();
            System.out.println("Async loaded data: " + asyncData);
        } catch (InterruptedException | ExecutionException e) {
            e.printStackTrace();
        }
    }
}
```
