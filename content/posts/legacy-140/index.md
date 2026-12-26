---
title: "07-Docker容器管理"
date: 2024-12-29T15:05:33+08:00
lastmod: 2025-01-05T19:52:42+08:00
description: "容器 Docker 容器是一个开源的应用容器引擎，让开发者可以打包他们的应用以及依赖包到一个可移植的容器中，然后发布到任何流行的Linux机器上，也可以实现虚拟化。容器是完全使用沙箱机制，相互之间不会有任何接口（类似 iPhone 的 app）。几乎没有性能开销,可以很容易地在机器和数据中心中运行。最重要的是,他们不依赖于任何语言、框架包括系统。 创建..."
categories: ["运维"]
tags: []
draft: false
toc: true
legacyId: 140
legacyFeatured: false
legacyTop: false
---
## 容器
Docker 容器是一个开源的应用容器引擎，让开发者可以打包他们的应用以及依赖包到一个可移植的容器中，然后发布到任何流行的Linux机器上，也可以实现虚拟化。容器是完全使用沙箱机制，相互之间不会有任何接口（类似 iPhone 的 app）。几乎没有性能开销,可以很容易地在机器和数据中心中运行。最重要的是,他们不依赖于任何语言、框架包括系统。

### 创建容器
```
docker container run -d nginx
```
??? note "详细操作"
    ```
    [root@localhost ~]# docker container run -d nginx
    Unable to find image 'nginx:latest' locally
    latest: Pulling from library/nginx
    c229119241af: Pull complete 
    2215908dc0a2: Pull complete 
    08c3cb2073f1: Pull complete 
    18f38162c0ce: Pull complete 
    10e2168f148a: Pull complete 
    c4ffe9532b5f: Pull complete 
    Digest: sha256:2275af0f20d71b293916f1958f8497f987b8d8fd8113df54635f2a5915002bf1
    Status: Downloaded newer image for nginx:latest
    3bc84e24e8ea9668487bf3e55c1612a8a1f34c39d8bc2e2c83cdf3a37bbd1f0e
    [root@localhost ~]# docker ps
    CONTAINER ID        IMAGE               COMMAND                  CREATED             STATUS              PORTS               NAMES
    baa8b4bef4ae        nginx               "nginx -g 'daemon of…"   20 seconds ago      Up 19 
    seconds       80/tcp              nostalgic_neumann
    ```

### 创建容器参数



### 创建容器（创建完毕后自动进入容器）
```
docker run --name centos01 -it centos/centos-ssh:v3 /bin/bash 
```
### 创建容器（创建完毕后自动进入容器,退出自动删除容器）
```
docker run --name centos01 --rm -it centos/centos-ssh:v1 /bin/bash 
```
### 创建容器（执行命令完毕后自动删除容器）
```
docker run --name centos01 --rm -it centos/centos-ssh:v3 /bin/bash -c "ls -l /root ; hostname"
```
### 创建容器（挂载目录）
```
docker run --name centos01 -v /root/centos-ssh:/root/centos-ssh -v /root/test01:/root/test01 -it centos/centos-ssh:v3 /bin/bash 
```
### 创建容器（映射端口）
```
docker run --name centos02 -it --rm -p 8000:22 centos/centos:2021-11-04
```
### 创建容器（映射端口,后台运行）
```
docker run --name centos02 -it -d -p 8000:22 centos/centos:2021-11-04
```
### 创建容器（映射端口,后台运行,容器自动启动）

```
docker run --name centos-base -it --restart=always -d -p 8000:22 centos/centos-base:7.6.1810
```
### 启动已终止容器
可以使用docker stop来终止一个运行中的容器。
```
docker stop 961fd1162c2f #停止容器
```
此外，当Docker容器中指定的应用终结时，容器也自动终止。例如启动一个终端的容器，用户通过exit命令或者ctrl+d来退出终端时，所创建的容器立刻终止。

终止状态的容器可以用docker ps -a命令看到,也可以通过docker start ID 命令来启动容器。

极端方式停止容器(不推荐)

```
[root@867e6627a194 ~]# docker ps -a -q 

[root@867e6627a194 ~]# docker kill $(docker ps -a -q) 
```

## 守护进程运行

更多的时候，需要让Docker容器在后台以守护形式运行。此时可以通过添加-d参数来实现

## 删除容器

查看所有容器当前状态

```
[root@867e6627a194 ~]# docker ps -a #查看所有容器当前状态
CONTAINER ID IMAGE COMMAND CREATED STATUS PORTS NAMES
867e6627a194 centos “/bin/bash” 16 minutes ago Up 5 minutes mydocker
c599b569f387 centos “/bin/echo hehe” 19 minutes ago Exited (0) 19 minutes ago fervent_torvalds
302f39c202c9 nginx “/bin/bash” 2 hours ago Up 2 hours 80/tcp, 443/tcp mynginx
[root@867e6627a194 ~]#
```
docker rm +容器ID或者名称，删除运行的容器，-f即可

```
[root@867e6627a194 ~]# docker rm c599b569f387       #删除已经停止的容器
c599b569f387
[root@867e6627a194 ~]# docker rm -f 302f39c202c9    #删除正在运行的容器
302f39c202c9
```
在容器启动时，使用--rm参数，在容器退出时，会自动删除，在自己实验的时候很好用

```
[root@docker ~]# docker run --rm centos echo "hello world"
hello world
```
杀掉所有正在运行的容器（危险）

```
[root@docker ~]# docker kill $(docker ps -a -q)
80c583f13d27
```
删除所有正在运行的容器（危险）

```
[root@linux-node1 ~]# docker rm $(docker ps -a -q)
```

## 进入容器
docker attach是Docker自带的命令。下面示例如何使用该命令。
```

[root@docker ~]# docker ps -a
CONTAINER ID IMAGE COMMAND CREATED STATUS PORTS NAMES
867e6627a194 centos “/bin/bash” 10 minutes ago Exited (127) 47 seconds ago mydocker
[root@docker ~]# docker start 867e6627a194  #启动已经停止的容器
867e6627a194
[root@docker ~]# docker attach 867e6627a194 #通过docker attach进入
[root@867e6627a194 /]#
```
但是使用attach命令有时候并不方便。当多个窗口同时attach到同一个容器的时候，所有的窗口都会同步显示,当某个窗口因命令阻塞时,其他窗口也无法执行操作了。

使用attach进入,使用此方法进入的话，只要一退出容器，容器就会自动停止

```
[root@docker ~]# docker attach 80c583f13d27
```
使用nsenter进入容器，就不会退出了，推荐使用此方法！！！如果没有yum安装util-linux包即可，使用此方法exit，

```
[root@192e168e56e11 ~]# docker start 80c583f13d27
80c583f13d27
```
获取docker容器进程的pid

```
[root@docker ~]# docker inspect --format "{{.State.Pid}}" 80c583f13d27
49336
```
进入容器（1）

```
[root@docker ~]# nsenter -t 49336 -u -i -n -p
[root@80c583f13d27 ~]#
```
进入容器（2）

```
docker exec -it 80c583f13d27 bash
```
此方法生产环境也不推荐使用,可以使用nsenter


## nsenter命令
nsenter可以访问另一个进程的名字空间。nsenter需要有root权限

```
[root@docker ~]# yum install -y util-linux
#安装包中有需要用到的nsenter
[root@docker ~]# docker ps -a
CONTAINER ID IMAGE COMMAND CREATED STATUS PORTS NAMES
867e6627a194 centos “/bin/bash” 10 minutes ago Exited (127) 47 seconds ago mydocker
[root@docker ~]# docker start 867e6627a194 #启动已经关闭的容器
867e6627a194
[root@linux-node1 ~]# docker inspect --format "{{.State.Pid}}" 21498d811e31
18433
#找到容器的第一个进程PID
[root@linux-node1 ~]# nsenter -t 18433 -u -i -n -p -m
#通过这个PID连接到容器
[root@867e6627a194 ~]# exit
[root@docker ~]# docker ps
CONTAINER ID IMAGE COMMAND CREATED STATUS PORTS NAMES
867e6627a194 centos “/bin/bash” 13 minutes ago Up 2 minutes mydocker
```
编写成脚本快速进入容器空间

```
[root@192e168e56e11 ~]# docker start 66368a76eb82   #启动相关的docker镜像
[root@docker ~]# vim in.sh #编写成脚本快速进入容器空间
#!/bin/sh
PID=$(docker inspect --format "{{.State.Pid}}" $1) 
nsenter -t $PID -u -i -n -p 
[root@docker ~]# docker ps 
CONTAINER ID IMAGE COMMAND CREATED STATUS PORTS NAMES
867e6627a194 centos “/bin/bash” 15 minutes ago Up 4 minutes mydocker
[root@linux-node1 ~]# sh in.sh 21498d811e31 #执行脚本跟上容器ID快速进入
[root@867e6627a194 ~]
```
编写成脚本快速进入容器空间-2020-07-21

```
#!/bin/sh
PID=$(docker inspect --format "{{.State.Pid}}" $1) 
sudo nsenter --target $PID  --mount --uts --ipc --net --pid
```
这样我们就可以重复的进入docker的方法，生产环境用的比较多

```
[root@linux-node1 ~]# sh in.sh mydocker
[root@21498d811e31 ~]# exit
logout
[root@linux-node1 ~]# sh in.sh mydocker
[root@21498d811e31 ~]# exit
logout
```

## 容器转换镜像

将容器转换为镜像

```
docker commit 7bff it_tomcat:1.0
```
容器转换成镜像，只用复制id前几位就可以了

查看镜像

```
docker images
```
删除镜像

```
docker rmi  f5f2ae
```
进入容器

```
docker exec -it c_tomcat bash
```
压缩镜像

```
docker save -o it_tomcat.tar it_tomcat:1.0
```
还原镜像

```
docker load -i it_tomcat.tar
```
创建新容器

```
docker run -it --name=new_tomcat it_tomcat:1.0 bash 
```

## systemctl管理
最近在使用docker 构建centos7 容器时，发现无法使用systemctl 命令。后来万能的百度解决了问题，随记之以备后用。

解决办法：

```
docker run --privileged -it -d centos:7.6.1810 /usr/sbin/init
```
注意2点：1. --privileged 参数必须加，2. /usr/sbin/init作为容器的启动命令

验证方法：

```
docker exec -it $containerID bash #进入容器的bash命令行
systemctl #验证systemctl 命令是否可用
```
## 容器资源限制


### 内存限制¶
允许容器最多使用500M内存和100M的Swap，并禁用 OOM Killer：

```
docker run -d --name nginx03 --memory="500m" --memory-swap=“600m" --oom-kill-disable nginx
```
??? note "详细操作"
    ```
    [root@localhost ~]# docker run -d --memory='500m' nginx
    736c3390db1a1581737bb6b4f5ef1cb30a749d62e0cdfce593f955104ec022ed
    [root@localhost ~]# docker ps -l
    CONTAINER ID        IMAGE               COMMAND                  CREATED             STATUS              PORTS               NAMES
    736c3390db1a        nginx               "nginx -g 'daemon of…"   7 seconds ago       Up 6 seconds        80/tcp              musing_yonath
    [root@localhost ~]# docker sta
    stack  start  stats  
    [root@localhost ~]# docker stats 736c3390db1a

    CONTAINER ID        NAME                CPU %               MEM USAGE / LIMIT   MEM %               NET I/O             BLOCK I/O           PIDS
    736c3390db1a        musing_yonath       0.00%               1.355MiB / 500MiB   0.27%               656B / 0B           0B / 0B             2

    可以看到LIMIT 下面是500M内存，此时该容器使用的内存不会超过该宿主机机器的物理内存500M
    ```
### cpu限制¶
允许容器最多使用一个半的CPU：

```
docker run -d --name nginx04 --cpus="1.5" nginx
```
允许容器最多使用50%的CPU：
```
docker run -d --name nginx05 --cpus=".5" nginx
```
