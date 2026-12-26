---
title: "05-Docker网络管理"
date: 2024-12-29T15:05:33+08:00
lastmod: 2025-01-05T19:52:15+08:00
description: "容器的网络基础 1、docker0： 安装 docker 的时候，会生成一个 docker0 的虚拟网桥 2、Linux 虚拟网桥的特点： 可以设置 ip 地址 相当于拥有一个隐藏的虚拟网卡 每运行一个 docker 容器都会生成一个 veth 设备对，这个 veth 一个接口在容器里，一个接口在物理机 上。 3、安装网桥管理工具： brctl sho..."
categories: ["运维"]
tags: []
draft: false
toc: true
legacyId: 138
legacyFeatured: false
legacyTop: false
---
## 容器的网络基础

1、docker0： 安装 docker 的时候，会生成一个 docker0 的虚拟网桥

2、Linux 虚拟网桥的特点： 可以设置 ip 地址 相当于拥有一个隐藏的虚拟网卡

```
3: docker0: <NO-CARRIER,BROADCAST,MULTICAST,UP> mtu 1500 qdisc noqueue state DOWN group default 
    link/ether 02:42:7f:4f:f4:1b brd ff:ff:ff:ff:ff:ff
    inet 172.17.0.1/16 scope global docker0
       valid_lft forever preferred_lft forever
    inet6 fe80::42:7fff:fe4f:f41b/64 scope link 
       valid_lft forever preferred_lft forever
```
每运行一个 docker 容器都会生成一个 veth 设备对，这个 veth 一个接口在容器里，一个接口在物理机 上。

3、安装网桥管理工具：

```
yum install bridge-utils -y
```
brctl show 可以查看到有一个 docker0 的网桥设备，下面有很多接口，每个接口都表示一个启动的 docker 容器，因为我在 docker 上启动了很多容器，所以 interfaces 较多，如下所示：

```
[root@linux-bkce-node21 ~]# brctl show
bridge name bridge id       STP enabled interfaces
docker0     8000.02427f4ff41b   no  
```

## 容器的网络模式

### none模式
这个模式和前两个不同。在这种模式下，Docker容器拥有自己的Network Namespace，但是，并不为Docker容器进行任何网络配置。也就是说，这个Docker容器没有网卡、IP、路由等信息。需要我们自己为Docker容器添加网卡、配置IP等。

Docker 网络 none 模式是指创建的容器没有网络地址，只有 lo 网卡

我们开始创建一个none网络模式的容器

```
docker run -tid --net=none --name docker_non1 busybox
```
### note "测试"
```
    [root@localhost ~]# docker run -tid --net=none --name docker_non1 busybox
    6340546f63b83fbfc3cddd5e52337dc4d567496a2b6ab504e29c049cb766da46
    [root@localhost ~]# docker ps -l
    CONTAINER ID        IMAGE               COMMAND             CREATED             STATUS              PORTS               NAMES
    6340546f63b8        busybox             "sh"                5 seconds ago       Up 5 seconds                            docker_non1
    [root@localhost ~]# docker exec -it 6340546f63b8 ifconfig
    lo        Link encap:Local Loopback  
            inet addr:127.0.0.1  Mask:255.0.0.0
            UP LOOPBACK RUNNING  MTU:65536  Metric:1
            RX packets:0 errors:0 dropped:0 overruns:0 frame:0
            TX packets:0 errors:0 dropped:0 overruns:0 carrier:0
            collisions:0 txqueuelen:1000 
            RX bytes:0 (0.0 B)  TX bytes:0 (0.0 B)

 ```
### container模式

这个模式指定新创建的容器和已经存在的一个容器共享一个 Network Namespace，而不是和宿主机共享。新创建的容器不会创建自己的网卡，配置自己的 IP，而是和一个指定的容器共享 IP、端口范围等。同样，两个容器除了网络方面，其他的如文件系统、进程列表等还是隔离的。两个容器的进程可以通过 lo 网卡设备通信。

```
docker run -itd  --name cmz busybox
docker run -tid --net=container:cmz --name docker_con1 busybox
```
> 两个docker容器，使用一个网络
??? note "操作"
    ```
    [root@localhost ~]#  docker rm -f $(docker ps -a |awk '{print $1}')
    925479e72c73
    0c51527887a3
    Error: No such container: CONTAINER
    [root@localhost ~]# docker run -itd  --name cmz busybox
    b1c62a22bfc9db38b69d234b0ba0745dd7a0a206b47e6420e442547990026162
    [root@localhost ~]# docker ps -l
    CONTAINER ID        IMAGE               COMMAND             CREATED             STATUS              PORTS               NAMES
    b1c62a22bfc9        busybox             "sh"                5 seconds ago       Up 4 seconds                            cmz
    [root@localhost ~]# docker run -tid --net=container:cmz --name docker_con1 busybox
    b74c16e949a9fa6cf17d5a05ab950db2440bbc0a874ab15657bdad70a1077981
    [root@localhost ~]# docker ps -l
    CONTAINER ID        IMAGE               COMMAND             CREATED             STATUS              PORTS               NAMES
    b74c16e949a9        busybox             "sh"                4 seconds ago       Up 3 seconds                            docker_con1
    [root@localhost ~]# docker exec -it b1c62a22bfc9 ifconfig
    eth0      Link encap:Ethernet  HWaddr 02:42:AC:11:00:02  
            inet addr:172.17.0.2  Bcast:172.17.255.255  Mask:255.255.0.0
            UP BROADCAST RUNNING MULTICAST  MTU:1500  Metric:1
            RX packets:8 errors:0 dropped:0 overruns:0 frame:0
            TX packets:0 errors:0 dropped:0 overruns:0 carrier:0
            collisions:0 txqueuelen:0 
            RX bytes:656 (656.0 B)  TX bytes:0 (0.0 B)

    lo        Link encap:Local Loopback  
            inet addr:127.0.0.1  Mask:255.0.0.0
            UP LOOPBACK RUNNING  MTU:65536  Metric:1
            RX packets:0 errors:0 dropped:0 overruns:0 frame:0
            TX packets:0 errors:0 dropped:0 overruns:0 carrier:0
            collisions:0 txqueuelen:1000 
            RX bytes:0 (0.0 B)  TX bytes:0 (0.0 B)

    [root@localhost ~]# docker exec -it b74c16e949a9 ifconfig
    eth0      Link encap:Ethernet  HWaddr 02:42:AC:11:00:02  
            inet addr:172.17.0.2  Bcast:172.17.255.255  Mask:255.255.0.0
            UP BROADCAST RUNNING MULTICAST  MTU:1500  Metric:1
            RX packets:8 errors:0 dropped:0 overruns:0 frame:0
            TX packets:0 errors:0 dropped:0 overruns:0 carrier:0
            collisions:0 txqueuelen:0 
            RX bytes:656 (656.0 B)  TX bytes:0 (0.0 B)

    lo        Link encap:Local Loopback  
            inet addr:127.0.0.1  Mask:255.0.0.0
            UP LOOPBACK RUNNING  MTU:65536  Metric:1
            RX packets:0 errors:0 dropped:0 overruns:0 frame:0
            TX packets:0 errors:0 dropped:0 overruns:0 carrier:0
            collisions:0 txqueuelen:1000 
            RX bytes:0 (0.0 B)  TX bytes:0 (0.0 B)
    ```




### host模式
如果启动容器的时候使用host模式，那么这个容器将不会获得一个独立的Network Namespace，而是和宿主机共用一个Network Namespace。容器将不会虚拟出自己的网卡，配置自己的IP等，而是使用宿主机的IP和端口。但是，容器的其他方面，如文件系统、进程列表等还是和宿主机隔离的。Host模式如下图所示
{{< external-image src="./img/docker-host.png" alt="" >}}

docker run -itd --net=host  busybox
docker exec -it 容器id ifconfig
??? note "操作"
    ```
    [root@localhost ~]#  docker rm -f $(docker ps -a |awk '{print $1}')
    925479e72c73
    0c51527887a3
    Error: No such container: CONTAINER
    [root@localhost ~]# docker run -itd  --name cmz busybox
    b1c62a22bfc9db38b69d234b0ba0745dd7a0a206b47e6420e442547990026162
    [root@localhost ~]# docker ps -l
    CONTAINER ID        IMAGE               COMMAND             CREATED             STATUS              PORTS               NAMES
    b1c62a22bfc9        busybox             "sh"                5 seconds ago       Up 4 seconds                            cmz
    [root@localhost ~]# docker run -tid --net=container:cmz --name docker_con1 busybox
    b74c16e949a9fa6cf17d5a05ab950db2440bbc0a874ab15657bdad70a1077981
    [root@localhost ~]# docker ps -l
    CONTAINER ID        IMAGE               COMMAND             CREATED             STATUS              PORTS               NAMES
    b74c16e949a9        busybox             "sh"                4 seconds ago       Up 3 seconds                            docker_con1
    [root@localhost ~]# docker exec -it b1c62a22bfc9 ifconfig
    eth0      Link encap:Ethernet  HWaddr 02:42:AC:11:00:02  
            inet addr:172.17.0.2  Bcast:172.17.255.255  Mask:255.255.0.0
            UP BROADCAST RUNNING MULTICAST  MTU:1500  Metric:1
            RX packets:8 errors:0 dropped:0 overruns:0 frame:0
            TX packets:0 errors:0 dropped:0 overruns:0 carrier:0
            collisions:0 txqueuelen:0 
            RX bytes:656 (656.0 B)  TX bytes:0 (0.0 B)

    lo        Link encap:Local Loopback  
            inet addr:127.0.0.1  Mask:255.0.0.0
            UP LOOPBACK RUNNING  MTU:65536  Metric:1
            RX packets:0 errors:0 dropped:0 overruns:0 frame:0
            TX packets:0 errors:0 dropped:0 overruns:0 carrier:0
            collisions:0 txqueuelen:1000 
            RX bytes:0 (0.0 B)  TX bytes:0 (0.0 B)

    [root@localhost ~]# docker exec -it b74c16e949a9 ifconfig
    eth0      Link encap:Ethernet  HWaddr 02:42:AC:11:00:02  
            inet addr:172.17.0.2  Bcast:172.17.255.255  Mask:255.255.0.0
            UP BROADCAST RUNNING MULTICAST  MTU:1500  Metric:1
            RX packets:8 errors:0 dropped:0 overruns:0 frame:0
            TX packets:0 errors:0 dropped:0 overruns:0 carrier:0
            collisions:0 txqueuelen:0 
            RX bytes:656 (656.0 B)  TX bytes:0 (0.0 B)

    lo        Link encap:Local Loopback  
            inet addr:127.0.0.1  Mask:255.0.0.0
            UP LOOPBACK RUNNING  MTU:65536  Metric:1
            RX packets:0 errors:0 dropped:0 overruns:0 frame:0
            TX packets:0 errors:0 dropped:0 overruns:0 carrier:0
            collisions:0 txqueuelen:1000 
            RX bytes:0 (0.0 B)  TX bytes:0 (0.0 B)
    ```

### bridge模式

docker的默认使用bridge。当Docker进程启动时，会在主机上创建一个名为docker0的虚拟网桥，此主机上启动的Docker容器会连接到这个虚拟网桥上。虚拟网桥的工作方式和物理交换机类似，这样主机上的所有容器就通过交换机连在了一个二层网络中。

d从docker0子网中分配一个IP给容器使用，并设置docker0的IP地址为容器的默认网关。在主机上创建一对虚拟网卡veth pair设备，Docker将veth pair设备的一端放在新创建的容器中，并命名为eth0（容器的网卡），另一端放在主机中，以vethxxx这样类似的名字命名，并将这个网络设备加入到docker0网桥中。可以通过brctl show命令查看。

dbridge模式是docker的默认网络模式，不写--net参数，就是bridge模式。使用docker run -p时，docker实际是在iptables做了DNAT规则，实现端口转发功能。可以使用iptables -t nat -vnL查看。


**默认选择 bridge 的情况下，容器启动后会通过 DHCP 获取一个地址**

### 自定义网络

```
docker run -itd --name web busybox
docker run -itd --name db busybox
docker network create cmz_network
docker run -itd --name web1 --net=cmz_network busybox
docker run -itd --name db1 --net=cmz_network busybox
docker exec -it web1 ping -c1 db1
docker exec -it db1 ping -c1 web1
```

### 查看新建网络信息
```

docker network ls

docker network inspect cmz_network 



```
