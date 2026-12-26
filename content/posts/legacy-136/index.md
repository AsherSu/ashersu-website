---
title: "02-Docker安装部署"
date: 2024-12-29T15:05:15+08:00
lastmod: 2025-04-28T10:36:29+08:00
description: "docker 安装 docker版本 社区版（Community Edition，CE） 企业版（Enterprise Edition，EE） 说白了，社区版是免费的，企业版是收费的，企业版本功能更多，且有专业的支持 支持平台 Linux mac windows Linux版本有（CentOS,Debian,Fedora,Oracle Linux,RH..."
categories: ["运维"]
tags: []
draft: false
toc: true
legacyId: 136
legacyFeatured: false
legacyTop: false
---
## docker 安装
###  docker版本
社区版（Community Edition，CE）
企业版（Enterprise Edition，EE）
说白了，社区版是免费的，企业版是收费的，企业版本功能更多，且有专业的支持

### 支持平台
Linux
mac
windows
Linux版本有（CentOS,Debian,Fedora,Oracle Linux,RHEL,SUSE和Ubuntu）等

实验环境
```bash
$ uname -r
3.10.0-229.el7.x86_64
```

### 安装依赖
```bash
 sudo yum install -y yum-utils \
  device-mapper-persistent-data \
  lvm2
```


### 添加软件源信息
```bash
yum-config-manager --add-repo http://mirrors.aliyun.com/docker-ce/linux/centos/docker-ce.repo
```
### 更新 yum 缓存
```bash
yum makecache fast
``` 
### 可以查看所有仓库中所有docker版本，并选择特定版本安装

```bash
yum list docker-ce --showduplicates | sort -r
```

### 安装 Docker-ce
```bash
yum install docker-ce-<VERSION_STRING> docker-ce-cli-<VERSION_STRING> containerd.io

yum -y install docker-ce-20.10.9-3.el7

yum -y install docker-ce
``` 
### 启动 Docker 后台服务
```bash
systemctl start docker
``` 
### docker加入开机自启动
```bash
systemctl enable docker
```

### 修改源(docker 换源)
```bash
vim /etc/docker/daemon.json

{
    "registry-mirrors": [
        "https://kfwkfulq.mirror.aliyuncs.com",
        "https://2lqq34jg.mirror.aliyuncs.com",
        "https://pee6w651.mirror.aliyuncs.com",
        "https://registry.docker-cn.com",
        "http://hub-mirror.c.163.com"
    ],
    "default-ulimits": {
        "nofile": {
            "Name": "nofile",
            "Soft": 64000,
            "Hard": 64000
        },
        "memlock": {
            "Name": "memlock",
            "Soft": -1,
            "Hard": -1
        }
    },
    "exec-opts": ["native.cgroupdriver=systemd"]，
    "data-root": "/docker",
    "log-driver": "json-file",
    "log-opts": {"max-size":"500m", "max-file":"3"},
    "insecure-registries": ["192.168.142.99"],
    "dns": ["180.76.76.76","119.29.29.29"]
}


systemctl daemon-reload
systemctl restart docker
```

### Docker 和宿主机以允许更高的资源限制
```bash
/etc/security/limits.conf

* soft memlock unlimited
* hard memlock unlimited
```
### 下载docket-compose

```bash
curl -L https://github.com/docker/compose/releases/download/1.17.1/docker-compose-`uname -s`-`uname -m` > /usr/local/bin/docker-compose
 
```

### 修改权限
```bash
chmod +x /usr/local/bin/docker-compose
```

## docker可视化

```bash
docker run  -d -p 8000:8000 -p 9000:9000 --name-portainer --restart-always -v /var/run/docker.sock:/var/run/docker.sock -v portatiner_data:/data portainer/portainer
```
{{< external-image src="./img/docker界面.png" alt="" >}}
## 普通用户使用docker
```bash
sudo groupadd docker
sudo usermod -aG docker $USER
newgrp docker
```
