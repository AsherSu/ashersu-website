---
title: "Kestra 相关概念及使用教程"
date: 2025-04-18T13:52:17+08:00
lastmod: 2025-04-24T11:40:43+08:00
description: "一、核心概念 1. Workflow（流程） - 最小执行单元，定义了一系列按顺序或并行执行的 Task。 - 通常用 YAML/JSON 描述，保存在 namespace 下。 2. Task（任务） - Workflow 中的一个步骤，代表一个具体操作（如：执行 SQL、调用 HTTP 接口、处理文件、启动子流程等）。 - 插件化：社区或官方提供丰..."
categories: ["运维"]
tags: []
draft: false
toc: true
legacyId: 226
legacyFeatured: false
legacyTop: false
---
## 一、核心概念

1. **Workflow（流程）**  
   - 最小执行单元，定义了一系列按顺序或并行执行的 Task。  
   - 通常用 YAML/JSON 描述，保存在 `namespace` 下。

2. **Task（任务）**  
   - Workflow 中的一个步骤，代表一个具体操作（如：执行 SQL、调用 HTTP 接口、处理文件、启动子流程等）。  
   - 插件化：社区或官方提供丰富插件，可对接各类系统（数据库、消息队列、云存储等）。

3. **Trigger（触发器）**  
   - 用于启动 Workflow 的条件。  
   - 支持多种类型：基于时间的定时触发（Cron/Schedule）、HTTP 调用、文件出现、消息队列消息等。

4. **Namespace（命名空间）**  
   - 将 Workflow 做逻辑隔离。  
   - 不同团队或业务可以使用不同 namespace，避免冲突。

5. **Variables（变量）**  
   - 上下游任务间传递数据。  
   - 支持在 YAML 中通过 `${{ }}` 方式读取/引用。

6. **Execution（执行实例）**  
   - 每次 Workflow 被触发后，都会产生一个 Execution，对应一次完整的执行流程。  
   - 可以在 UI/CLI 上查看状态、日志、输入输出。

## 二、快速安装与运行

下面以本地单机模式为例，演示如何快速搭建并运行 Kestra。

1. **下载并启动**  
   ```bash
   # 直接使用 Docker 方式
   docker run -d \
     --name kestra \
     -p 8080:8080 \
     -v $(pwd)/flows:/data/flows \
     kestra/kestra:latest
   ```
   - 容器内默认读取 `/data/flows` 目录下的 YAML。  
   - Web UI 默认在 `http://localhost:8080`。

2. **登录 UI**  
   - 默认无需认证，直接访问即可。  
   - 可以在 “Namespaces” 下创建或切换命名空间。


## 三、定义你的第一个 Workflow

在 `flows/demo` 目录下，新建文件 `hello-world.yaml`：

```yaml
id: hello-world
namespace: demo
tasks:
  - id: hello
    type: io.kestra.core.tasks.debugs.Echo
    format: "Hello, Kestra! 时间：${{ now('yyyy-MM-dd HH:mm:ss') }}"
```

- `id`：流程标识，全局唯一（同一 namespace 内）。  
- `tasks`：仅包含一个 `Echo` 任务，打印当前时间。

将此 YAML 放到绑定的本地目录（如上例 `$(pwd)/flows/demo`），Kestra 会自动加载。


## 四、触发执行

1. **手动触发（UI）**  
   - 在 Web UI → Flows → 选择 `demo/hello-world` → 点击 “Run” 即可手动触发。

2. **CLI 触发**  
   ```bash
   docker exec kestra \
     kestra run demo/hello-world
   ```

3. **定时触发（Schedule）**  
   在 Workflow 顶部添加 `triggers`：
   ```yaml
   triggers:
     - id: daily
       type: io.kestra.core.models.triggers.Cron
       schedule: "0 0 * * *"    # 每天零点执行
   ```


## 五、查看执行情况

- **UI 上查看**  
  - Execution 列表可查看每次执行的状态（Running、Success、Failed）。  
  - 点击进入可查看 **日志**、**任务输入输出**、**执行图**。

- **日志与输出**  
  - 在每个 Task 下会打印标准输出，并可在 Task 定义中引用输出变量供下游任务使用。


## 六、进阶功能

1. **并行与分支**  
   ```yaml
   tasks:
     - id: start
       type: io.kestra.core.tasks.debugs.Echo
       format: "Start"
     - id: branch
       type: io.kestra.core.tasks.flows.Parallel
       tasks:
         - id: task1
           type: io.kestra.core.tasks.debugs.Echo
           format: "分支 1"
         - id: task2
           type: io.kestra.core.tasks.debugs.Echo
           format: "分支 2"
     - id: end
       type: io.kestra.core.tasks.debugs.Echo
       format: "End"
   ```

2. **条件执行**  
   ```yaml
   tasks:
     - id: check
       type: io.kestra.core.tasks.flows.If
       condition: "${{ execution.outputs['value'] > 10 }}"
       then:
         - id: greater
           type: io.kestra.core.tasks.debugs.Echo
           format: "大于 10"
       else:
         - id: lesser
           type: io.kestra.core.tasks.debugs.Echo
           format: "小于等于 10"
   ```

3. **重试策略**  
   ```yaml
   tasks:
     - id: unstable
       type: your.custom.task
       retries: 3          # 最多重试 3 次
       retryDelay: PT30S   # 每次失败后等待 30 秒
   ```

4. **插件管理**  
   - Kestra 支持通过环境变量或 `application.yml` 加载自定义插件 JAR。  
   - 可以对接 Kafka、MinIO、Snowflake、Slack、PagerDuty 等。


## 七、实践示例：对接 S3 + Spark

1. **前提**  
   - 已安装并运行 Spark 集群  
   - 拥有 AWS S3 访问权限

2. **示例 Flow**  
   ```yaml
   id: spark-s3-example
   namespace: data
   tasks:
     - id: download
       type: io.kestra.plugin.s3.S3Download
       bucket: your-bucket
       key: data/input.csv
       endpoint: https://s3.amazonaws.com
     - id: process
       type: io.kestra.plugin.sparksql.SparkSql
       sparkApp:
         file: local:///opt/spark/examples/jars/spark-examples.jar
         className: org.apache.spark.examples.SparkPi
         args:
           - "1000"
       mainApplicationFile: s3a://your-bucket/jars/your-spark-job.jar
     - id: upload
       type: io.kestra.plugin.s3.S3Upload
       bucket: your-bucket
       key: data/output.csv
       src: "/kestra/data/output.csv"
   ```


## 八、社区与文档

- **官网文档**：https://kestra.io  
- **GitHub**：https://github.com/kestra-io/kestra  
- **社区支持**：Slack、Discussions、Stack Overflow
