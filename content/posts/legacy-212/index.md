---
title: "MIB 管理信息库详解"
date: 2025-04-09T14:40:18+08:00
lastmod: 2025-04-24T09:48:21+08:00
description: "一、MIB 的概念 MIB（Management Information Base，管理信息库）是 SNMP 体系结构中至关重要的一部分。它定义了网络设备中的“可管理对象”及其层次化组织形式。 - “可管理对象”：指设备上可被监控、可被配置的元素或属性，比如接口速率、系统描述、CPU 利用率等，这些在 MIB 中被称为“变量”或“对象”。 - 统一命名..."
categories: ["网络工程"]
tags: []
draft: false
toc: true
legacyId: 212
legacyFeatured: false
legacyTop: false
---
## 一、MIB 的概念
MIB（Management Information Base，管理信息库）是 SNMP 体系结构中至关重要的一部分。它定义了网络设备中的“可管理对象”及其层次化组织形式。
- “可管理对象”：指设备上可被监控、可被配置的元素或属性，比如接口速率、系统描述、CPU 利用率等，这些在 MIB 中被称为“变量”或“对象”。

- 统一命名空间：MIB 中的每个对象都有一个全局唯一的 ``OID``（``Object Identifier``，对象标识符），形成树状结构，方便对海量设备和厂商特定信息进行分类管理。


{{< external-image src="https://pic.ashersu.cn/aurora/articles/27e2cf34408e3be77848978d97192812.png" alt="image.png" >}}
## 二、OID 的层次结构
OID 类似于文件系统或域名系统的树状层级结构，用一系列数字来描述节点路径，例如：

```scss
iso(1).org(3).dod(6).internet(1).mgmt(2).mib-2(1).system(1).sysUpTime(3)
```
可写作：
```
1.3.6.1.2.1.1.3
```
该数列含义如下：

- 1 表示 ISO 根节点
- 3 表示 ORG
- 6 表示 DOD
- 1 表示 Internet
- 2 表示 mgmt
- 1 表示 mib-2
- 1 表示 system 组
- 3 表示 sysUpTime

这里 sysUpTime 就是某一设备系统自启动以来的运行时间计数器。

## 三、标准 MIB vs. 厂商（私有）MIB
- 标准 MIB：由 IETF 等标准化组织定义，如 MIB-II（RFC 1213）是最常见的基础管理信息库，包含对设备常见属性（system、interfaces、ip、icmp、tcp、udp、snmp 等）的定义。

- 厂商私有 MIB：各个厂商（如思科、华为、H3C、Juniper 等）都可以在其专属的树节点下扩展自定义对象，以实现特有的设备功能管理。

## 四、SNMP MIB-2 常见参数速查表

以下文档以 **Markdown** 格式提供，便于直接复制并在支持 Markdown 的环境中查看或编辑。

### 1. system (1.3.6.1.2.1.1)

| **OID**                  | **名称**       | **说明**                                                                         |
|--------------------------|----------------|----------------------------------------------------------------------------------|
| 1.3.6.1.2.1.1.1         | sysDescr       | 系统描述（例如操作系统、厂商型号等文字信息）                                     |
| 1.3.6.1.2.1.1.2         | sysObjectID    | 标识设备厂商或类型的 OID                                                         |
| 1.3.6.1.2.1.1.3         | sysUpTime      | 设备自启动以来的运行时间（通常以 1/100 秒为单位）                               |
| 1.3.6.1.2.1.1.4         | sysContact     | 设备维护联系人（字符串）                                                         |
| 1.3.6.1.2.1.1.5         | sysName        | 设备名称（主机名）                                                               |
| 1.3.6.1.2.1.1.6         | sysLocation    | 设备地理位置描述                                                                 |
| 1.3.6.1.2.1.1.7         | sysServices    | 用整型数值指示该设备提供的服务层次（物理层 ~ 应用层，对应 1~7）                 |


### 2. interfaces (1.3.6.1.2.1.2)

#### 2.1 接口总数

| **OID**         | **名称**  | **说明**                   |
|-----------------|-----------|----------------------------|
| 1.3.6.1.2.1.2.1 | ifNumber  | 设备当前可用的接口总数     |

#### 2.2 接口表（ifTable）

`ifTable` 是一个表格对象，每一行对应设备的一个网络接口。其子节点（ifEntry）常用于查看接口状态、流量统计等信息：

| **OID**                                    | **名称**            | **说明**                                                                        |
|--------------------------------------------|---------------------|---------------------------------------------------------------------------------|
| 1.3.6.1.2.1.2.2                            | ifTable             | 接口表本身的起始节点                                                            |
| 1.3.6.1.2.1.2.2.1.1   (`<ifIndex>`)        | ifIndex             | 接口索引（从 1 开始，唯一标识每个接口）                                          |
| 1.3.6.1.2.1.2.2.1.2   (`<ifDescr>`)        | ifDescr             | 接口描述字符串（如 “GigabitEthernet0/1”）                                       |
| 1.3.6.1.2.1.2.2.1.3   (`<ifType>`)         | ifType              | 接口类型（如 ethernetCsmacd(6)、ppp(23) 等）                                    |
| 1.3.6.1.2.1.2.2.1.4   (`<ifMtu>`)          | ifMtu               | 接口的最大传输单元（MTU）                                                       |
| 1.3.6.1.2.1.2.2.1.5   (`<ifSpeed>`)        | ifSpeed             | 接口带宽（以 bps 为单位）                                                       |
| 1.3.6.1.2.1.2.2.1.6   (`<ifPhysAddress>`)  | ifPhysAddress       | 接口物理地址（通常是 MAC 地址）                                                 |
| 1.3.6.1.2.1.2.2.1.7   (`<ifAdminStatus>`)  | ifAdminStatus       | 接口管理状态（up / down / testing）                                            |
| 1.3.6.1.2.1.2.2.1.8   (`<ifOperStatus>`)   | ifOperStatus        | 接口实际操作状态（up / down / testing）                                        |
| 1.3.6.1.2.1.2.2.1.9   (`<ifLastChange>`)   | ifLastChange        | 接口最后一次状态改变的时间                                                      |
| 1.3.6.1.2.1.2.2.1.10  (`<ifInOctets>`)     | ifInOctets          | 接口收到的字节数累计值                                                          |
| 1.3.6.1.2.1.2.2.1.11  (`<ifInUcastPkts>`)  | ifInUcastPkts       | 接口收到的单播数据包数                                                          |
| 1.3.6.1.2.1.2.2.1.13  (`<ifInDiscards>`)   | ifInDiscards        | 接口丢弃的接收包数                                                              |
| 1.3.6.1.2.1.2.2.1.14  (`<ifInErrors>`)     | ifInErrors          | 接口接收错误包数                                                                |
| 1.3.6.1.2.1.2.2.1.16  (`<ifOutOctets>`)    | ifOutOctets         | 接口发送的字节数累计值                                                          |
| 1.3.6.1.2.1.2.2.1.17  (`<ifOutUcastPkts>`) | ifOutUcastPkts      | 接口发送的单播数据包数                                                          |
| 1.3.6.1.2.1.2.2.1.19  (`<ifOutDiscards>`)  | ifOutDiscards       | 接口丢弃的发送包数                                                              |
| 1.3.6.1.2.1.2.2.1.20  (`<ifOutErrors>`)    | ifOutErrors         | 接口发送错误包数                                                                |
| 1.3.6.1.2.1.2.2.1.21  (`<ifOutQLen>`)      | ifOutQLen           | 发送队列长度                                                                    |
| 1.3.6.1.2.1.2.2.1.22  (`<ifSpecific>`)     | ifSpecific          | 该接口特定的参考标识                                                            |


### 3. ip (1.3.6.1.2.1.4)

| **OID**                   | **名称**           | **说明**                                                     |
|---------------------------|--------------------|--------------------------------------------------------------|
| 1.3.6.1.2.1.4.1          | ipForwarding       | 是否开启 IP 转发功能                                         |
| 1.3.6.1.2.1.4.2          | ipDefaultTTL       | 默认 TTL（生存时间）                                         |
| 1.3.6.1.2.1.4.3          | ipInReceives       | 收到的 IP 数据包总数                                         |
| 1.3.6.1.2.1.4.4          | ipInHdrErrors      | IP 头部错误包数                                             |
| 1.3.6.1.2.1.4.5          | ipInAddrErrors     | IP 地址不正确或无法解析而丢弃的包数                          |
| 1.3.6.1.2.1.4.6          | ipForwDatagrams    | 被设备转发的 IP 数据包总数                                  |
| 1.3.6.1.2.1.4.7          | ipInUnknownProtos  | 不支持的协议导致丢弃的包数                                  |
| 1.3.6.1.2.1.4.8          | ipInDiscards       | 其他原因导致丢弃的 IP 包数                                  |
| 1.3.6.1.2.1.4.9          | ipInDelivers       | 成功交付到上层协议的 IP 包数                                |
| 1.3.6.1.2.1.4.10         | ipOutRequests      | 本设备主动发送的 IP 包数                                    |
| 1.3.6.1.2.1.4.11         | ipOutDiscards      | 发送时丢弃的 IP 包数                                        |
| 1.3.6.1.2.1.4.12         | ipOutNoRoutes      | 无可用路由导致丢弃的 IP 包数                                |
| 1.3.6.1.2.1.4.20         | ipAddrTable        | 设备 IP 地址信息表（其子节点包含 ipAdEntAddr 等）           |
| 1.3.6.1.2.1.4.21         | ipRouteTable       | 路由表信息（其子节点包含路由项的详细信息）                  |
| 1.3.6.1.2.1.4.22         | ipNetToMediaTable  | ARP 表信息（其子节点包含 ipNetToMediaIfIndex、PhysAddress 等） |


### 4. icmp (1.3.6.1.2.1.5)

| **OID**                   | **名称**             | **说明**                                                           |
|---------------------------|----------------------|--------------------------------------------------------------------|
| 1.3.6.1.2.1.5.1          | icmpInMsgs           | 收到的 ICMP 报文总数                                               |
| 1.3.6.1.2.1.5.2          | icmpInErrors         | 由于各种原因被丢弃的 ICMP 报文数                                   |
| 1.3.6.1.2.1.5.3          | icmpInDestUnreachs   | 收到的目的不可达报文数                                             |
| 1.3.6.1.2.1.5.4          | icmpInTimeExcds      | 收到的超时报文数                                                   |
| 1.3.6.1.2.1.5.8          | icmpInEchos          | 收到的 Echo (ping) 请求报文数                                      |
| 1.3.6.1.2.1.5.9          | icmpInEchoReps       | 收到的 Echo Reply 报文数                                           |
| 1.3.6.1.2.1.5.14         | icmpOutMsgs          | 发送的 ICMP 报文总数                                               |
| 1.3.6.1.2.1.5.15         | icmpOutErrors        | 发送时由于各种错误被丢弃的 ICMP 报文数                             |
| 1.3.6.1.2.1.5.16         | icmpOutDestUnreachs  | 发送的目的不可达报文数                                             |
| 1.3.6.1.2.1.5.17         | icmpOutTimeExcds     | 发送的超时报文数                                                   |
| 1.3.6.1.2.1.5.21         | icmpOutEchos         | 发送的 Echo (ping) 请求报文数                                      |
| 1.3.6.1.2.1.5.22         | icmpOutEchoReps      | 发送的 Echo Reply 报文数                                           |


### 5. tcp (1.3.6.1.2.1.6)

| **OID**                   | **名称**           | **说明**                                                  |
|---------------------------|--------------------|-----------------------------------------------------------|
| 1.3.6.1.2.1.6.1          | tcpRtoAlgorithm    | TCP 超时重传算法（如 constant(1), rsre(2) 等）            |
| 1.3.6.1.2.1.6.2          | tcpRtoMin          | RTO（重传超时）的最小值（毫秒）                           |
| 1.3.6.1.2.1.6.3          | tcpRtoMax          | RTO 的最大值                                              |
| 1.3.6.1.2.1.6.4          | tcpMaxConn         | 允许的最大 TCP 连接数（-1 表示无固定限制）                |
| 1.3.6.1.2.1.6.5          | tcpActiveOpens     | 主动打开连接的次数（本端发起）                            |
| 1.3.6.1.2.1.6.6          | tcpPassiveOpens    | 被动打开连接的次数（远端发起，本端 listen）               |
| 1.3.6.1.2.1.6.7          | tcpAttemptFails    | 连接尝试失败次数                                          |
| 1.3.6.1.2.1.6.8          | tcpEstabResets     | 已建立连接被重置的次数                                    |
| 1.3.6.1.2.1.6.9          | tcpCurrEstab       | 当前处于已建立或关闭等待状态的连接数                      |
| 1.3.6.1.2.1.6.10         | tcpInSegs          | 收到的 TCP 段数                                           |
| 1.3.6.1.2.1.6.11         | tcpOutSegs         | 发送的 TCP 段数                                           |
| 1.3.6.1.2.1.6.12         | tcpRetransSegs     | 重传的 TCP 段数                                           |
| 1.3.6.1.2.1.6.13         | tcpConnTable       | 当前 TCP 连接表信息（包含本地/远端地址和端口等）          |
| 1.3.6.1.2.1.6.14         | tcpInErrs          | TCP 输入错误数                                            |
| 1.3.6.1.2.1.6.15         | tcpOutRsts         | 发送的 TCP RST 段数                                       |



### 6. udp (1.3.6.1.2.1.7)

| **OID**                | **名称**         | **说明**                            |
|------------------------|------------------|-------------------------------------|
| 1.3.6.1.2.1.7.1        | udpInDatagrams   | 收到的 UDP 报文总数                  |
| 1.3.6.1.2.1.7.2        | udpNoPorts       | 由于端口不可用而丢弃的 UDP 报文数    |
| 1.3.6.1.2.1.7.3        | udpInErrors      | 其他原因导致丢弃的 UDP 报文数        |
| 1.3.6.1.2.1.7.4        | udpOutDatagrams  | 发送的 UDP 报文总数                  |
| 1.3.6.1.2.1.7.5        | udpTable         | UDP 端口表信息                       |


### 7. snmp (1.3.6.1.2.1.11)

| **OID**                     | **名称**                   | **说明**                                                                        |
|-----------------------------|----------------------------|---------------------------------------------------------------------------------|
| 1.3.6.1.2.1.11.1           | snmpInPkts                 | 收到的 SNMP 消息总数                                                           |
| 1.3.6.1.2.1.11.2           | snmpOutPkts                | 发送的 SNMP 消息总数                                                           |
| 1.3.6.1.2.1.11.3           | snmpInBadVersions          | 收到的版本不匹配的 SNMP 消息数                                                 |
| 1.3.6.1.2.1.11.4           | snmpInBadCommunityNames    | 社区字符串名称不正确的消息数                                                   |
| 1.3.6.1.2.1.11.5           | snmpInBadCommunityUses     | 社区权限不足或使用方式错误的消息数                                             |
| 1.3.6.1.2.1.11.6           | snmpInASNParseErrs         | ASN.1 解析出错的消息数                                                         |
| 1.3.6.1.2.1.11.8           | snmpInTooBigs              | 收到的 PDU 超过最大大小限制的次数                                              |
| 1.3.6.1.2.1.11.9           | snmpInNoSuchNames          | 收到的请求中包含不存在对象的次数                                               |
| 1.3.6.1.2.1.11.10          | snmpInBadValues            | 收到的请求中包含非法值的次数                                                   |
| 1.3.6.1.2.1.11.11          | snmpInReadOnlys            | 尝试写只读对象的请求次数                                                       |
| 1.3.6.1.2.1.11.15          | snmpInGetRequests          | 收到的 Get 请求数                                                              |
| 1.3.6.1.2.1.11.16          | snmpInGetNexts             | 收到的 GetNext 请求数                                                          |
| 1.3.6.1.2.1.11.17          | snmpInSetRequests          | 收到的 Set 请求数                                                              |
| 1.3.6.1.2.1.11.18          | snmpInGetResponses         | 收到的 GetResponse 消息数                                                      |
| 1.3.6.1.2.1.11.19          | snmpInTraps                | 收到的 Trap 消息数                                                             |
| 1.3.6.1.2.1.11.20          | snmpOutTooBigs             | 发送时因 PDU 过大而无法处理的次数                                              |
| 1.3.6.1.2.1.11.21          | snmpOutNoSuchNames         | 发送的 NoSuchName 错误计数                                                     |
| 1.3.6.1.2.1.11.22          | snmpOutBadValues           | 发送的 BadValue 错误计数                                                       |
| 1.3.6.1.2.1.11.24          | snmpOutGetRequests         | 发送的 Get 请求数                                                              |
| 1.3.6.1.2.1.11.25          | snmpOutGetNexts            | 发送的 GetNext 请求数                                                          |
| 1.3.6.1.2.1.11.26          | snmpOutSetRequests         | 发送的 Set 请求数                                                              |
| 1.3.6.1.2.1.11.27          | snmpOutGetResponses        | 发送的 GetResponse 消息数                                                      |
| 1.3.6.1.2.1.11.28          | snmpOutTraps               | 发送的 Trap 消息数                                                             |
| 1.3.6.1.2.1.11.29          | snmpEnableAuthenTraps      | 是否允许发送认证失败 Trap（启用或禁用）                                       |
| 1.3.6.1.2.1.11.30          | snmpSilentDrops            | 由于安全或其他问题被直接丢弃的消息数                                           |
| 1.3.6.1.2.1.11.31          | snmpProxyDrops             | 代理转发时被丢弃的消息数                                                       |


### 8. 企业私有 MIB（示例）

在标准 MIB-2 (`1.3.6.1.2.1`) 树外，还有很多厂商的私有 MIB 分支，常位于 `1.3.6.1.4.1.xxxx` 下，例如：
- Cisco: `1.3.6.1.4.1.9`
- Huawei: `1.3.6.1.4.1.2011`
- H3C: `1.3.6.1.4.1.25506`

这些私有 MIB 通常定义了 **CPU 利用率、内存使用、温度、电源、风扇转速** 等设备特有的管理对象，可在厂商提供的相应 MIB 文件或技术资料中查找相应的 OID 及说明。


#### 说明

1. **表格中仅列出常见或关键的 MIB-2 对象**  
   实际上每个分支下还有更多子节点或扩展表（如 `ipAddrTable`、`ipRouteTable`、`ifXTable` 等）。可参考 RFC 文档或厂商手册查询完整定义。  

2. **数据类型**  
   - 不同对象具有不同的数据类型（如 `INTEGER`、`Counter32`、`Counter64`、`OctetString` 等），其具体定义可在 MIB 文件或 RFC 中找到。  

3. **私有 MIB**  
   - 每个厂商都可以在 `1.3.6.1.4.1` 下进行扩展，用于管理其产品独有的功能或指标。  
   - 如需采集 CPU、内存等在标准 MIB 中无法获取的指标，往往需借助厂商私有 MIB。  

以上为 **SNMP MIB-2** 的主要参数速查表。此文档可直接复制粘贴，以便在支持 **Markdown** 的系统中显示。
