---
title: "Arthas 常见用法"
date: 2025-04-21T17:26:56+08:00
lastmod: 2025-04-23T16:21:40+08:00
description: "1. 附加到目标进程 用途 ：在目标 JVM 上启动 Arthas 2. 查看类的加载信息 用途 ：确认某个类是否已被加载，以及它由哪个 ClassLoader 加载 3. 反编译并查看类源代码 用途 ：快速查看某个类的 Java 级实现 4. 跟踪方法调用（Trace） 用途 ：打印方法的入参、出参、异常，以及可选的代码行号 5. 监控方法性能（Mo..."
categories: ["开发"]
tags: []
draft: false
toc: true
legacyId: 237
legacyFeatured: false
legacyTop: false
---
### 1. 附加到目标进程  
**用途**：在目标 JVM 上启动 Arthas  
```bash
$ jps                           # 列出所有 Java 进程及 PID
$ attach 12345                  # 连接到 PID 为 12345 的进程
```


### 2. 查看类的加载信息  
**用途**：确认某个类是否已被加载，以及它由哪个 ClassLoader 加载  
```bash
arthas> sc -d com.example.*      # 搜索包名为 com.example 的所有类
arthas> sc com.example.UserService
```

### 3. 反编译并查看类源代码  
**用途**：快速查看某个类的 Java 级实现  
```bash
arthas> jad com.example.UserService  
# 如果要将反编译结果输出到本地文件：
arthas> jad -d /tmp decompiled com.example.UserService
```

### 4. 跟踪方法调用（Trace）  
**用途**：打印方法的入参、出参、异常，以及可选的代码行号  
```bash
arthas> trace com.example.UserService login
arthas> trace com.example.UserService login --parameter-types java.lang.String,int --lines
```

### 5. 监控方法性能（Monitor）  
**用途**：统计调用次数、耗时分布，发现热点或慢调用  
```bash
arthas> monitor com.example.UserService login --interval 5 --threshold 200
# 每 5 秒输出一次统计，超过 200ms 打警告
```


### 6. 实时查看线程状况  
**用途**：查看所有线程堆栈，也可过滤或跟踪特定线程  
```bash
arthas> thread                     # 列出所有线程及状态
arthas> thread -n http             # 过滤线程名中含 “http” 的线程
arthas> tt 42                      # 跟踪线程 ID 为 42 的执行过程
```


### 7. 导出堆快照（Heap Dump）  
**用途**：线下分析内存泄漏或对象分布  
```bash
arthas> heapdump /tmp/app-heap.bin
# 然后用 MAT/jHat 等工具打开 /tmp/app-heap.bin 分析
```


### 8. 查看和触发 GC  
**用途**：快速查看当前堆使用情况，或手动触发一次 GC  
```bash
arthas> jmap -heap                 # 打印堆当前使用情况
arthas> gc                         # 触发垃圾回收
```


### 9. 打印 JVM 启动参数和环境  
**用途**：确认 JVM 启动时的配置  
```bash
arthas> vmoption                   # 查看 -Xmx、-Xms、-XX:* 配置
arthas> sysenv                     # 查看系统环境变量
```


> **小贴士**  
> - 在生产环境慎用 `trace`、`watch`，可加 `--condition` 或 `--threshold` 限制输出量。  
> - 对大量输出的命令，可配合 `script /tmp/log` + `tt /tmp/log` 保存并回放。  
> - 任意命令后都可输入 `help <command>` 查看详细参数说明。  

这些场景涵盖了绝大多数日常线上问题诊断需求，掌握它们可大幅提高排查效率。
