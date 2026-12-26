---
title: "18-Docker 安装部署 ELK"
date: 2024-12-29T15:16:06+08:00
lastmod: 2025-04-01T08:32:59+08:00
description: "!NOTE deviantony/docker-elk: The Elastic stack ELK powered by Docker and Compose. github.com https://github.com/deviantony/docker-elk"
categories: ["运维"]
tags: []
draft: false
toc: true
legacyId: 151
legacyFeatured: false
legacyTop: false
---
> [!NOTE]
>
> [deviantony/docker-elk: The Elastic stack (ELK) powered by Docker and Compose. (github.com)](https://github.com/deviantony/docker-elk)

```shell
git clone https://github.com/deviantony/docker-elk
cd docker-elk
vim .env
```

```shell
docker compose up setup
docker compose up
```

```shell
docker compose down -v setup
docker compose down -v
```
