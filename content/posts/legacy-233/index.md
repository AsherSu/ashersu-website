---
title: "集成TraceId、出入参的拦截器"
date: 2025-04-21T02:57:51+08:00
lastmod: 2025-04-23T16:59:06+08:00
description: "1. TraceIdFilter：生成并注入 traceId 在 application.properties （或 logback.xml ）里，记得在日志 pattern 中加上 %X{traceId} ，才能把它打印出来： 2. RequestResponseInterceptor：记录入参和出参 注意 ：要打印 请求体 和 响应体 ，我们在 F..."
categories: ["开发"]
tags: []
draft: false
toc: true
legacyId: 233
legacyFeatured: false
legacyTop: false
---
> ```xml
> <!-- 日志和 MDC -->
> <dependency>
>   <groupId>org.slf4j</groupId>
>   <artifactId>slf4j-api</artifactId>
> </dependency>
> <!-- Spring WebMVC -->
> <dependency>
>   <groupId>org.springframework.boot</groupId>
>   <artifactId>spring-boot-starter-web</artifactId>
> </dependency>
> ```

## 1. TraceIdFilter：生成并注入 traceId

```java
package com.example.config;

import java.io.IOException;
import java.util.UUID;

import javax.servlet.FilterChain;
import javax.servlet.ServletException;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;

import org.slf4j.MDC;
import org.springframework.core.Ordered;
import org.springframework.core.annotation.Order;
import org.springframework.stereotype.Component;
import org.springframework.web.filter.OncePerRequestFilter;

@Component
@Order(Ordered.HIGHEST_PRECEDENCE)
public class TraceIdFilter extends OncePerRequestFilter {

    public static final String TRACE_ID_KEY = "traceId";
    public static final String HEADER_TRACE_ID = "X-Trace-Id";

    @Override
    protected void doFilterInternal(HttpServletRequest request, 
                                    HttpServletResponse response, 
                                    FilterChain filterChain)
            throws ServletException, IOException {

        // 1. 生成 traceId
        String traceId = UUID.randomUUID().toString();
        // 2. 放入 MDC，日志里就能通过 %X{traceId} 来输出
        MDC.put(TRACE_ID_KEY, traceId);
        // 3. 同时写到响应头，方便下游系统追踪
        response.setHeader(HEADER_TRACE_ID, traceId);

        try {
            filterChain.doFilter(request, response);
        } finally {
            // 4. 清理，避免内存泄漏
            MDC.remove(TRACE_ID_KEY);
        }
    }
}
```

在 `application.properties`（或 `logback.xml`）里，记得在日志 pattern 中加上 `%X{traceId}`，才能把它打印出来：

```properties
# application.properties
logging.pattern.console=%d{HH:mm:ss.SSS} [%thread] %-5level %logger{36} - %msg [%X{traceId}]%n
```


## 2. RequestResponseInterceptor：记录入参和出参

> **注意**：要打印 **请求体** 和 **响应体**，我们在 Filter 里先用 Spring 的 `ContentCachingRequestWrapper`/`ContentCachingResponseWrapper` 把它们缓存一下，这样在拦截器里才能多次读取。

```java
package com.example.interceptor;

import java.io.UnsupportedEncodingException;
import java.util.Collections;
import java.util.Enumeration;
import java.util.Map;

import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;

import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.slf4j.MDC;
import org.springframework.stereotype.Component;
import org.springframework.util.StreamUtils;
import org.springframework.web.servlet.HandlerInterceptor;
import org.springframework.web.util.ContentCachingRequestWrapper;
import org.springframework.web.util.ContentCachingResponseWrapper;

import com.example.config.TraceIdFilter;

@Component
public class RequestResponseInterceptor implements HandlerInterceptor {

    private static final Logger logger = LoggerFactory.getLogger(RequestResponseInterceptor.class);

    @Override
    public boolean preHandle(HttpServletRequest request, 
                             HttpServletResponse response, 
                             Object handler) throws Exception {

        // 只对包装过的 Request/Response 做处理
        if (!(request instanceof ContentCachingRequestWrapper) 
         || !(response instanceof ContentCachingResponseWrapper)) {
            return true;
        }
        ContentCachingRequestWrapper  req  = (ContentCachingRequestWrapper) request;
        ContentCachingResponseWrapper resp = (ContentCachingResponseWrapper) response;

        String traceId = MDC.get(TraceIdFilter.TRACE_ID_KEY);
        String uri     = req.getRequestURI();
        String method  = req.getMethod();

        // —— 打印入参 ——
        logger.info("[{}] ▶ Request  {} {}", traceId, method, uri);

        // 1) Query + Form 参数
        Map<String, String[]> params = req.getParameterMap();
        if (!params.isEmpty()) {
            params.forEach((k, v) -> 
                logger.info("[{}]    Param {} = {}", traceId, k, String.join(",", v))
            );
        }

        // 2) Headers
        logger.info("[{}]    Headers:", traceId);
        Enumeration<String> names = req.getHeaderNames();
        Collections.list(names)
                   .forEach(h -> 
                       logger.info("[{}]      {}: {}", traceId, h, req.getHeader(h))
                   );

        // 3) Body（JSON/Form）
        byte[] buf = req.getContentAsByteArray();
        if (buf.length > 0) {
            String charset = req.getCharacterEncoding() != null
                           ? req.getCharacterEncoding()
                           : "UTF-8";
            try {
                String body = new String(buf, charset);
                logger.info("[{}]    Body: {}", traceId, body);
            } catch (UnsupportedEncodingException e) {
                logger.warn("[{}]    Could not parse request body", traceId, e);
            }
        }

        return true;
    }

    @Override
    public void afterCompletion(HttpServletRequest request, 
                                HttpServletResponse response, 
                                Object handler, Exception ex) 
            throws Exception {
        if (!(response instanceof ContentCachingResponseWrapper)) {
            return;
        }
        ContentCachingResponseWrapper resp = (ContentCachingResponseWrapper) response;
        String traceId = MDC.get(TraceIdFilter.TRACE_ID_KEY);

        // —— 打印出参 ——
        int status = resp.getStatus();
        byte[] buf = resp.getContentAsByteArray();
        String payload = "";
        if (buf.length > 0) {
            String charset = resp.getCharacterEncoding() != null
                           ? resp.getCharacterEncoding()
                           : "UTF-8";
            try {
                payload = new String(buf, charset);
            } catch (UnsupportedEncodingException ignored) {}
        }
        logger.info("[{}] ◀ Response {} - Body: {}", traceId, status, payload);

        // 一定要把 response body 写回去
        resp.copyBodyToResponse();
    }
}
```

## 3. 注册拦截器

```java
package com.example.config;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.context.annotation.Configuration;
import org.springframework.web.servlet.config.annotation.InterceptorRegistry;
import org.springframework.web.servlet.config.annotation.WebMvcConfigurer;

import com.example.interceptor.RequestResponseInterceptor;

@Configuration
public class WebMvcConfig implements WebMvcConfigurer {

    @Autowired
    private RequestResponseInterceptor loggingInterceptor;

    @Override
    public void addInterceptors(InterceptorRegistry registry) {
        registry
          .addInterceptor(loggingInterceptor)
          .addPathPatterns("/**")
          .order(Ordered.LOWEST_PRECEDENCE);
    }
}
```

### 效果

1. 每个请求都会先生成一个 `traceId`（`X-Trace-Id` 响应头 + MDC）
2. 日志里 `[%X{traceId}]` 总能对应到具体请求
3. `RequestResponseInterceptor` 打印了 URI、方法、所有参数、Headers、Body，以及最终的 HTTP Status 和响应体

这样就完成了「全链路 TraceId + 入参/出参」的拦截器集成。
