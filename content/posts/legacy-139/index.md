---
title: "04-Docker镜像管理"
date: 2024-12-29T15:05:33+08:00
lastmod: 2025-01-05T19:52:29+08:00
description: "搜索Docker镜像 docker官方hub仓库地址： https://hub.docker.com/ 获取Docker镜像 可以使用docker pull命令来从仓库获取所需要的镜像。下面的例子将从Docker Hub仓库下载一个Centos操作系统的镜像 查看docker镜像 镜像的ID唯一标识了镜像，如果ID相同,说明是同一镜像。 TAG信息来区..."
categories: ["运维"]
tags: []
draft: false
toc: true
legacyId: 139
legacyFeatured: false
legacyTop: false
---
## 搜索Docker镜像
```
docker search centos       #搜索所有centos的docker镜像
```

docker官方hub仓库地址：[](https://hub.docker.com/)

## 获取Docker镜像
可以使用docker pull命令来从仓库获取所需要的镜像。下面的例子将从Docker Hub仓库下载一个Centos操作系统的镜像

```
[root@docker ~]# docker pull centos #获取centos镜像
[root@192e168e56e11 ~]# docker pull alpine  获取最小的镜像文件
[root@192e168e56e11 ~]# docker pull docker.io/nginx  获取nginx镜像
[root@docker ~]# docker run -it centos /bin/bash    #完成后可以使用该镜像创建一个容器
[root@5284d42eeb3a /]#
```

## 查看docker镜像
镜像的ID唯一标识了镜像，如果ID相同,说明是同一镜像。

TAG信息来区分不同发行版本，如果不指定具体标记,默认使用latest标记信息。

```
docker images
```

## 删除Docker镜像
如果要移除本地的镜像,可以使用docker rmi命令(在删除镜像之前先用docker rm删除依赖于这个镜像的所有容器)。注意docker rm 命令是移除容器。

```
docker rmi imageID  #删除docker镜像
```

## 导出Docker镜像
如果要导出镜像到本地文件,可以使用docker save命令。

```
docker save centos > /opt/centos.tar.gz  #导出docker镜像至本地
docker save -o /root/xxx.tar  <name>

```

## 导入Docker镜像
可以使用docker load从本地文件中导入到本地docker镜像库

```
docker load < /opt/centos.tar.gz 

docker load -i /root/xxx.tar
```


## 制作Docker镜像

1. docker commit命令

2.使用docker build和Dockerfile文件

示例制作一个tomcat镜像，制作步骤：
```
docker commit 提交一个正在运行的容器为一个新的镜像
 
1.拉取一个基础镜像
docker pull centos
 
2.创建一个交互式容器
docker run -it --name=mycentos centos：latest
 
3.上传软件到容器中
docker cp  xxx.tar  mycentos:/root/
 
4.在容器中安装软件
 
5. 将交互式的容器提交为一个新的镜像
docker commit mycentos myomcat
```


容器打包

1.容器打包
```
docker export -o /root/xx.tar  <name>
```
2.导入容器
```
docker import xx.tar <name>:latest
```
