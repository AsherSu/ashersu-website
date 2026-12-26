---
title: "16-Docker 搭建 confluence"
date: 2024-12-29T15:16:06+08:00
lastmod: 2025-04-01T08:31:22+08:00
description: "所需文件下载： docker-compose.yaml 访问页面获取 Server ID 。 输入后点及 Next，等待…… !IMPORTANT 安装过程中遇到问题，down 掉容器后，最好删除 application-db 和 application-data 目录后重建容器"
categories: ["运维"]
tags: []
draft: false
toc: true
legacyId: 150
legacyFeatured: false
legacyTop: false
---
所需文件下载：

```shell
wget https://minio-console.coderkang.top/files/atlassian-agent.jar
wget https://minio-console.coderkang.top/files/mysql-connector-j-8.3.0.jar
```

docker-compose.yaml

```yaml
version: '3.8'
name: atlassian
services:
  confluence:
    image: atlassian/confluence-server:8.5.2
    container_name: atlassian-confluence
    restart: always
    environment:
      - TZ=Asia/Shanghai
      - JVM_MINIMUM_MEMORY=4096m
      - JVM_MAXIMUM_MEMORY=8192m
      - ATL_DB_TYPE=mysql
      - ATL_JDBC_URL=jdbc:mysql://db:3306/confluence?sessionVariables=transaction_isolation='READ-COMMITTED'
      - ATL_JDBC_USER=root
      - ATL_JDBC_PASSWORD=5Graw4Wrapt~
      - JAVA_OPTS='-javaagent:/opt/atlassian-agent.jar'
    ports:
      - 38090:8090
      - 38091:8091
    volumes:
      - ./application-data/:/var/atlassian/application-data/confluence/
      # - ./setenv.sh:/opt/atlassian/confluence/bin/setenv.sh
      - ./atlassian-agent.jar:/opt/atlassian-agent.jar
      - ./mysql-connector-j-8.3.0.jar:/opt/atlassian/confluence/confluence/WEB-INF/lib/mysql-connector-j-8.3.0.jar
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8090"]
      interval: 10s
      timeout: 5s
      retries: 5
      start_period: 30s
    depends_on:
      db:
        condition: service_healthy

  db:
    image: mysql:latest
    container_name: atlassian-db
    restart: always
    environment:
      MYSQL_ROOT_PASSWORD: 5Graw4Wrapt~
      # MYSQL_USER: confluence
      # MYSQL_PASSWORD: yas0OdOftuld$
      MYSQL_DATABASE: confluence
    command: --character-set-server=utf8mb4 --collation-server=utf8mb4_bin
    volumes:
      - ./application-db/data/:/var/lib/mysql/
      - ./application-db/conf.d/:/etc/mysql/conf.d/
    healthcheck:
      test: ["CMD", "mysqladmin", "ping", "-h", "localhost", "-u", "root", "-p5Graw4Wrapt~"]
      interval: 10s
      timeout: 5s
      retries: 5
      start_period: 30s

```



```shell
docker compose up -d
# 启动时间可能会比较长，因为要等待 MySQL 服务完全启动
```



访问页面获取 `Server ID`。

```shell
docker compose exec -it confluence java -jar /opt/atlassian-agent.jar -m <邮箱> -n <用户名> -o <组织名称> -p conf -s '<Server ID>'

# docker compose exec -it confluence java -jar /opt/atlassian-agent.jar -m CoderKang@hotmail.com -n CoderKang -o NiKo -p conf -s 'BHE8-N86V-SW29-TDDO'
```



输入后点及 Next，等待……



> [!IMPORTANT]
>
> 安装过程中遇到问题，down 掉容器后，最好删除 `application-db` 和 `application-data` 目录后重建容器
