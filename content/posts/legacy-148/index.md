---
title: "15-Docker镜像分析之dive"
date: 2024-12-29T15:16:06+08:00
lastmod: 2025-04-01T08:30:52+08:00
description: "Docker 镜像分析之 dive 官方地址 https://github.com/wagoodman/dive https://github.com/wagoodman/dive 要分析 Docker 映像，只需使用映像 tag/id/digest 运行 dive 即可 或者您可以直接使用 docker 命令潜水 {{ }}"
categories: ["运维"]
tags: []
draft: false
toc: true
legacyId: 148
legacyFeatured: false
legacyTop: false
---
## Docker 镜像分析之 dive


官方地址 [https://github.com/wagoodman/dive](https://github.com/wagoodman/dive)


要分析 Docker 映像，只需使用映像 tag/id/digest 运行 dive 即可

```
dive <your-image-tag>
```
或者您可以直接使用 docker 命令潜水


```
alias dive="docker run -ti --rm  -v /var/run/docker.sock:/var/run/docker.sock wagoodman/dive"
dive <your-image-tag>

# for example
dive nginx:latest
```

{{< external-image src="./img/dive.jpg" alt="" >}}
