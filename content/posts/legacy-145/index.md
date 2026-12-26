---
title: "11-Docker工具管理(runlike )"
date: 2024-12-29T15:15:57+08:00
lastmod: 2025-04-01T08:29:51+08:00
description: "pip安装 安装runlike 查看启动参数 从镜像导出Dockerfile 然后通过whaler命令输出镜像的dockerfile文件"
categories: ["运维"]
tags: []
draft: false
toc: true
legacyId: 145
legacyFeatured: false
legacyTop: false
---
## pip安装
```
yum install -y python-pip
```
## 安装runlike
```
pip install runlike 
```
## 查看启动参数
```
[root@chaos confluence]# runlike -p mysql
docker run \
        --name=mysql \
        --hostname=91a49e924281 \
        --mac-address=02:42:ac:11:00:05 \
        --env=MYSQL_ROOT_PASSWORD=juzhen@123 \
        --env=PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin \
        --env=GOSU_VERSION=1.14 \
        --env=MYSQL_MAJOR=5.7 \
        --env=MYSQL_VERSION=5.7.37-1debian10 \
        --volume=/opt/mysql/data:/var/lib/mysql \
        --volume=/opt/mysql/conf.d:/etc/mysql \
        --volume=/var/lib/mysql \
        -p 3306:3306 \
        --expose=33060 \
        --restart=always \
        --detach=true \
        mysql:5.7.37 \
        mysqld
```
## 从镜像导出Dockerfile
```
alias whaler="docker run -t --rm -v /var/run/docker.sock:/var/run/docker.sock:ro pegleg/whaler"
```
## 然后通过whaler命令输出镜像的dockerfile文件
```
whaler -sV=1.36 镜像ID
```
