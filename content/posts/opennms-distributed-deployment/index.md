---
title: "OpenNMS 分布式部署：源码编译、远程调试与 Minion 配置"
date: 2026-11-24T00:10:00+08:00
description: "记录 OpenNMS 源码编译、远程调试、数据库问题排查，以及 Core 与 Minion 通过 gRPC 进行分布式部署的配置过程。"
categories:
  - 运维与监控
tags:
  - OpenNMS
  - Minion
  - gRPC
  - 分布式监控
  - PostgreSQL
draft: false
---

## 前提及注意事项

1. 请至少准备 `8 GB` 内存的机器
2. 安装 Java 17
3. 确保可以访问 Maven Central 等外部依赖源
4. `PostgreSQL` 需要使用 17 以下版本

## 1、拉取源码

源码仓库：[OpenNMS/opennms](https://github.com/OpenNMS/opennms)

## 2、运行pl脚本

```bash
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

![image.png](https://pic.ashersu.cn/aurora/articles/f6a786f31fa34f2526adf1e00f851fd7.png)

## 4、页面默认端口 `8980`

## 5、报错处理

### 1、./assemble.pl测试用例执行失败

更换执行 `./assemble.pl -p dir -DskipTests`

### 2、编译时会打包源码，如自定义maven仓库的位置，请放在源码外面，否则会将maven仓库打包进源码的tar包里。

### 3、执行脚本出现用户不存在或权限不足的问题

![image.png](https://pic.ashersu.cn/aurora/articles/1c779fd7a5fcf593506fa570a1ad5378.png)

![1744158781314.png](https://pic.ashersu.cn/aurora/articles/0914f8196fcc26baf925079d5e44bb84.png)

调整`runjava`、`install`、`opennms` 脚本的 RUNAS=root。或者执行 `export RUNAS=root`

![image.png](https://pic.ashersu.cn/aurora/articles/4d262e1d75f5ac4430796b7c42318b48.png)

### 4、数据库连接失败

```bash
13:10:23.765 [Main] INFO  org.opennms.core.schema.Migrator - validating database version
java.lang.reflect.InvocationTargetException
        at java.base/jdk.internal.reflect.NativeMethodAccessorImpl.invoke0(Native Method)
        at java.base/jdk.internal.reflect.NativeMethodAccessorImpl.invoke(NativeMethodAccessorImpl.java:77)
        at java.base/jdk.internal.reflect.DelegatingMethodAccessorImpl.invoke(DelegatingMethodAccessorImpl.java:43)
        at java.base/java.lang.reflect.Method.invoke(Method.java:568)
        at org.opennms.bootstrap.Bootstrap$4.run(Bootstrap.java:526)
        at java.base/java.lang.Thread.run(Thread.java:842)
Caused by: org.opennms.core.schema.MigrationException: an error occurred getting the version from the database
        at org.opennms.core.schema.Migrator.getDatabaseVersion(Migrator.java:296)
        at org.opennms.core.schema.Migrator.validateDatabaseVersion(Migrator.java:324)
        at org.opennms.core.schema.Migrator.setupDatabase(Migrator.java:1008)
        at org.opennms.install.Installer.install(Installer.java:248)
        at org.opennms.install.Installer.main(Installer.java:1009)
        ... 6 more
Caused by: org.postgresql.util.PSQLException: The server requested SCRAM-based authentication, but the password is an empty string.
        at org.postgresql.core.v3.ConnectionFactoryImpl.lambda$doAuthentication$4(ConnectionFactoryImpl.java:844)
        at org.postgresql.core.v3.AuthenticationPluginManager.withPassword(AuthenticationPluginManager.java:81)
        at org.postgresql.core.v3.ConnectionFactoryImpl.doAuthentication(ConnectionFactoryImpl.java:835)
        at org.postgresql.core.v3.ConnectionFactoryImpl.tryConnect(ConnectionFactoryImpl.java:203)
        at org.postgresql.core.v3.ConnectionFactoryImpl.openConnectionImpl(ConnectionFactoryImpl.java:258)
        at org.postgresql.core.ConnectionFactory.openConnection(ConnectionFactory.java:54)
        at org.postgresql.jdbc.PgConnection.<init>(PgConnection.java:253)
        at org.postgresql.Driver.makeConnection(Driver.java:434)
        at org.postgresql.Driver.connect(Driver.java:291)
        at java.sql/java.sql.DriverManager.getConnection(DriverManager.java:681)
        at java.sql/java.sql.DriverManager.getConnection(DriverManager.java:190)
        at org.opennms.core.db.install.SimpleDataSource.getConnection(SimpleDataSource.java:106)
        at org.opennms.core.schema.Migrator.getDatabaseVersion(Migrator.java:284)
        ... 10 more

```

在./target/opennms-35.0.0-SNAPSHOT/etc/opennms-datasources.xml下编辑数据库连接配置

## Minion 部署（RPC）

## Opennms Core

1、配置grpc

`/su/opennms/target/opennms-33.1.8/etc/featuresBoot.d/grpc.boot`

```
opennms-core-ipc-grpc-server
```

2、配置grpc依赖的模块

 `/su/opennms/target/opennms-33.1.8/etc/opennms.properties.d/grpc.properties`

```json
org.opennms.core.ipc.strategy=osgi
```

## minion

1、初始化minion karaf环境

执行 `/su/opennms/features/minion/runInPlace.sh`，退出 Karaf 控制台

初始化的minion环境路径：`/su/opennms/features/container/minion/target/minion-karaf-1` 

2、配置grpc客户端

`/su/opennms/features/container/minion/target/minion-karaf-1/etc/featuresBoot.d/grpc.boot`

```
opennms-core-ipc-grpc-client
```

3、使用grpc需要关闭jms

`/su/opennms/features/container/minion/target/minion-karaf-1/etc/featuresBoot.d/disable-activemq.boot`

```
!minion-jms
!opennms-core-ipc-jms
```

4、配置grpc的服务端地址和端口

`/su/opennms/features/container/minion/target/minion-karaf-1/etc/org.opennms.core.ipc.grpc.client.cfg`

```
host = 172.16.0.95
port = 8990
```

5、配置minion的id和location（后续任务下发指定minion使用location）

`/app/su/opennms/features/container/minion/target/minion-karaf-1/etc/org.opennms.minion.controller.cfg`

```json
id = minion-site-a
location = site-a
```

6、检查rpc是否正常

`opennms:healthcheck`

```bash
admin@minion()> opennms:health-check 
Verifying the health of the container

Karaf extender                  [ Success  ] => 30 non-KAR features installed. 
Echo RPC (passive)              [ Success  ]
Verifying installed bundles     [ Success  ]
Connecting to gRPC IPC Server   [ Success  ]

=> Everything is awesome
```

## 疑难杂症

## 1、非root用户无法调用icmp解决方法

给java二进制权限 

```bash
# 确保libjli.so在/lib.jli中
sudo setcap cap_net_raw=+ep /usr/local/jdk-17/bin/java && \
echo ${JAVA_HOME}/lib/jli > /etc/ld.so.conf.d/java-latest.conf && \
ldconfig

getcap /usr/local/jdk-17/bin/java
```

自动发现之前准备工作

配置snmp-config.xml 和 minion的探测器/su/opennms/target/opennms-33.1.8/etc/foreign-sources

```xml
<foreign-source xmlns="http://xmlns.opennms.org/xsd/config/foreign-source" name="Minions" date-stamp="2025-11-12T15:21:57.086+08:00">
   <scan-interval>1d</scan-interval>
   <detectors>
      <detector name="SNMP" class="org.opennms.netmgt.provision.detector.snmp.SnmpDetector"/>
      <detector name="ICMP" class="org.opennms.netmgt.provision.detector.icmp.IcmpDetector">
         <parameter key="timeout" value="3000"/>
         <parameter key="retries" value="2"/>
      </detector>
   </detectors>
   <policies>
      <policy name="Minion-SNMP-Policy" class="org.opennms.netmgt.provision.persist.policies.MatchingSnmpInterfacePolicy">
         <parameter key="ifDescr" value="~^docker.*$"/>
         <parameter key="action" value="DO_NOT_PERSIST"/>
         <parameter key="matchBehavior" value="ALL_PARAMETERS"/>
      </policy>
   </policies>
</foreign-source>
```

执行自动发现

## 2、配置opennms日志等级

opennms core：

动态加载，不用重启

```xml
<KeyValuePair key="snmp" value="DEBUG" />
```

minion：

配置minion的日志等级

```bash
vim org.ops4j.pax.logging.cfg
# ipc & icmp
log4j2.logger.ipc.name = org.opennms.core.ipc
log4j2.logger.ipc.level = DEBUG

log4j2.logger.icmp.name = org.opennms.netmgt.icmp
log4j2.logger.icmp.level = DEBUG
```
