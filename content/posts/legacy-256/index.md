---
title: "Maven 多模块项目打 jar 包"
date: 2025-04-27T22:49:55+08:00
lastmod: 2025-04-28T10:02:37+08:00
description: "一、用 Assembly Plugin 打 ZIP/JAR 包 1. 新建一个打包模块 ，比如 distribution ： 2. 在 distribution/pom.xml 中： \\ jar\\ 3. 打包命令 （在项目根或指定模块下都行）： 结果在 distribution/target/distribution-1.0-SNAPSHOT.jar..."
categories: ["开发"]
tags: []
draft: false
toc: true
legacyId: 256
legacyFeatured: false
legacyTop: false
---
## 一、用 Assembly Plugin 打 ZIP/JAR 包

1. **新建一个打包模块**，比如 `distribution`：  
   ```
   parent
   ├─ api-model
   ├─ api-path
   ├─ service
   ├─ example
   └─ distribution    ← packaging=jar，用来做 assembly
       └─ pom.xml
   ```
2. **在 `distribution/pom.xml`** 中：  **\<packaging>jar\</packaging>**
   ```xml
   <project>
     <parent>
       <groupId>com.github</groupId>
       <artifactId>OmniModel</artifactId>
       <version>1.0-SNAPSHOT</version>
     </parent>
     <artifactId>distribution</artifactId>
     <packaging>jar</packaging>

     <dependencies>
       <!-- 把所有要打包的模块都作为依赖 -->
       <dependency>
         <groupId>com.github</groupId>
         <artifactId>api-model</artifactId>
         <version>${project.version}</version>
       </dependency>
       <dependency>
         <groupId>com.github</groupId>
         <artifactId>api-path</artifactId>
         <version>${project.version}</version>
       </dependency>
       <dependency>
         <groupId>com.github</groupId>
         <artifactId>service</artifactId>
         <version>${project.version}</version>
       </dependency>
       <dependency>
         <groupId>com.github</groupId>
         <artifactId>example</artifactId>
         <version>${project.version}</version>
       </dependency>
     </dependencies>

     <build>
       <plugins>
         <plugin>
           <artifactId>maven-assembly-plugin</artifactId>
           <version>3.6.0</version>
           <configuration>
             <descriptorRefs>
               <!-- 内置的 jar-with-dependencies -->
               <descriptorRef>jar-with-dependencies</descriptorRef>
             </descriptorRefs>
             <!-- 也可以自定义 assembly.xml 放 src/assembly 下 -->
             <appendAssemblyId>false</appendAssemblyId>
             <finalName>${project.artifactId}-${project.version}</finalName>
           </configuration>
           <executions>
             <execution>
               <id>make-assembly</id>
               <phase>package</phase>
               <goals><goal>single</goal></goals>
             </execution>
           </executions>
         </plugin>
       </plugins>
     </build>
   </project>
   ```
3. **打包命令**（在项目根或指定模块下都行）：  
   ```bash
   mvn clean package -pl distribution
   ```  
   结果在 `distribution/target/distribution-1.0-SNAPSHOT.jar`，里面包含所有子模块的 classes 和依赖。
