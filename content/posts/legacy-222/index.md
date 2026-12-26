---
title: "Mock Server 使用详解"
date: 2025-04-16T23:09:53+08:00
lastmod: 2025-04-24T11:34:23+08:00
description: "1. MockServer 简介 - 主要用途 - 服务虚拟化 ：模拟后端 REST、SOAP、TCP、HTTPS 等各种协议的接口。 - 集成测试与端到端测试 ：隔离测试目标，避免因外部服务不可用而影响测试结果。 - 契约测试 ：通过创建预期响应，确保服务间的接口符合约定。 - 演示和开发 ：在真实服务开发完成前，为前端或其他依赖方提供稳定的接口。..."
categories: ["测试"]
tags: []
draft: false
toc: true
legacyId: 222
legacyFeatured: false
legacyTop: false
---
## 1. MockServer 简介

- **主要用途**
  - **服务虚拟化**：模拟后端 REST、SOAP、TCP、HTTPS 等各种协议的接口。
  - **集成测试与端到端测试**：隔离测试目标，避免因外部服务不可用而影响测试结果。
  - **契约测试**：通过创建预期响应，确保服务间的接口符合约定。
  - **演示和开发**：在真实服务开发完成前，为前端或其他依赖方提供稳定的接口。
- **部署方式**
   MockServer 可以以多种方式部署：
  - **独立服务器**：通过 Docker 容器或可执行的 Jar 文件。
  - **嵌入式使用**：作为 JUnit 测试的一部分集成在代码中，便于自动化集成测试。

## 2. 启动 MockServer

### 2.1 以独立服务器方式启动

- **使用可执行 Jar 文件**
   下载 MockServer 可执行 Jar 后，通过命令行启动：

  ```bash
  java -jar mockserver-netty-5.x.x-jar-with-dependencies.jar -serverPort 1080
  ```

  这样就会在指定端口（``1080``）上启动一个 MockServer 实例。

- **使用 Docker**
   如果你熟悉 Docker，可以通过以下命令启动 MockServer：

  ```bash
  docker run -d -p 1080:1080 mockserver/mockserver
  ```

  这会在容器中运行 MockServer，并将内部 1080 端口映射到主机的 1080 端口。

### 2.2 嵌入式使用（JUnit 测试）

你可以在 Java 单元测试中嵌入 MockServer。示例：

```java
import org.junit.After;
import org.junit.Before;
import org.junit.Test;
import org.mockserver.integration.ClientAndServer;
import static org.mockserver.model.HttpRequest.request;
import static org.mockserver.model.HttpResponse.response;

public class MyServiceTest {

    private ClientAndServer mockServer;

    @Before
    public void startServer() {
        mockServer = ClientAndServer.startClientAndServer(1080);
    }

    @After
    public void stopServer() {
        mockServer.stop();
    }

    @Test
    public void testServiceCall() {
        // 设置预期请求和响应
        mockServer.when(
            request()
                .withMethod("GET")
                .withPath("/api/data")
        ).respond(
            response()
                .withStatusCode(200)
                .withHeader("Content-Type", "application/json")
                .withBody("{ \"message\": \"Hello World\" }")
        );

        // 在这里调用使用 /api/data 的服务代码
        // 验证调用结果是否符合预期
    }
}
```

这种方式便于自动化测试，同时可以在测试结束后关闭 MockServer，避免占用资源。


## 3. 期望（Expectations）配置

MockServer 的核心功能在于配置“期望”（Expectation），即模拟对于特定请求返回预定义响应。以下是配置期望的几个关键点：

### 3.1 请求匹配

MockServer 使用**匹配器**来确定哪种请求应该返回特定响应。匹配规则可以基于：

- **URL 路径**（例如 `/api/data`）
- **请求方法**（GET、POST、PUT、DELETE 等）
- **查询参数**
- **请求头信息**
- **请求体内容**

示例：

```java
mockServer.when(
    request()
        .withMethod("POST")
        .withPath("/api/submit")
        .withHeader("Content-Type", "application/json")
        .withBody("{\"key\":\"value\"}")
).respond(
    response()
        .withStatusCode(201)
        .withBody("Created")
);
```

这个配置表示：当收到一个 POST 请求、路径为 `/api/submit`、头信息包含 `Content-Type: application/json` 且请求体为 `{"key":"value"}` 时，返回状态码 201 并返回字符串 "Created"。

### 3.2 响应配置

对于每个期望，你可以设置响应属性，如：

- **状态码**
   设置 HTTP 状态码，如 200、201、404 等。

- **响应头**
   可以添加一个或多个响应头：

  ```java
  .withHeader("Content-Type", "application/json")
  ```

- **响应体**
   支持字符串、JSON、XML 等格式的数据。

- **延时**
   模拟网络延迟，使用 `withDelay`：

  ```java
  .withDelay(TimeUnit.SECONDS, 2)
  ```

### 3.3 动态响应与回调

在某些场景下，需要基于请求内容动态生成响应，MockServer 提供了**回调**支持：

```java
mockServer.when(
    request()
        .withPath("/api/dynamic")
).respond(httpRequest -> {
    // 根据请求自定义响应逻辑
    String param = httpRequest.getQueryStringParameter("name").get(0);
    return response()
        .withStatusCode(200)
        .withBody("Hello, " + param);
});
```

这种方式可以根据请求中的参数生成个性化响应，更灵活地模拟实际服务行为。


## 4. 高级功能

### 4.1 流式传输（Chunked Transfer Encoding）

对于需要模拟长连接、实时数据推送或者服务器发送事件（SSE）的场景，你可以配置响应使用分块传输：

```java
mockServer.when(
    request()
        .withMethod("GET")
        .withPath("/stream")
).respond(
    response()
        .withStatusCode(200)
        .withHeader("Transfer-Encoding", "chunked")
        .withHeader("Content-Type", "text/event-stream")
        .withBody("data: First message\n\n" +
                  "data: Second message\n\n")
);
```

这样客户端在处理响应时会逐块接收数据，而不会等待完整响应生成完毕。

### 4.2 请求验证与日志记录

MockServer 提供了接口来验证请求是否按预期发送。例如，在测试结束时可以验证是否收到特定请求：

```java
import static org.mockserver.verify.VerificationTimes.exactly;

mockServer.verify(
    request()
        .withMethod("GET")
        .withPath("/api/data"),
    exactly(1)
);
```

同时，MockServer 内部会记录请求及响应日志，方便后期调试和故障排查。

### 4.3 多协议支持

除了 HTTP 模拟外，MockServer 还支持模拟：

- HTTPS 请求（通过配置 SSL 参数）
- TCP、SMPP 或其他基于文本协议的接口

## 5. 配置管理与集成

- **配置管理**
   你可以使用 REST API 远程管理 MockServer 的期望。通过 HTTP 请求添加、修改或删除期望：

  ```bash
  curl -v -X PUT "http://localhost:1080/mockserver/expectation" -d '{
      "httpRequest": {
          "method": "GET",
          "path": "/api/data"
      },
      "httpResponse": {
          "statusCode": 200,
          "body": "{\"message\":\"Hello World\"}"
      }
  }'
  ```

  这种方式对于在容器化部署或分布式环境中动态调整配置非常有用。

- **集成 CI/CD 工具**
   由于 MockServer 可以自动化启动与关闭，在集成测试、持续集成中无缝融合。例如，在 Maven/Gradle 测试阶段启动嵌入式 MockServer 实例进行测试。
