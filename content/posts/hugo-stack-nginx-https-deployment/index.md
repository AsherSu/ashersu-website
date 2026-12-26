---
title: "Hugo Stack 博客从部署到 HTTPS 配置实录"
date: 2026-11-20T21:18:00+08:00
description: "记录 Hugo Stack 的构建、Nginx 静态站点部署、域名配置和 HTTPS 证书安装流程。"
categories:
  - 运维
tags:
  - Hugo
  - Nginx
  - HTTPS
  - Linux
draft: false
---

这个博客使用 Hugo 生成静态页面，主题采用 `hugo-theme-stack`，由 Nginx 对外提供访问。静态站点没有应用服务器和数据库，部署结构简单，但仍需要处理域名、证书、构建和回滚。

## 目录结构

站点源文件位于：

```text
/var/www/hugo-site
```

文章放在 `content/posts/<slug>/index.md`，使用页面包结构。文章图片可以与 `index.md` 放在同一目录，通过相对路径引用。

构建命令为：

```bash
cd /var/www/hugo-site
hugo --gc --minify
```

生成结果写入 `public` 目录，Nginx 只负责读取静态文件。

## Nginx 站点配置

HTTP 请求统一跳转到主域名 HTTPS，`www` 也跳转到主域名，避免同一内容出现多个地址。

```nginx
server {
    listen 80;
    server_name ashersu.cn www.ashersu.cn;
    return 301 https://ashersu.cn$request_uri;
}

server {
    listen 443 ssl http2;
    server_name ashersu.cn;

    root /var/www/hugo-site/public;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }
}
```

证书和私钥放在 Nginx 专用目录，私钥权限设置为 `600`。修改配置后先执行：

```bash
nginx -t
```

只有校验通过才重载 Nginx。

## baseURL 必须同步修改

启用域名和 HTTPS 后，Hugo 的 `baseURL` 也要调整：

```toml
baseURL = "https://ashersu.cn/"
```

否则页面中的 canonical、RSS 或静态资源地址可能仍指向旧 IP 或 HTTP。

## 发布和回滚

每次发布前备份 `content` 和配置文件，构建成功后再切换页面。验证内容包括首页、文章详情、归档、搜索、CSS、HTTP 跳转和证书域名。

如果构建失败，不应删除当前 `public`。更稳妥的方式是在临时目录完成构建，再原子切换目录；访问量较小时，也至少要保留发布前备份。

Hugo 的优势是内容源文件清晰、构建速度快、攻击面小。只要把备份、验证和证书续期纳入固定流程，就能保持稳定运行。
