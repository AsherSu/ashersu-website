---
title: "maven-assembly-plugin 插件使用详解"
date: 2025-04-27T21:22:42+08:00
lastmod: 2025-04-27T23:08:03+08:00
description: "一、插件坐标 在 pom.xml 的 中引入： 二、核心配置元素 1. / - descriptors 指向自定义的 assembly descriptor 文件路径（相对于项目根目录） - descriptorRefs 使用内置模板，常见值包括： - jar-with-dependencies ：将项目及其依赖打到单一 JAR - bin , src..."
categories: ["开发"]
tags: []
draft: false
toc: true
legacyId: 255
legacyFeatured: false
legacyTop: false
---
## 一、插件坐标

在 `pom.xml` 的 `<build><plugins>` 中引入：

```xml
<plugin>
  <groupId>org.apache.maven.plugins</groupId>
  <artifactId>maven-assembly-plugin</artifactId>
  <version>3.6.0</version>
</plugin>
```


## 二、核心配置元素

### 1. `<descriptors>` / `<descriptorRefs>`

- **descriptors**  
  指向自定义的 assembly descriptor 文件路径（相对于项目根目录）  
  ```xml
  <descriptors>
    <descriptor>src/assembly/assembly.xml</descriptor>
  </descriptors>
  ```
- **descriptorRefs**  
  使用内置模板，常见值包括：  
  - `jar-with-dependencies`：将项目及其依赖打到单一 JAR  
  - `bin`, `src`：生成二进制包（ZIP/TAR）或源码包  
  ```xml
  <descriptorRefs>
    <descriptorRef>jar-with-dependencies</descriptorRef>
  </descriptorRefs>
  ```

### 2. `<formats>`

指定生成包的格式，可选值：`zip`, `tar`, `tar.gz`, `dir`（目录），也可组合：

```xml
<formats>
  <format>zip</format>
  <format>tar.gz</format>
</formats>
```

### 3. `<finalName>`

输出文件名（不含格式后缀），默认是 `${project.artifactId}-${project.version}`：

```xml
<finalName>${project.artifactId}-${project.version}-all</finalName>
```

### 4. `<appendAssemblyId>`

是否在输出名末尾附加 `<id>`（descriptor 中的 `<id>`）：

```xml
<appendAssemblyId>false</appendAssemblyId>
```

## 三、assembly 描述符（assembly.xml）详解

放在比如 `src/assembly/assembly.xml`：

```xml
<assembly xmlns="http://maven.apache.org/plugins/maven-assembly-plugin/assembly/1.1.3"
          xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
          xsi:schemaLocation="http://maven.apache.org/plugins/maven-assembly-plugin/assembly/1.1.3 
                              http://maven.apache.org/xsd/assembly-1.1.3.xsd">

  <!-- 1. 唯一标识 appendAssemblyId，影响默认输出名是否带 -all-->
  <id>all</id>

  <!-- 2. 打包格式 -->
  <formats>
    <format>zip</format>
  </formats>

  <!-- 3. 模块集：将 reactor 中各模块的产物纳入 -->
  <moduleSets>
    <moduleSet>
      <!-- 是否包含所有 multi-module Reactor 项目 -->
      <useAllReactorProjects>true</useAllReactorProjects>
      <binaries>
        <!-- 是否解压模块的 Jar -->
        <unpack>true</unpack>
        <!-- 解压到包内的相对路径 -->
        <outputDirectory>/</outputDirectory>
      </binaries>
    </moduleSet>
  </moduleSets>

  <!-- 4. 依赖集：把所有运行时依赖打包 -->
  <dependencySets>
    <dependencySet>
      <scope>runtime</scope>
      <!-- 是否包含项目自身 artifact -->
      <useProjectArtifact>false</useProjectArtifact>
      <!-- 是否解压第三方依赖 Jar 内文件 -->
      <unpack>true</unpack>
      <outputDirectory>/lib</outputDirectory>
    </dependencySet>
  </dependencySets>

  <!-- 5. 文件集：自定义文件或目录添加 -->
  <fileSets>
    <fileSet>
      <!-- 本地机器上的目录 -->
      <directory>config</directory>
      <!-- 包内放置位置 -->
      <outputDirectory>config</outputDirectory>
      <!-- 包含/排除模式 -->
      <includes>
        <include>*.yml</include>
      </includes>
    </fileSet>
  </fileSets>

  <!-- 6. 依赖于外部资源时可用 relocations、fileMode 等高级配置 -->
  <!-- 省略 -->
</assembly>
```

下面是 Maven Assembly Plugin 自定义描述符（`assembly.xml`）中可用的顶层元素及其说明与默认值：  

| 参数                               | 说明                                                                                                                                         | 默认值                                    |
|------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------|
| `id`                               | 定义本次 assembly 的标识符，用于生成的归档文件名及作为发布时的 classifier。                                                                                          | 无（必填）                                |
| `formats/format*`                  | 指定要生成的归档格式，可多选（如 `zip`、`tar.gz`、`jar`、`dir` 等）。                                                                                       | 无（必填）                                |
| `includeBaseDirectory`             | 是否在归档中包含一个以 `<baseDirectory>` 命名的顶层目录；如果设为 `false`，解压时文件直接落在当前目录。                                                       | `true`  ([Apache Maven Assembly Plugin – Assembly](https://maven.apache.org/plugins/maven-assembly-plugin/assembly.html))              |
| `baseDirectory`                    | 当 `includeBaseDirectory=true` 时，作为顶层目录的名称；若不设置，默认为 `${project.build.finalName}`。                                                     | `${project.build.finalName}`  ([Apache Maven Assembly Plugin – Assembly](https://maven.apache.org/plugins/maven-assembly-plugin/assembly.html)) |
| `includeSiteDirectory`             | 是否把 Maven Site 生成目录一起打包（路径由插件的 `siteDirectory` 参数决定）。                                                                       | `false`  ([Apache Maven Assembly Plugin – Assembly](https://maven.apache.org/plugins/maven-assembly-plugin/assembly.html))             |
| `containerDescriptorHandlers/*`    | 一组 `<containerDescriptorHandler>` 配置，用于对特定类型的描述符（如 `components.xml`、`web.xml`）进行聚合处理。                                              | 无                                        |
| `moduleSets/moduleSet*`            | 按模块（`<modules>`）分类包含子项目，支持源码 (`<sources>`) 或二进制 (`<binaries>`) 打包，以及过滤规则。                                                     | 无                                        |
| `fileSets/fileSet*`                | 按文件集合包含单个或多个目录下的文件，支持 `includes`/`excludes`、输出路径(`<outputDirectory>`)及权限(`fileMode`/`directoryMode`)等配置。                          | 无                                        |
| `files/file*`                      | 单个文件项，精确控制源路径(`<source>`)、目标目录(`<outputDirectory>`)、重命名(`<destName>`)及权限、过滤等。                                                     | 无                                        |
| `dependencySets/dependencySet*`    | 按依赖集合包含项目的第三方库或自身产物，支持范围(`scope`)、是否解包(`unpack`)、依赖过滤(`includes`/`excludes`)等。                                            | 无                                        |
| `componentDescriptors/*`           | 引用并合并其它共享的 descriptor 组件 XML（路径相对当前 descriptor 所在目录或 classpath）。                                                           | 无                                        |

> **说明**：  
> - 以上带 `*` 的元素均可重复出现（列表形式）。  
> - “无” 表示该参数无内置默认值，如未配置则等同于不启用该功能；必填项（`id`、`formats`）必须至少出现一次。  
> - 表格中默认值和说明均来自官方文档  ([Apache Maven Assembly Plugin – Assembly](https://maven.apache.org/plugins/maven-assembly-plugin/assembly.html))。


## 四、插件 `<configuration>` 可选参数

| 参数                   | 说明                                                         | 默认值                    |
|------------------------|--------------------------------------------------------------|---------------------------|
| `descriptors`            | 自定义 descriptor 列表                                       | —                         |
| `formats`             | 指定格式（zip、tar.gz、dir）                                 | —                         |
| `finalName`              | 输出文件的基础名                                             | `${artifactId}-${version}`|
| `appendAssemblyId`       |使用在 descriptor（或 descriptorRef）里声明了一个 ID，或者使用自带的 jar-with-dependencies                                     | `true`                    |
| `attach`                  | 是否将非主输出（携带appendAssemblyId的jar包）附加到项目，方便 `install`、`deploy`      | `false`                   |
| `id`                     | assembly 描述符里指定的 `<id>`，影响默认输出名               | —                         |
| `additionalProperties`         | 一组额外的属性，用于资源过滤时替换表达式。  ([Apache Maven Assembly Plugin – assembly:single](https://maven.apache.org/plugins/maven-assembly-plugin/single-mojo.html))                                                                                             | 无                                                   |
| `appendAssemblyId`             | 设置为 `false` 时，打包结果文件名中不包含 assemblyId，也不会生成带 classifier 的附加 artifact。  ([Apache Maven Assembly Plugin – assembly:single](https://maven.apache.org/plugins/maven-assembly-plugin/single-mojo.html))                                  | `true`                                               |
| `archive`                      | 配置打包归档时（尤其是 .jar）使用的 MavenArchiveConfiguration，例如指定 Manifest 文件等。  ([Apache Maven Assembly Plugin – assembly:single](https://maven.apache.org/plugins/maven-assembly-plugin/single-mojo.html))                                    | 无                                                   |
| `archiveBaseDirectory`         | 指定归档器创建文件时的基准目录，会在 descriptor 中的 `<directory>` 前追加此路径。  ([Apache Maven Assembly Plugin – assembly:single](https://maven.apache.org/plugins/maven-assembly-plugin/single-mojo.html))                                               | 无                                                   |
| `archiverConfig`               | 可为特定归档格式提供额外的 Plexus XML 配置，用于反射方式设置 Archiver 实例的选项。  ([Apache Maven Assembly Plugin – assembly:single](https://maven.apache.org/plugins/maven-assembly-plugin/single-mojo.html))                                          | 无                                                   |
| `attach`                       | 控制是否将生成的 assembly 自动以带 classifier 的形式附加（attach）到项目 artifact 上，可被 `install`/`deploy` 上传。  ([Apache Maven Assembly Plugin – assembly:single](https://maven.apache.org/plugins/maven-assembly-plugin/single-mojo.html))           | `true`                                               |
| `delimiters`                   | 资源过滤时识别表达式的分隔符集合，格式为 `beginToken*endToken`，若无 `*` 则表示相同分隔符，如默认 `${*}` 与 `@`。  ([Apache Maven Assembly Plugin – assembly:single](https://maven.apache.org/plugins/maven-assembly-plugin/single-mojo.html))         | ```${*}`, `@````                                      |
| `descriptorRefs`               | 指定要使用的内置 descriptor 引用（classpath 内），默认包含 `bin`, `jar-with-dependencies`, `src`, `project`。  ([Apache Maven Assembly Plugin – assembly:single](https://maven.apache.org/plugins/maven-assembly-plugin/single-mojo.html))              | 无                                                   |
| `descriptors`                  | 指定自定义 descriptor 文件（相对路径或绝对路径）列表。  ([Apache Maven Assembly Plugin – assembly:single](https://maven.apache.org/plugins/maven-assembly-plugin/single-mojo.html))                                                                       | 无                                                   |
| `descriptorSourceDirectory`    | 指定扫描 descriptor 文件的目录（一般配合 `descriptors` 或 `descriptorRefs` 使用）。  ([Apache Maven Assembly Plugin – assembly:single](https://maven.apache.org/plugins/maven-assembly-plugin/single-mojo.html))                                          | 无                                                   |
| `dryRun`                       | 若为 `true`，只执行到调用 `Archiver.createArchive()` 之前的所有步骤，不真正创建归档。  ([Apache Maven Assembly Plugin – assembly:single](https://maven.apache.org/plugins/maven-assembly-plugin/single-mojo.html))                                         | `false`                                              |
| `encoding`                     | 资源过滤时使用的字符编码方案，通常与 `${project.build.sourceEncoding}` 保持一致。  ([Apache Maven Assembly Plugin – assembly:single](https://maven.apache.org/plugins/maven-assembly-plugin/single-mojo.html))                                          | `${project.build.sourceEncoding}`                    |
| `escapeString`                 | 用于前缀表达式以避免其被过滤（不被替换），例如使用 `\` 则 `\${foo}` 会保留为 `${foo}`。  ([Apache Maven Assembly Plugin – assembly:single](https://maven.apache.org/plugins/maven-assembly-plugin/single-mojo.html))                                | 无                                                   |
| `filters`                      | 额外的过滤属性文件列表，会与系统属性、项目属性及 POM 中的过滤器一起应用。  ([Apache Maven Assembly Plugin – assembly:single](https://maven.apache.org/plugins/maven-assembly-plugin/single-mojo.html))                                                  | 无                                                   |
| `finalName`                    | 组装输出文件的文件名（不含扩展名），仅影响 `target` 目录下的名称，上传时仍遵循默认命名规范。  ([Apache Maven Assembly Plugin – assembly:single](https://maven.apache.org/plugins/maven-assembly-plugin/single-mojo.html))                               | `${project.build.finalName}`                         |
| `formats`                      | 指定生成哪些格式的归档（如 `zip`、`tar.gz`、`dir` 等），可一次生成多种格式。  ([Apache Maven Assembly Plugin – assembly:single](https://maven.apache.org/plugins/maven-assembly-plugin/single-mojo.html))                                              | 无                                                   |
| `ignoreDirFormatExtensions`    | 若为 `true`，在 `dir` 格式生成目录时不添加 `.dir` 后缀。  ([Apache Maven Assembly Plugin – assembly:single](https://maven.apache.org/plugins/maven-assembly-plugin/single-mojo.html))                                                                   | `true`                                               |
| `ignoreMissingDescriptor`      | 若为 `true`，descriptor 缺失时不报错，跳过继续执行。  ([Apache Maven Assembly Plugin – assembly:single](https://maven.apache.org/plugins/maven-assembly-plugin/single-mojo.html))                                                                        | `false`                                              |
| `ignorePermissions`            | 若为 `true`，跳过所有 chmod 调用，忽略 descriptor 中或依赖解包中的文件权限设置。  ([Apache Maven Assembly Plugin – assembly:single](https://maven.apache.org/plugins/maven-assembly-plugin/single-mojo.html))                                         | `false`                                              |
| `includeProjectBuildFilters`   | 若为 `true`，除了 assembly 自身定义的过滤器，还会使用 `${project.build.filters}` 中定义的过滤器。  ([Apache Maven Assembly Plugin – assembly:single](https://maven.apache.org/plugins/maven-assembly-plugin/single-mojo.html))                         | `true`                                               |
| `inlineDescriptors`            | 在 POM 内联定义一个或多个 `<assembly>` 描述，无需外部 descriptor 文件。  ([Apache Maven Assembly Plugin – assembly:single](https://maven.apache.org/plugins/maven-assembly-plugin/single-mojo.html))                                                 | 无                                                   |
| `mergeManifestMode`            | 配置 JarArchiver 在合并多个 Manifest 时的策略模式。  ([Apache Maven Assembly Plugin – assembly:single](https://maven.apache.org/plugins/maven-assembly-plugin/single-mojo.html))                                                                       | 无                                                   |
| `outputDirectory`              | 生成归档文件的目标目录。  ([Apache Maven Assembly Plugin – assembly:single](https://maven.apache.org/plugins/maven-assembly-plugin/single-mojo.html))                                                                                              | `${project.build.directory}`                         |
| `outputTimestamp`              | 用于可重现构建的时间戳，可为 ISO 8601 格式或自 epoch 秒数。  ([Apache Maven Assembly Plugin – assembly:single](https://maven.apache.org/plugins/maven-assembly-plugin/single-mojo.html))                                                              | `${project.build.outputTimestamp}`                   |
| `overrideGid`                  | 在支持存储 group ID 的归档格式中，覆盖默认的 group ID。  ([Apache Maven Assembly Plugin – assembly:single](https://maven.apache.org/plugins/maven-assembly-plugin/single-mojo.html))                                                                    | 无                                                   |
| `overrideGroupName`            | 在支持存储 group name 的归档格式中，覆盖默认的 group name。  ([Apache Maven Assembly Plugin – assembly:single](https://maven.apache.org/plugins/maven-assembly-plugin/single-mojo.html))                                                                | 无                                                   |
| `overrideUid`                  | 在支持存储 user ID 的归档格式中，覆盖默认的 user ID。  ([Apache Maven Assembly Plugin – assembly:single](https://maven.apache.org/plugins/maven-assembly-plugin/single-mojo.html))                                                                       | 无                                                   |
| `overrideUserName`             | 在支持存储 user name 的归档格式中，覆盖默认的 user name。  ([Apache Maven Assembly Plugin – assembly:single](https://maven.apache.org/plugins/maven-assembly-plugin/single-mojo.html))                                                                   | 无                                                   |
| `recompressZippedFiles`        | 若为 `true`，对添加到归档中的 zip/jar 文件重新压缩，可减小体积但会显著增加耗时。  ([Apache Maven Assembly Plugin – assembly:single](https://maven.apache.org/plugins/maven-assembly-plugin/single-mojo.html))                                            | `true`                                               |
| `runOnlyAtExecutionRoot`       | 若为 `true`，多模块构建中仅在顶层项目目录执行 assembly。  ([Apache Maven Assembly Plugin – assembly:single](https://maven.apache.org/plugins/maven-assembly-plugin/single-mojo.html))                                                                   | `false`                                              |
| `skipAssembly`                 | 若为 `true`，跳过 assembly 执行（方便在不同 profile 中开启/关闭）。  ([Apache Maven Assembly Plugin – assembly:single](https://maven.apache.org/plugins/maven-assembly-plugin/single-mojo.html))                                                         | `false`                                              |
| `tarLongFileMode`              | 设置长文件路径（>100 字符）在 Tar 归档中的处理方式，可选 `warn`, `fail`, `truncate`, `gnu`, `posix`, `posix_warn`, `omit`。  ([Apache Maven Assembly Plugin – assembly:single](https://maven.apache.org/plugins/maven-assembly-plugin/single-mojo.html)) | `warn`                                               |
| `updateOnly`                   | 若为 `true`，仅在已有归档存在时更新，不重新生成。  ([Apache Maven Assembly Plugin – assembly:single](https://maven.apache.org/plugins/maven-assembly-plugin/single-mojo.html))                                                                          | `false`                                              |
| `workDirectory`                | 解压依赖或中间产物时使用的工作目录。  ([Apache Maven Assembly Plugin – assembly:single](https://maven.apache.org/plugins/maven-assembly-plugin/single-mojo.html))                                                                                  | `${project.build.directory}/assembly/work`           |

## 五、完整 Plugin 配置示例

```xml
<build>
  <plugins>
    <plugin>
      <groupId>org.apache.maven.plugins</groupId>
      <artifactId>maven-assembly-plugin</artifactId>
      <version>3.6.0</version>
      <configuration>
        <!-- 引用自定义 descriptor -->
        <descriptors>
          <descriptor>src/assembly/assembly.xml</descriptor>
        </descriptors>
        <!-- 或者使用内置模板 -->
        <!-- <descriptorRefs>
          <descriptorRef>jar-with-dependencies</descriptorRef>
        </descriptorRefs> -->
        <finalName>${project.artifactId}-${project.version}-bundle</finalName>
        <appendAssemblyId>false</appendAssemblyId>
        <attach>true</attach>
      </configuration>
      <executions>
        <execution>
          <id>make-assembly</id>
          <phase>package</phase>
          <goals>
            <goal>single</goal>
          </goals>
        </execution>
      </executions>
    </plugin>
  </plugins>
</build>
```

执行：

```bash
mvn clean package
```

将在 `target/` 目录生成：  
- 自定义格式：`${artifactId}-${version}-${assemblyId}.${format}`  
- 若 `attach=true`，还会把它当作附加 artifact 推送到仓库。


## 六、常见问题

1. **依赖冲突**：与 Shade 插件相比，Assembly 不提供 relocation，冲突时需手动排除。  
2. **目录结构**：默认会在压缩包内多一级 baseDir，可通过 `<includeBaseDirectory>false</includeBaseDirectory>` 关闭。  
3. **执行速度**：Assembly 在处理大量小文件时较慢，可考虑先聚合到单一目录再打包。
