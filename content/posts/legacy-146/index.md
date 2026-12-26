---
title: "13-docker增加物理ip"
date: 2024-12-29T15:15:57+08:00
lastmod: 2025-04-01T08:33:08+08:00
description: "一、需要添加桥接网卡 网卡信息写入配置文件 重启机器 reboot 二、安装工具pipework 三、配置容器的模式网络类型： echo 'DOCKER OPTS=\"-b=br0\"' /etc/default/docker sudo service docker start 四、测试 RUN apt install libgl1-mesa-glx --..."
categories: ["运维"]
tags: []
draft: false
toc: true
legacyId: 146
legacyFeatured: false
legacyTop: false
---
## 一、需要添加桥接网卡


```shell
brctl addbr br0  # 新建一个桥接虚拟网卡
ip link set br0 up
ip addr add 192.168.142.78/24 dev br0
ip addr del 192.168.142.78/24 dev eth0
brctl addif br0 eth0   # 将eth0加入到br0
ip route del default
ip route add default via 192.168.142.1 dev br0
```
> 网卡信息写入配置文件
```
vim /etc/sysconfig/network-scripts/ifcfg-br0

DEVICE=br0
TYPE=Bridge
BOOTRPOTO=static
IPADDR=192.168.142.220
NETMASK=255.255.255.0
GATEWAY=192.168.142.1
DNS1=114.114.114.114
ONBOOT=yes

vim /etc/sysconfig/network-scripts/ifcfg-eno1

TYPE=Ethernet
BOOTPROTO=no          ## 关闭网卡自启动NetworkManager
DEFROUTE=yes
NAME=eno1
DEVICE=eno1
ONBOOT=yes
BRIDGE=br0            ## 桥接到网卡br0

```
> 重启机器   reboot


## 二、安装工具pipework

```
./script/pipework-master.zip
git clone https://github.com/jpetazzo/pipework.git

cp -rp pipework/pipework /usr/local/bin/
```

## 三、配置容器的模式网络类型：
echo 'DOCKER_OPTS="-b=br0"' >> /etc/default/docker
sudo service docker start


## 四、测试
```
给对应的容器配置地址

pipework br0 c3140750959 192.168.142.110/24@192.168.142.1

```



RUN apt install libgl1-mesa-glx --fix-missing
RUN apt-get install libglib2.0-dev --fix-missing



Get:1 http://mirrors.aliyun.com/ubuntu bionic InRelease [242 kB]
Get:2 http://mirrors.aliyun.com/ubuntu bionic-proposed InRelease [242 kB]
Get:3 http://mirrors.aliyun.com/ubuntu bionic-backports InRelease [83.3 kB]
Err:1 http://mirrors.aliyun.com/ubuntu bionic InRelease


## 五、Macvlan 配置

> [!NOTE]
>
> [Network drivers overview | Docker Docs](https://docs.docker.com/network/drivers/)
>
> [Macvlan network driver | Docker Docs](https://docs.docker.com/network/drivers/macvlan/)
>
> 一些应用程序，尤其是旧版应用程序或监视网络流量的应用程序，希望直接连接到物理网络。在这种情况下，你可以使用macvlan网络驱动程序为每个容器的虚拟网络接口分配一个MAC地址，使其看起来像是直接连接到物理网络的物理网络接口。在这种情况下，你需要在Docker主机上指定一个物理接口用于Macvlan，并设置网络的子网和网关。你甚至可以使用不同的物理网络接口来隔离你的Macvlan网络。

```shell
cat <<EOF > docker_network_macvlan.yaml
name: docker_network_macvlan
services:
  docker_network_macvlan:
    image: busybox
    container_name: docker_network_macvlan
    networks:
      macvlan_net:
        ipv4_address: 192.168.142.234  # 配置静态 IP
    privileged: true
    cap_add:
      - NET_ADMIN  # 添加网络权限
    command: sleep infinity
    ports:
      - "17000:17000"

networks:
  macvlan_net:
    driver: macvlan  # 使用 macvlan 类型网络
    # Macvlan 网络允许你为容器分配一个MAC地址，使其在网络中像物理设备一样存在。
    # Docker 守护程序可以通过容器的 MAC 地址来路由流量。
    # 使用 macvlan 驱动器通常是处理那些期望直接连接到物理网络而不是通过 Docker 主机网络堆栈路由的旧应用程序时的最佳选择。
    driver_opts:
      parent: eno1  # 指定网卡
    ipam:
      config:
        - subnet: 192.168.142.0/24    # 子网
          ip_range: 192.168.142.0/24  # IP 范围
          gateway: 192.168.142.1      # 网关
EOF
```

```shell
docker-compose -f docker_network_macvlan.yaml up -d
```

> [!IMPORTANT]
>
> 该容器目前无法与使用 eno1 网卡的宿主机或其他容器通信。
