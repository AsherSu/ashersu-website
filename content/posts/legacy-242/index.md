---
title: "firewalld 使用详解"
date: 2025-04-24T16:08:17+08:00
lastmod: 2025-04-24T16:13:34+08:00
description: "一、什么是 firewalld - 简介 ： firewalld 是基于 iptables/nftables 的动态防火墙管理工具，提供「区域（zone）+服务/端口+富规则（rich rules）」的层次化配置方式。 - 特点 ： 1. 动态管理 ：无需重启防火墙即可立即生效（runtime）或写入配置（permanent） 2. 区域划分 ：不同网..."
categories: ["运维"]
tags: []
draft: false
toc: true
legacyId: 242
legacyFeatured: false
legacyTop: false
---
## 一、什么是 firewalld  
- **简介**：  
  firewalld 是基于 iptables/nftables 的动态防火墙管理工具，提供「区域（zone）+服务/端口+富规则（rich rules）」的层次化配置方式。  
- **特点**：  
  1. **动态管理**：无需重启防火墙即可立即生效（runtime）或写入配置（permanent）  
  2. **区域划分**：不同网络接口可分配到不同安全级别的区域  
  3. **服务化管理**：内置常见服务模板，简化端口开放  
  4. **Rich Rules**：支持更精细的策略（基于来源、目标、接口等）


## 二、基本概念  
1. **Zone（区域）**  
   - 默认有：`drop`、`block`、`public`、`external`、`dmz`、`work`、`home`、`internal`、`trusted`  
   - 每个 zone 预设不同级别的信任策略（例如，`trusted` 最开放，`drop` 最严格）  
2. **Service（服务）**  
   - 系统内置的服务模板（如 `http`、`ssh`、`dns`），会自动打开相关端口并设定协议  
3. **Rich Rules（富规则）**  
   - 支持基于源 IP、接口、服务、端口、动作（accept/reject/drop）等更细粒度控制  
4. **Runtime vs Permanent**  
   - **Runtime**：即时生效，但不写入磁盘，重启后丢失  
   - **Permanent**：写入配置，下次重启后依然生效，需手动 `--reload` 或 `--runtime-to-permanent`

## 三、常用命令工具：`firewall-cmd`  
```bash
# 查看当前运行状态
firewall-cmd --state

# 查看所有 zone
firewall-cmd --get-zones

# 查看当前默认 zone
firewall-cmd --get-default-zone

# 查看某 zone 详情（runtime）
firewall-cmd --zone=public --list-all

# 列出所有已开启的服务（runtime）
firewall-cmd --list-services

# 列出所有已开放的端口（runtime）
firewall-cmd --list-ports
```

## 四、Zone 与 接口/源 绑定  
```bash
# 将网卡 eth0 切换到 home 区域（runtime）
firewall-cmd --zone=home --change-interface=eth0

# 将来源 IP 10.0.0.5 加入到 trusted 区域（permanent）
firewall-cmd --zone=trusted --add-source=10.0.0.5/32 --permanent

# 将动态 IP 段加入到 dmz 区域（permanent）
firewall-cmd --zone=dmz --add-source=192.168.100.0/24 --permanent
```

## 五、开放服务与端口  
```bash
# 开启 http 服务（runtime）
firewall-cmd --add-service=http

# 永久开启 https 并重载
firewall-cmd --add-service=https --permanent
firewall-cmd --reload

# 开放端口 TCP 8080（runtime）
firewall-cmd --add-port=8080/tcp

# 永久开放 UDP 5000，且保留到 runtime
firewall-cmd --add-port=5000/udp --permanent
firewall-cmd --reload
```

## 六、Rich Rules（富规则）  
Rich rules 用 XML 语法，可以做更复杂的限制。

```bash
# 仅允许 192.168.1.100 访问 3306 端口
firewall-cmd --permanent \
  --add-rich-rule='rule family="ipv4" source address="192.168.1.100" \
    port protocol="tcp" port="3306" accept'

# 拒绝来自 10.0.0.0/8 的所有流量
firewall-cmd --permanent \
  --add-rich-rule='rule family="ipv4" source address="10.0.0.0/8" drop'

# 基于接口做过滤：阻止来自 eth1 接口的 ICMP 请求
firewall-cmd --permanent \
  --add-rich-rule='rule family="ipv4" \
    source interface="eth1" protocol value="icmp" drop'
firewall-cmd --reload
```

## 七、转发与 NAT  
```bash
# 启用 IP 转发（系统层面）
echo 1 > /proc/sys/net/ipv4/ip_forward

# masquerade（源地址伪装）
firewall-cmd --add-masquerade --permanent
firewall-cmd --reload

# 端口转发：外部 80 转发到内部 192.168.0.10:8080
firewall-cmd --permanent \
  --add-forward-port=port=80:proto=tcp:toport=8080:toaddr=192.168.0.10
firewall-cmd --reload
```

## 八、持久化与即时生效  
- **即时生效**（runtime）：  
  ```bash
  firewall-cmd --add-service=ssh
  ```
- **写入配置**（permanent）并重载：  
  ```bash
  firewall-cmd --add-service=ssh --permanent
  firewall-cmd --reload
  ```
- **将 runtime 同步到 permanent**：  
  ```bash
  firewall-cmd --runtime-to-permanent
  ```

## 九、日志与调试  
1. **开启日志**  
   ```bash
   # 修改 /etc/firewalld/firewalld.conf，将 LogDenied 设置为 all 或 unicast
   sed -i 's/^#LogDenied =.*/LogDenied = all/' /etc/firewalld/firewalld.conf
   systemctl reload firewalld
   ```
2. **查看日志**  
   ```bash
   journalctl -u firewalld
   tail -f /var/log/messages   # RHEL/CentOS
   tail -f /var/log/syslog     # Debian/Ubuntu
   ```

## 十、高级技巧  
- **自定义服务**：在 `/etc/firewalld/services/` 下创建 XML 文件，定义端口、协议和依赖。  
- **Direct 规则**：直接操作底层 iptables/nftables，适合极端复杂场景。  
  ```bash
  firewall-cmd --permanent \
    --direct --add-rule ipv4 filter INPUT 0 -p tcp --dport 2222 -j ACCEPT
  firewall-cmd --reload
  ```
- **脚本自动化**：将常用命令写入 shell 脚本，结合 Ansible/Ansible Firewall 模块或 Terraform 管理。
