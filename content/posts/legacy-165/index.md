---
title: "使用Docker Compose的搭建SonarQube"
date: 2025-01-05T01:30:08+08:00
lastmod: 2025-01-05T20:00:56+08:00
description: "使用 Docker Compose 搭建 SonarQube 前置条件 - 请确保已安装 Docker Compose https://docs.docker.com/compose/install/ 。 --- 一、通过 Docker Compose 安装 SonarQube 1. 配置 docker-compose.yml 在项目目录下创建 doc..."
categories: ["开发"]
tags: []
draft: false
toc: true
legacyId: 165
legacyFeatured: false
legacyTop: false
---
## 使用 Docker Compose 搭建 SonarQube

### 前置条件
- 请确保已安装 [Docker Compose](https://docs.docker.com/compose/install/)。

---

### 一、通过 Docker Compose 安装 SonarQube

#### 1. 配置 `docker-compose.yml`
在项目目录下创建 `docker-compose.yml` 文件，后续的文件操作均在项目目录下，内容如下：

```yaml
version: "2"

services:
  sonarqube:
    image: sonarqube:lts
    container_name: sonarqube
    depends_on:
      - db
    ports:
      - 29000:9000
    networks:
      - sonarnet
    environment:
      SONARQUBE_JDBC_URL: jdbc:postgresql://db:5432/sonar
      SONARQUBE_JDBC_USERNAME: sonar
      SONARQUBE_JDBC_PASSWORD: sonar
    volumes:
      - ./sonarqube/conf:/opt/sonarqube/conf
      - ./sonarqube/data:/opt/sonarqube/data
      - ./sonarqube/extensions:/opt/sonarqube/extensions
      - ./sonarqube/lib/bundled-plugins:/opt/sonarqube/lib/bundled-plugins
      - ./sonarqube-community-branch-plugin-1.14.0.jar:/opt/sonarqube/extensions/plugins/sonarqube-community-branch-plugin.jar

  db:
    image: postgres
    container_name: postgres
    networks:
      - sonarnet
    environment:
      POSTGRES_USER: sonar
      POSTGRES_PASSWORD: sonar
      POSTGRES_DB: sonar
    volumes:
      - ./postgresql:/var/lib/postgresql
      - ./postgresql/data:/var/lib/postgresql/data

networks:
  sonarnet:
    driver: bridge
```

#### 2. 启动服务
在配置文件所在目录运行以下命令启动 SonarQube 服务：
```bash
docker compose up -d
```

---

### 二、初始化 SonarQube

1. 访问 SonarQube：
   打开浏览器访问 `http://localhost:29000`。

2. 登录：
   使用默认账号 `admin` 和密码 `admin` 登录系统，并按提示重置密码。

3. 初始化完成后，您将看到 SonarQube 的首页界面。

---

### 三、安装插件

SonarQube 的功能可以通过安装插件来扩展。推荐安装以下插件：
- **Chinese Pack**（中文语言包）
- **CheckStyle**（代码规范检查）
- **PMD-P3C**（阿里巴巴编码规约）

#### 插件安装方式
通过以下两种方式安装插件：

##### 1、通过插件商城安装
1. 登录 SonarQube 后，导航到 **Marketplace** 页面。
2. 搜索并找到所需插件，点击 **Install**。{{< external-image src="https://pic.ashersu.cn/aurora/articles/2ac7affddfc9c617d48835209b48b107.png" alt="166df717bfc3a694776b9385c9933ba.png" >}}
3. 插件安装完成后，点击 **Restart Server** 按钮。
{{< external-image src="https://pic.ashersu.cn/aurora/articles/8530f5485177660538cc1ee42751e806.png" alt="cc863701c93eccb3ed8fbb04ad12f08.png" >}}

> **注意**：如果遇到重启后，服务启动不了的问题，需要手动调整文件位置，具体操作如下：
   - 将 `./sonarqube/extensions/downloads` 中的所有插件 `.jar` 文件复制到 `./sonarqube/extensions/plugins` 目录。
   - 删除 `./sonarqube/extensions/downloads` 文件夹内的 `.jar` 文件。
   - 执行以下命令重启服务：
     ```bash
     docker compose restart
     ```

##### 2、手动安装插件
1. 下载所需插件的 `.jar` 文件 [https://github.com/rhinoceros/sonar-p3c-pmd/releases](https://github.com/rhinoceros/sonar-p3c-pmd/releases)
{{< external-image src="https://pic.ashersu.cn/aurora/articles/b881b42d73c63088a947b561bb45d5f7.png" alt="image.png" >}}
2. 将 `.jar` 文件手动复制到 `./sonarqube/extensions/plugins` 目录。
3. 通过以下命令重启服务：
   ```bash
   docker compose restart
   ```

---

### 四、配置 P3C 插件

安装完成后，进入插件配置页面，启用阿里巴巴编码规约规则集：

1. 打开 **质量配置** 页面。
{{< external-image src="https://pic.ashersu.cn/aurora/articles/9c7d63799c86a6ead17e77ce14953984.png" alt="5db4a49cf7ac3eca993afdc394f17ee.png" >}}
2. 创建或选择一个代码质量配置文件。
{{< external-image src="https://pic.ashersu.cn/aurora/articles/7ccc4494e454e3ecd10b84cc25d8ce4c.png" alt="8deb7ffbc5211b867f7ae37ebabac9c.png" >}}
3. 启用 P3C 规则集中的规则，并根据项目需要选择适配的规则集。
{{< external-image src="https://pic.ashersu.cn/aurora/articles/32f190d05ab4830a9f26302f53ea05ed.png" alt="d053c88bee845e2f6a55fd8a953e7af.png" >}}
{{< external-image src="https://pic.ashersu.cn/aurora/articles/6e4ba2334b2b3a7813b9aaa7e6a93fda.png" alt="3311c49041a121b3d8355487731ffdb.png" >}}
4.将`p3c`设置为`java`的默认规则
{{< external-image src="https://pic.ashersu.cn/aurora/articles/eb0e53da4082181de221774e5e072be4.png" alt="image.png" >}}
---

### 五、常见问题处理

#### 插件安装失败
- **原因**：SonarQube 无法操作 Docker 容器外部映射的文件夹。
- **解决方案**：手动将插件从 `extensions/downloads` 目录移动到 `extensions/plugins`，并删除多余文件。

#### 端口占用问题
- **原因**：本地端口 `29000` 已被占用。
- **解决方案**：修改 `docker-compose.yml` 文件中的端口映射配置，例如：
  ```yaml
  ports:
    - 39000:9000
  ```

---
