---
title: "OpenNMS 编译及远程调试"
date: 2025-03-28T08:44:08+08:00
lastmod: 2025-04-23T16:11:12+08:00
description: "OpenNMS编译及远程调试 前提及注意事项 1. 请至少准备 8g 的机器 2. 安装 17 的 java 版本 3. 部分依赖需要访问外网，请科学上网 4. PostgreSQL 需要 17 版本以下 1、拉取源码 https://github.com/OpenNMS/opennms 2、运行pl脚本 3、启动idea远程调试java 8001端口..."
categories: ["开发"]
tags: []
draft: false
toc: true
legacyId: 189
legacyFeatured: false
legacyTop: false
---
# OpenNMS编译及远程调试
## 前提及注意事项
1. 请至少准备``8g``的机器
2. 安装``17``的``java``版本
3. 部分依赖需要访问外网，请科学上网
4. ``PostgreSQL``需要``17``版本以下
## 1、拉取源码

##  https://github.com/OpenNMS/opennms

## 2、运行pl脚本

```shell
ulimit -n 65535
sudo apt install bzip2
./clean.pl
./compile.pl -DskipTests （-T 1C 多线程执行)
./assemble.pl -p dir
./target/opennms-33.1.4/bin/runjava -s
./target/opennms-33.1.4/bin/install -dis
./target/opennms-33.1.4/bin/opennms -vt start
```

## 3、启动idea远程调试java 8001端口
{{< external-image src="https://pic.ashersu.cn/aurora/articles/f6a786f31fa34f2526adf1e00f851fd7.png" alt="image.png" >}}
## 4、页面默认端口 ``8980``

## 报错处理
### 1、./assemble.pl测试用例执行失败
更换执行 ``./assemble.pl -p dir -DskipTests``
### 2、编译时会打包源码，如自定义maven仓库的位置，请放在源码外面，否则会将maven仓库打包进源码的tar包里。
### 3、执行脚本出现用户不存在或权限不足的问题
{{< external-image src="https://pic.ashersu.cn/aurora/articles/1c779fd7a5fcf593506fa570a1ad5378.png" alt="image.png" >}}
{{< external-image src="https://pic.ashersu.cn/aurora/articles/0914f8196fcc26baf925079d5e44bb84.png" alt="1744158781314.png" >}}
调整``runjava``、``install``、``opennms``脚本的``RUNAS=root``
{{< external-image src="https://pic.ashersu.cn/aurora/articles/4d262e1d75f5ac4430796b7c42318b48.png" alt="image.png" >}}
