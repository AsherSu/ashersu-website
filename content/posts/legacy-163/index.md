---
title: "Maven 命令详解"
date: 2024-12-31T12:49:47+08:00
lastmod: 2025-04-24T11:30:25+08:00
description: "一、Maven 生命周期命令 Maven 定义了一系列标准的构建阶段（Phase），通过执行对应的命令可以触发这些阶段以及之前所有阶段的执行。 | 阶段 | 命令 | 功能 | |:----------|:---------------------|:---------------------------------------------------..."
categories: ["开发"]
tags: []
draft: false
toc: true
legacyId: 163
legacyFeatured: false
legacyTop: false
---
## 一、Maven 生命周期命令

Maven 定义了一系列标准的构建阶段（Phase），通过执行对应的命令可以触发这些阶段以及之前所有阶段的执行。

| 阶段       | 命令                  | 功能                                                         |
|:----------|:---------------------|:-------------------------------------------------------------|
| validate  | `mvn validate`       | 校验项目是否正确、必要信息是否齐全                           |
| compile   | `mvn compile`        | 编译项目源码                                                 |
| test      | `mvn test`           | 编译并运行单元测试                                           |
| package   | `mvn package`        | 将编译好的代码打包（如 JAR、WAR）                            |
| verify    | `mvn verify`         | 运行任何集成测试，验证包是否有效                             |
| install   | `mvn install`        | 将包安装到本地仓库，以供其它本地项目依赖                     |
| deploy    | `mvn deploy`         | 将最终包发布到远程仓库，供团队共享                           |

> **示例：**  
> 在命令行进入项目根目录后执行：  
> ```bash
> mvn clean install -DskipTests
> ```
> 依次执行 `clean`（清理上次构建产物）和 `install` 阶段，跳过测试。


## 二、常用插件命令

除了生命周期外，Maven 的插件（Plugin）提供了丰富的功能，通过 `mvn <plugin>:<goal>` 调用。

### 1. 项目骨架生成

```bash
mvn archetype:generate \
  -DgroupId=com.example \
  -DartifactId=my-app \
  -DarchetypeArtifactId=maven-archetype-quickstart \
  -DinteractiveMode=false
```
- `groupId`：组织 ID  
- `artifactId`：项目 ID  
- `archetypeArtifactId`：骨架模板  

### 2. 依赖管理

- **查看依赖树**  
  ```bash
  mvn dependency:tree
  ```
- **复制依赖到指定目录**  
  ```bash
  mvn dependency:copy-dependencies \
    -DoutputDirectory=lib
  ```
- **更新到最新依赖版本**（需要 `versions-maven-plugin`）
  ```bash
  mvn versions:use-latest-releases
  ```

### 3. POM/配置相关

- **查看生效的 POM**  
  ```bash
  mvn help:effective-pom
  ```
- **查看当前激活的 Profile**  
  ```bash
  mvn help:active-profiles
  ```

### 4. 站点生成

```bash
mvn site
```
- 在 `target/site` 目录下生成项目站点，包括项目报告、依赖信息等。

### 5. 插件帮助

```bash
mvn plugin:help \
  -Dplugin=compiler
```
- 查看指定插件（如 maven-compiler-plugin）的所有可用 Goal 和参数。


## 三、常用参数说明

- `-DskipTests`：跳过测试阶段  
- `-Dmaven.test.skip=true`：编译时不编译测试代码并跳过测试  
- `-P<profile>`：激活对应的 Profile，例如 `-Pprod`  
- `-U`：强制更新 SNAPSHOT 依赖  
- `-o`：离线模式，不从远程仓库下载依赖  
- `-X`：开启调试日志，输出详细执行信息  


## 四、示例整合

```bash
# 1. 生成一个新的 Java 项目
mvn archetype:generate \
  -DgroupId=com.acme \
  -DartifactId=demo-app \
  -DarchetypeArtifactId=maven-archetype-quickstart \
  -DinteractiveMode=false

cd demo-app

# 2. 编译并运行测试
mvn clean test

# 3. 打包并安装到本地仓库，跳过测试
mvn clean package install -DskipTests -Pprod

# 4. 查看依赖树
mvn dependency:tree

# 5. 生成项目站点
mvn site
```
