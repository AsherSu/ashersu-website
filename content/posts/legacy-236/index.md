---
title: "Jenkins 部署及流水线配置"
date: 2025-04-21T13:54:49+08:00
lastmod: 2025-04-23T16:55:56+08:00
description: "一、Jenkins 部署 1. 环境准备 - Java 版本 ：Jenkins 2.x 及以上需要 Java 8（或更高）的运行时环境。 - 操作系统 ：常见 Linux（Ubuntu、CentOS）、Windows、macOS，或者通过 Docker 容器部署。 2. 常用安装方式 | 安装方式 | 适用场景 | 简要步骤 | | ---------..."
categories: ["运维"]
tags: []
draft: false
toc: true
legacyId: 236
legacyFeatured: false
legacyTop: false
---
## 一、Jenkins 部署

### 1. 环境准备

- **Java 版本**：Jenkins 2.x 及以上需要 Java 8（或更高）的运行时环境。
- **操作系统**：常见 Linux（Ubuntu、CentOS）、Windows、macOS，或者通过 Docker 容器部署。

### 2. 常用安装方式



| 安装方式           | 适用场景         | 简要步骤                                                     |
| ------------------ | ---------------- | ------------------------------------------------------------ |
| **apt/yum 包管理** | 服务器上长期运行 | 1. 添加官方仓库 2. `apt-get install jenkins` 或 `yum install jenkins` 3. 启动并设置开机自启 |
| **Docker 镜像**    | 测试或容器化部署 | 1. `docker pull jenkins/jenkins:lts` 2. `docker run -d -p 8080:8080 -p 50000:50000 --name jenkins jenkins/jenkins:lts` |
| **WAR 包直跑**     | 便捷试用         | 1. [官网](https://www.jenkins.io)下载`jenkins.war` 2. `java -jar jenkins.war --httpPort=8080` |

#### 以 Ubuntu/Debian 为例（apt 安装）

```bash
# 1. 安装 Java
sudo apt-get update
sudo apt-get install -y openjdk-11-jdk

# 2. 添加 Jenkins 官方 apt 源
wget -q -O - https://pkg.jenkins.io/debian-stable/jenkins.io.key | sudo apt-key add -
sudo sh -c 'echo deb https://pkg.jenkins.io/debian-stable binary/ > \
    /etc/apt/sources.list.d/jenkins.list'

# 3. 安装 Jenkins
sudo apt-get update
sudo apt-get install -y jenkins

# 4. 启动并开机自启
sudo systemctl start jenkins
sudo systemctl enable jenkins
```

> **访问与初始管理员密码**
>  浏览器访问 `http://<服务器IP>:8080`，根据提示输入管理员密码，密码可在 `/var/lib/jenkins/secrets/initialAdminPassword` 中查看。

## 二、Jenkins 流水线配置

Jenkins Pipeline 是用来通过代码定义连续集成/持续交付（CI/CD）流程的机制。主要分为两种语法：**声明式（Declarative）\**和\**脚本式（Scripted）**。

### 1. 全局准备

1. 安装必要插件
   - **Pipeline**
   - **Git**（或你所用的 SCM 插件）
   - **Docker Pipeline**（如果要在流水线中操作 Docker）
   - **Credentials Binding**（凭据管理）
2. 配置全局凭据
   - 在 “Manage Jenkins” → “Credentials” 中添加 Git SSH Key、Docker Registry 凭据、服务器 SSH 凭据等。

### 2. 创建 Pipeline 作业

1. 在 Jenkins 首页点击 **新建任务** → 选择 **Pipeline** → 输入名称 → 保存。
2. 在 “Pipeline” 配置页面：
   - **Definition**：选择 “Pipeline script from SCM”
   - **SCM**：Git
   - **Repository URL**：填写你的代码仓库地址
   - **Credentials**：选择之前创建的凭据（如私钥）
   - **Script Path**：通常为 `Jenkinsfile`

### 3. Jenkinsfile 示例（声明式 Pipeline）

以下示例展示一个典型的 Java/Maven 项目从拉取代码到构建、测试、打包并发布 Docker 镜像的过程：

```groovy
pipeline {
    agent any

    environment {
        // 定义环境变量
        REGISTRY = 'registry.example.com'
        IMAGE_NAME = "my-app"
    }

    stages {
        stage('Checkout') {
            steps {
                // 拉取代码
                checkout scm
            }
        }

        stage('Build') {
            steps {
                // 使用 Maven 构建
                sh 'mvn clean package -DskipTests'
            }
            post {
                success {
                    archiveArtifacts artifacts: 'target/*.jar', fingerprint: true
                }
            }
        }

        stage('Test') {
            steps {
                // 运行单元测试
                sh 'mvn test'
            }
        }

        stage('Docker Build & Push') {
            steps {
                script {
                    // 登录私有仓库
                    docker.withRegistry("https://${env.REGISTRY}", 'docker-registry-credentials') {
                        def image = docker.build("${env.REGISTRY}/${env.IMAGE_NAME}:${env.BUILD_NUMBER}")
                        image.push()
                    }
                }
            }
        }

        stage('Deploy to Staging') {
            steps {
                // 通过 SSH 部署到测试环境
                sshagent (credentials: ['staging-server-ssh']) {
                    sh """
                       ssh -o StrictHostKeyChecking=no user@staging.example.com \\
                         'docker pull ${env.REGISTRY}/${env.IMAGE_NAME}:${env.BUILD_NUMBER} && \\
                          docker stop my-app || true && \\
                          docker rm my-app || true && \\
                          docker run -d --name my-app -p 8080:8080 \\
                            ${env.REGISTRY}/${env.IMAGE_NAME}:${env.BUILD_NUMBER}'
                    """
                }
            }
        }
    }

    post {
        always {
            // 构建完成后，发送通知（可选）
            echo "Build #${env.BUILD_NUMBER} finished with result: ${currentBuild.currentResult}"
        }
    }
}
```

### 4. 关键点说明

- **agent any**：在任何可用节点执行。也可指定 `label 'docker-node'`。
- **环境变量**：`environment {}` 中统一管理，方便复用。
- **credentials**：通过 `docker.withRegistry`、`sshagent` 等方式安全使用凭据 ID。
- **post**：在每个 stage 或整个 pipeline 完成后执行清理、通知等操作。

## 三、进阶和常见问题

1. **多分支流水线（Multibranch Pipeline）**

   - 支持自动扫描仓库中所有分支并为每个分支运行流水线，适合 Git Flow、GitHub Flow。
   - 在 Jenkins 首页选择 **新建任务 → Multibranch Pipeline**，填写仓库地址并添加扫描策略。

2. **流水线并行执行**

   ```groovy
   stage('Test') {
       parallel {
           unit: { sh 'mvn test -Dgroups=unit' }
           integration: { sh 'mvn test -Dgroups=integration' }
       }
   }
   ```

3. **Blue Ocean 可视化**

   - 安装 **Blue Ocean** 插件后，可获得更直观的流水线视图和分支管理界面。

4. **常见权限问题**

   - 确保 Jenkins 运行用户有 Docker 权限。
   - Windows 上要注意防火墙和端口冲突。


通过以上步骤，你就能完成 Jenkins 的部署与流水线配置。根据实际项目需求，可进一步自定义 Stage、添加质量分析（SonarQube）、滚动升级策略等。祝你 CI/CD 之旅顺利！
