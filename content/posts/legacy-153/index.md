---
title: "19-Docker Harbor 安装"
date: 2024-12-29T15:16:51+08:00
lastmod: 2025-04-01T08:32:05+08:00
description: "1. 上传到服务器，进行解压缩 2. 修改配置文件 3. 导入镜像 4. 执行 prepar 5. 执行 install 脚本"
categories: ["运维"]
tags: []
draft: false
toc: true
legacyId: 153
legacyFeatured: false
legacyTop: false
---
## 1. 上传到服务器，进行解压缩

```bash
tar -zxf harbor-offline-installer-v2.1.3.tgz -C /usr/local/
```



## 2. 修改配置文件

```bash
cd /usr/local/harbor/
cp harbor.yml.tmp harbor.yml
vim harbor.yml
hostname: 192.168.10.107                 # 修改为本机IP

#https:                                 # 因为自己搭建未使用 https 所以注释
#  # https port for harbor, default is 443
#  port: 443
#  # The path of cert and key files for nginx
#  certificate: /your/certificate/path
#  private_key: /your/private/key/path
harbor_admin_password: Harbor12345      # admin 密码
```



## 3. 导入镜像

```shell
docker load -i harbor.<version.tgz>
```



## 4. 执行 prepar

```shell
./prepar
```



## 5. 执行 install 脚本

```shell
./install.sh
```
