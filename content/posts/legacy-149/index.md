---
title: "14-docker时区和中文问题"
date: 2024-12-29T15:16:06+08:00
lastmod: 2025-04-01T08:32:52+08:00
description: "Docker容器时区 1.容器生成后（复制主机的时间文件） 直接复制 如果本机时区不正确： 2.容器生成前（进入dockerfile里面设置） docker 容器中中文乱码 dockerfile 制作中文和上海时区的镜像"
categories: ["运维"]
tags: []
draft: false
toc: true
legacyId: 149
legacyFeatured: false
legacyTop: false
---
## Docker容器时区

### 1.容器生成后（复制主机的时间文件）

直接复制 
```
docker cp /etc/localtime 【容器ID或者NAME】:/etc/localtime
```

如果本机时区不正确：
```
在容器中创建文件：

mkdir -p /usr/share/zoneinfo/Asia

在宿主机上面执行命令，拷贝时区文件：

docker cp /usr/share/zoneinfo/Asia/Shanghai 容器ID或容器名:/usr/share/zoneinfo/Asia

如果还是不行，则进入容器内部执行：

 cp /usr/share/zoneinfo/Asia/Shanghai /etc/localtime

```


### 2.容器生成前（进入dockerfile里面设置）
```
dpckerfile中加入

RUN ln -sf /usr/share/zoneinfo/Asia/Shanghai /etc/localtime
RUN echo 'Asia/Shanghai' > /etc/timezone

```
## docker 容器中中文乱码

```
apt-get install language-pack-zh-hans

echo  LANG=\"zh_CN.UTF-8\"  >> /etc/environment
echo  LANGUAGE=\"zh_CN:zh:en_US:en\"  >> /etc/environment
locale-gen zh_CN.UTF-8
echo "export LC_ALL=\"C.UTF-8\"" >> /etc/bash.bashrc
```

dockerfile

```
ENV LANG C.UTF-8
```

## 制作中文和上海时区的镜像

```
FROM ubuntu:20.04

# 设置时区为上海
ENV TZ=Asia/Shanghai
RUN ln -snf /usr/share/zoneinfo/$TZ /etc/localtime && echo $TZ > /etc/timezone

# 安装中文字体
RUN apt-get update && apt-get install -y \
    language-pack-zh-hans \
    fonts-wqy-microhei \
    fonts-wqy-zenhei \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/*

# 设置中文环境变量
ENV LANG zh_CN.UTF-8
ENV LANGUAGE zh_CN:zh
ENV LC_ALL zh_CN.UTF-8

CMD ["/bin/bash"]

```
