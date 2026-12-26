---
title: "10-Dockerfile使用"
date: 2024-12-29T15:06:26+08:00
lastmod: 2025-01-05T19:55:48+08:00
description: "dockerfile 常用命令 FROM 基础镜像，当前新镜像是基于那个镜像 MAINTAINER 镜像维护者的姓名和邮箱 RUN 容器构建时需要运行的命令 EXPOSE 容器运行时候需要暴露的端口 WORKDIR 在容器创建后，终端进入的工作目录 ENV 构建镜像时候设置环境变量 ADD 将宿主机目录下的文件拷贝进镜像且ADD命令会自动处理URL和t..."
categories: ["运维"]
tags: []
draft: false
toc: true
legacyId: 143
legacyFeatured: false
legacyTop: false
---
## dockerfile  常用命令

**FROM     基础镜像，当前新镜像是基于那个镜像**

**MAINTAINER    镜像维护者的姓名和邮箱**

**RUN      容器构建时需要运行的命令**

**EXPOSE   容器运行时候需要暴露的端口**

**WORKDIR   在容器创建后，终端进入的工作目录**

**ENV    构建镜像时候设置环境变量**

**ADD    将宿主机目录下的文件拷贝进镜像且ADD命令会自动处理URL和tar解压**

**COPY  类似ADD，将文件和目录拷贝到镜像中，但不解压和URL处理**

**VOLUME   容器数据卷，用于数据保存和持久化工作**

**CMD  容器启动时候运行命令，多个CMD只有最后一个生效，CMD会被docker run 之后参数替换**

**ENTRYPOINT  容器启动时候运行命令，不会被替换**

**ONBUILD   构建一个被继承的Dockerfile时运行命令，父镜像在被子镜像继承后触发**


格式

该指令不区分大小写。但是，约定是大写，以便更轻松地将它们与参数区分开。

Docker Dockerfile按顺序运行指令。一个Dockerfile 必须用`FROM`指令开始。这可能在解析器指令，注释和全局范围的 ARG之后。该FROM指令指定要从中构建父图像。FROM 只能在一个或多个ARG指令之前，这些指令声明在中的FROM行中使用的参数Dockerfile。


## 一、FROM

FROM指令是最重要的一个并必须为Dockerfile文件开篇的非注释的行，用于为镜像文件构建构成中指定基础镜像，后续的指令运行于此基础惊醒提供环境

这个镜像可以是任意可使用镜像，默认docker build会从本地仓库找到指定的镜像文件，如果不存在就会从Docker HUb上拉取

语法：
```
FROM <image>
FROM <image>:<tag>
FROM <image>@<digest>
```

## 二、RUN

RUN指令将在当前镜像之上的新层中执行任何命令并提交结果。 生成的已提交镜像将用于Dockerfile中的下一步。

分层的RUN指令和生成提交符合Docker的核心概念，其中提交很便宜，并且可以从镜像历史中的任何点创建容器，就像源代码控制一样

RUN指令的缓存在下一次​​构建期间不会自动失效。像RUN apt-get dist-upgrade -y这样的指令的缓存将在下一次构建期间重用。可以使用--no-cache标志使RUN指令的缓存无效，例如docker build --no-cache。

语法：
```
RUN <command> (shell形式，运行在shell的命令, 在Linux上默认为/bin/sh -c或在Windows上为cmd /S /C)
RUN ["executable", "param1", "param2"] (exec执行程序形式)
```
## 三、CMD
Dockerfile中只能有一条CMD指令。如果列出多个CMD，则只有最后一个CMD才会生效。

CMD的主要目的是为正在执行的容器提供默认命令。这些默认命令可以包含可执行文件，也可以省略可执行文件，在这种情况下，你还必须指定ENTRYPOINT指令。

语法：
```
CMD ["executable","param1","param2"] (exec形式，这是首选形式)
CMD ["param1","param2"] (作为ENTRYPOINT的默认参数)
CMD command param1 param2 (shell形式)
```
## 四、LABEL
给镜像指定各种元数据 Dockerfile的作者详细信息

可以写多个LABEL，但是不推荐，Dockerfile每一条指令都会生成一层镜像，如果LABEL太长可以使用\符号换行，构建镜像会继承基础镜像的LABEL，并且会去掉重复的，但如果值不同，则后面的值会覆盖前面的值

语法：
```
LABEL `<key>`=`<value>` `<key>`=`<value>` `<key>`=`<value>`
```
## 五、 MAINTAINER
Dockerfile的作者详细信息

不限制出现在Dockerfile位置，建议在FROM指令之后,只能指定一个参数

语法：
```
MAINTAINER <name>
```
## 六、EXPOSE
EXPOSE指令通知Docker容器在运行时侦听指定的网络端口。 你可以指定端口是侦听TCP还是UDP，如果未指定协议，则默认为TCP。

EXPOSE指令实际上不发布端口。 它作为构建镜像的人和运行容器的人之间的一种文档，用于计划要发布的端口。 要在运行容器时实际发布端口，请在docker run上使用-p标志发布和映射一个或多个端口，或使用-P标志发布所有公开的端口并将它们映射到高阶(high-order)端口。

语法：
```
EXPOSE <port> [<port>/<protocol>...]
 
EXPOSE 80/tcp
EXPOSE 80/udp
```
无论EXPOSE设置如何，你都可以使用-p标志在运行时覆盖它们。 例如

docker run -p 80:80/tcp -p 80:80/udp ...
## 七、ENV
ENV指令将环境变量`<key>`设置为值`<value>`。 此值将存在于构建阶段中所有后续指令的环境中，并且也可以在许多时候内部替换。

ENV指令有两种形式。 第一种形式ENV `<key>` `<value>`，将单个变量设置为一个值。 第一个空格后面的整个字符串将被视为`<value>` - 包括空格字符。 该值将针对其他环境变量进行解释，因此如果未对其进行转义，则将删除引号字符。

第二种形式ENV `<key>`=`<value>` ...允许一次设置多个变量。 请注意，第二种形式在语法中使用等号(=)，而第一种形式则不然。 与命令行解析一样，引号和反斜杠可用于在值内包含空格。

语法：
```
ENV `<key>` `<value>`
ENV `<key>`=`<value>` ...
```
当从生成的镜像运行容器时，使用ENV设置的环境变量将保持不变。 你可以使用docker inspect查看值，并使用docker run --env `<key>`=`<value>`更改它们。

## 八、ADD
ADD指令从`<src>`复制新文件、目录或远程文件URL，并将它们添加到镜像的文件系统`<dest>`路径中。

可以指定多个`<src>`资源，但如果它们是文件或目录，则它们的路径将被解释为相对于构建上下文的源

可以获取网络资源，网络资源下载的包不会被解压，本地添加的包到容器内会解压，copy不会解压只有拷贝

语法：
```
ADD [--chown=<user>:<group>] `<src>`... `<dest>`
ADD [--chown=<user>:<group>] ["`<src>`",... "`<dest>`"] （这种形式要求包含空格的路径）
```
## 九、COPY
ADD的简化版，能用COPY就不用ADD

COPY指令从`<src>`复制新文件或目录，并将它们添加到容器的文件系统的`<dest>`路径中。

可以指定多个`<src>`资源，但文件和目录的路径将被解释为相对于构建上下文的源。

本地间使用，不可以获取网络资源

语法：
```
COPY [--chown=<user>:<group>] `<src>`... `<dest>`
COPY [--chown=<user>:<group>] ["`<src>`",... "`<dest>`"]（这种形式要求包含空格的路径）
```
## 十、ENIRYPOINT
类似于CMD指令功能，用于给容器指定默认运行程序

和CMD不同的是启动程序不会被docker run 命令指定的参数覆盖，而且，这些命令行参数会被当做参数传递给ENTPYPOINT指定的程序（但是，docker run命令的--entrypoint参数可以覆盖ENTRYPOINT）

docker run命令传入的参数会覆盖CMD指令的内容并且附加到ENTRYPOINT命令最后作为其参数使用

同样Dockerfile中可以存在多个ENTRYPOINT命令，但是只有最后一个会生效

Dockerfile中如果既有CMD又有ENTRYPOINT，并且CMD是一个完整可执行命令，那么谁在最后谁生效

语法：
```
ENTRYPOINT <command>
ENTRYPOINT ["<executable>","<parm1>","<parm2>"]
```
## 十一、USER
USER指令设置用户名（或UID）以及可选的用户组（或GID），以便在运行镜像时以及Dockerfile中跟随它的任何RUN、CMD和ENTRYPOINT指令时使用

语法：
```
USER <user>[:<group>] or
USER <UID>[:<GID>]
```
## 十二、WORKDIR
WORKDIR指令为Dockerfile中的任何RUN、CMD、ENTRYPOINT、COPY和ADD指令设置工作目录。 如果WORKDIR不存在，即使它未在任何后续Dockerfile指令中使用，也将创建它。

在WORKDIR一下的命令都在切换的目录下执行

语法：
```
WORKDIR /path/to/workdir
WORKDIR指令可以解析先前使用ENV设置的环境变量。 你只能使用Dockerfile中显式设置的环境变量。 例如：

ENV DIRPATH /path
WORKDIR $DIRPATH/$DIRNAME
RUN pwd
此Dockerfile中最后一个pwd命令的输出将是/path/$DIRNAME。
```
## 十三、ARG

ARG指令使用--build-arg `<varname>`=`<value>`标志定义一个变量，用户可以使用docker build命令在构建时将该变量传递给构建器。如果用户指定了未在Dockerfile中定义的构建参数，则构建会输出警告。

语法：
```
ARG <name>[=<default value>]
```
## 十四、ONBUILD
## 十五、STOPSIGNAL

## 十六、HEALTHCHECK

## 十七、SHELL


## 示例

创建一个自己的centos
```
[root@localhost dockerfile]# cat mydockerfile
FROM centos
MAINTAINER jijiahui<1939183098@qq.com>

ENV MYPATH /usr/local
WORKDIR $MYPATH

RUN yum -y install vim
RUN yum -y install net-tools

EXPOSE 80

CMD echo $MYPATH
CMD echo "----end----"
CMD /bin/bash


```

# 制作镜像


## 忽略文件

```
# 忽略文件
.dockerignore

tmp
logs


```


```
docker build -f <Dockerfile>  -t images:v1.0  .

docker tag images:v1.0 192.168.142.99/public/python:3.9-alpine3.13

docker push 192.168.142.99/public/python:3.9-alpine3.13
```


# 镜像调试


## 原环境调试
```
../java/jdk/bin/java -jar saasWeb.jar
```

## 镜像调试

```
docker run --rm --name=test -v /opt/rmw/java:/opt/java  -p 3333:8080 images:v1.0

docker run -itd --name=test -v /opt/rmw/java:/opt/java  -p 3333:8080 images:v1.0
```



## 查看容器
```
docker  ps  运行中的
docker  ps -a  所有
```
```
docker rm -f id/name
docker rmi image
```
```
docker logs -f id/name
```
