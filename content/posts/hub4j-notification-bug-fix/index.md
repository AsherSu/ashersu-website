---
title: "我如何定位并修复 hub4j/github-api 开源项目 Bug"
date: 2026-06-19T21:12:00+08:00
description: "复盘 GHNotificationStream 将空值写入 If-Modified-Since 请求头导致 GitHub API 返回 422 的修复过程。"
categories:
  - 开源
tags:
  - GitHub API
  - Java
  - 开源贡献
  - Bug 修复
draft: false
---

我在使用 `hub4j/github-api` 的通知流功能时，遇到了 GitHub API 返回 `422` 的问题：

```text
Unable to parse If-Modified-Since request header.
Please make sure value is in an acceptable format.
```

最终修复通过 [PR #1984](https://github.com/hub4j/github-api/pull/1984) 合并，并关联了 [Issue #1985](https://github.com/hub4j/github-api/issues/1985)。

## 从错误响应定位请求头

错误信息明确指向 `If-Modified-Since`，因此排查重点不是响应解析，而是通知请求的构造过程。在 `GHNotificationStream.fetch()` 中，请求会复用上一次响应的 `Last-Modified` 值：

```java
req.setHeader("If-Modified-Since", lastModified);
```

问题在于 `lastModified` 并不总是存在。当它为 `null` 时，请求构造层最终可能发送字符串形式的 `"null"`。这不是合法的 HTTP 日期，GitHub API 因而返回 422。

## 最小修复

这个问题不需要重构整个通知流。正确修复是只在值存在时设置条件请求头：

```java
if (lastModified != null) {
    req.setHeader("If-Modified-Since", lastModified);
}
```

这种修改保持了已有正常路径：当服务端返回 `Last-Modified` 时，后续轮询仍然可以使用条件请求；当值缺失时，则发送普通请求。

## 补充回归测试

仅修改一行代码不足以证明问题不会再次出现。我补充了通知接口的 WireMock 数据，并在已有通知测试中增加再次迭代的场景，使测试能够覆盖缺少 `Last-Modified` 后继续请求的路径。

测试的关键不是断言某个私有变量为空，而是复现外部可观察行为：连续读取通知时不应发送值为 `"null"` 的请求头，也不应收到 422。

## 这次贡献的收获

开源项目修复需要控制改动范围，并理解项目已有测试方式。相比在本地添加特殊兼容逻辑，把可复现问题、最小修复和回归测试一起提交，更容易得到维护者确认。

这个 Bug 也说明了一个常见边界：可选响应头不应该未经判断直接复制到下一次请求。对外部 API 的请求头、游标和分页链接，都应显式处理缺失情况。
