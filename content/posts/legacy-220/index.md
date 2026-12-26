---
title: "SseEmitter 原理详解"
date: 2025-04-15T15:18:47+08:00
lastmod: 2025-04-24T09:31:58+08:00
description: "1. SSE 与 SseEmitter 的基本概念 1.1 什么是 SSE - Server-Sent Events SSE 是一种基于 HTTP 协议的单向通信方式。 - 服务器通过保持一个长连接（HTTP 长连接）的方式，不断向客户端推送数据。 - 客户端（通常用 JavaScript 中的 EventSource 对象）会订阅该连接，并实时接收来..."
categories: ["开发"]
tags: []
draft: false
toc: true
legacyId: 220
legacyFeatured: false
legacyTop: false
---
## 1. SSE 与 SseEmitter 的基本概念

### 1.1 什么是 SSE

- **Server-Sent Events (SSE)** 是一种基于 HTTP 协议的单向通信方式。
- 服务器通过保持一个长连接（HTTP 长连接）的方式，不断向客户端推送数据。
- 客户端（通常用 JavaScript 中的 `EventSource` 对象）会订阅该连接，并实时接收来自服务器的消息。
- 数据传输格式为纯文本，Content-Type 通常设置为 `text/event-stream`。

### 1.2 SseEmitter 在 Spring 中的定位

- **SseEmitter** 是 Spring 框架提供的一个类，继承自 `ResponseBodyEmitter`，专门用于实现 SSE 推送。
- 它可以让开发者在处理 HTTP 请求时，**异步**地向客户端持续发送数据，而不用等待整个响应完成再返回。
- 开发者可以手动调用 `send()` 方法推送数据，并在数据发送完成后调用 `complete()` 或遇到异常时调用 `completeWithError()`。


## 2. SseEmitter 的原理详解

### 2.1 基础机制

- **响应流管理**：当控制器返回一个 `SseEmitter` 对象时，Spring 会启动异步处理，将 HTTP 响应流交给 SseEmitter 管理。此时响应头会自动设置为 `text/event-stream`，保证客户端能按照 SSE 方式解析数据。
- **数据推送**：通过调用 `emitter.send(data)` 方法，可以将数据块写入响应流。通常数据会按照 SSE 的格式发送，比如：
  - 每条数据前可加上 `data:` 前缀（也可以有 `id:`、`event:`、`retry:` 等），并以换行符结束。
- **异步执行**：由于推送数据的过程可能需要一定时间（例如等待、计算、轮询等），通常会在一个新的线程或任务队列中执行，避免阻塞当前线程。
- **回调机制**：SseEmitter 提供了 `setOnCompletion()`、`setOnTimeout()` 和 `setOnError()` 方法，可以在连接关闭、超时或发生错误时执行回调处理，便于资源清理和日志记录。

### 2.2 内部实现

- **底层扩展**：SseEmitter 继承自 ResponseBodyEmitter，利用 Spring MVC 异步请求处理的底层机制（Servlet 3.0+ 的异步支持）。
- **输出流缓冲**：每一次调用 `send()`，其实是向 HTTP 响应的输出流写入一段数据。由于客户端使用长连接不断接收数据，服务器端在发送数据时会定期刷新缓冲区，确保数据及时到达客户端。
- **超时控制**：可以在构造 SseEmitter 时指定超时参数，超时后 Spring 会自动调用 `complete()` 方法关闭连接。开发者也可以自行处理超时事件，进行重试或其他逻辑。

## 3. 常用示例

以下给出一个常见的 Spring Boot Controller 示例，展示如何使用 SseEmitter 实现服务器推送数据的场景。

### 示例代码

```java
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;
import org.springframework.web.servlet.mvc.method.annotation.SseEmitter;

import java.io.IOException;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;
import java.util.concurrent.TimeUnit;

@RestController
public class SseController {

    // 定义一个固定线程池，也可以使用 Spring 提供的 TaskExecutor
    private final ExecutorService executor = Executors.newSingleThreadExecutor();

    @GetMapping("/sse-stream")
    public SseEmitter stream() {
        // 指定连接超时时间为 60 秒，如不指定则使用默认值
        SseEmitter emitter = new SseEmitter(60000L);

        // 设置完成回调，当连接关闭时执行
        emitter.onCompletion(() -> System.out.println("SSE 连接已完成"));
        // 设置超时回调
        emitter.onTimeout(() -> {
            System.out.println("SSE 连接超时");
            emitter.complete();
        });
        // 设置错误回调
        emitter.onError(e -> System.out.println("SSE 连接发生错误：" + e.getMessage()));

        // 异步发送数据
        executor.submit(() -> {
            try {
                // 模拟发送 5 条消息，每条消息间隔 1 秒
                for (int i = 1; i <= 5; i++) {
                    // SSE 的消息格式中，通常不需要手动添加 "data:" 前缀，Spring 会处理
                    emitter.send("Message " + i);
                    // 模拟业务处理延迟
                    TimeUnit.SECONDS.sleep(1);
                }
                // 发送完成后调用 complete() 通知客户端连接可关闭
                emitter.complete();
            } catch (IOException | InterruptedException ex) {
                // 如果出现异常，调用 completeWithError() 通知客户端
                emitter.completeWithError(ex);
            }
        });

        return emitter;
    }
}
```

### 代码详解

- **SseEmitter 构造**：`new SseEmitter(60000L)` 创建一个超时为 60 秒的连接。你也可以不指定超时参数，但建议设置以防止无限挂起的连接。
- **异步执行**：通过 `executor.submit()` 在独立线程中模拟连续发送消息。这样不会阻塞控制器线程，提高系统吞吐能力。
- **发送消息**：使用 `emitter.send()` 方法向客户端推送数据。每发送一条消息后休眠 1 秒，模拟实际场景中消息的间隔。
- **结束处理**：消息发送完毕后调用 `emitter.complete()` 结束 SSE 连接。如果在发送过程中遇到异常，调用 `emitter.completeWithError(ex)`，并通过回调打印错误信息。
- **回调注册**：通过 `onCompletion()`、`onTimeout()` 和 `onError()` 方法注册事件回调，方便开发者在不同状态下进行相应处理（如资源清理、日志记录、通知其他业务逻辑等）。


## 4. 前端接收 SSE 消息示例

在前端，可以使用 JavaScript 的 `EventSource` 对象订阅 SSE 数据流。下面是一个简单示例：

```javascript
// 创建一个 EventSource 对象，连接到 SSE 服务端点
const eventSource = new EventSource('http://localhost:8080/sse-stream');

// 监听服务端发送的消息
eventSource.onmessage = function(event) {
    console.log('收到消息：', event.data);
};

// 可选：监听错误事件
eventSource.onerror = function(event) {
    console.error('SSE 发生错误', event);
};
```

这一段代码展示了如何订阅 `/sse-stream` 接口，并实时输出接收到的消息。

## 5. 应用场景与注意事项

### 5.1 应用场景

- **实时数据推送**：如股票行情、新闻推送、实时监控数据等场景。
- **异步事件提醒**：如用户在线通知、消息提醒、状态更新等。
- **资源轻量级更新**：与 WebSocket 相比，SSE 的实现较为简单，适用于单向消息传递，对服务器资源开销较小。

### 5.2 注意事项

- **连接数量与超时**：SSE 连接是长连接，对服务器资源有一定要求。需要合理配置超时和连接数，防止资源过载。
- **网络环境影响**：中间代理服务器或负载均衡器可能会影响长连接，请确保环境配置支持长连接。
- **单向通信**：SSE 只支持服务器向客户端单向推送，如果需要双向通信，应考虑 WebSocket。
