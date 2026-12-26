---
title: "PostgreSQL 命令行工具使用"
date: 2025-03-28T18:23:57+08:00
lastmod: 2025-04-23T16:05:44+08:00
description: "PostgreSQL 工具参数详解 1. psql 工具参数详解 - -h, --host=主机名 指定要连接的数据库服务器的主机名或 IP 地址。 例如： psql -h 192.168.1.100 ... - -p, --port=端口号 指定数据库服务器监听的端口（默认是 5432）。 例如： psql -p 5433 ... - -U, --u..."
categories: ["开发"]
tags: []
draft: false
toc: true
legacyId: 192
legacyFeatured: false
legacyTop: false
---
# PostgreSQL 工具参数详解

## 1. psql 工具参数详解

- **-h, --host=主机名**  
  指定要连接的数据库服务器的主机名或 IP 地址。  
  例如：`psql -h 192.168.1.100 ...`

- **-p, --port=端口号**  
  指定数据库服务器监听的端口（默认是 5432）。  
  例如：`psql -p 5433 ...`

- **-U, --username=用户名**  
  指定连接数据库时使用的用户名。  
  例如：`psql -U postgres ...`

- **-d, --dbname=数据库名**  
  指定要连接的数据库名称。  
  例如：`psql -d mydb ...`

- **-W, --password**  
  强制在连接前提示输入密码。  
  例如：`psql -W -U myuser ...`

- **-f, --file=文件名**  
  指定一个 SQL 脚本文件，psql 会依次执行该文件中的所有命令，然后退出。  
  例如：`psql -U postgres -d mydb -f script.sql`

- **-c, --command=命令**  
  执行指定的单条 SQL 命令后退出，不进入交互模式。  
  例如：`psql -U postgres -d mydb -c "SELECT * FROM table_name;"`

- **-v, --set=变量=值**  
  定义或覆盖 psql 内部变量，可用于脚本中。  
  例如：`psql -v ON_ERROR_STOP=1 -U postgres -d mydb`

- **-E, --echo-hidden**  
  显示 psql 执行时所生成的实际 SQL 语句（例如视图的查询定义），有助于调试。

- **-q, --quiet**  
  静默模式，关闭大部分输出信息，适用于脚本化调用。

- **-o, --output=文件名**  
  将查询输出重定向到指定文件，而非标准输出。  
  例如：`psql -U postgres -d mydb -c "SELECT * FROM t;" -o output.txt`

- **--set=变量=值**  
  与 -v 参数类似，用于设置变量（psql 内部使用）。

- **--help**  
  显示 psql 的帮助信息，列出所有参数及简短说明。


## 2. pg_dump 工具参数详解

pg_dump 用于备份数据库，可以导出为纯文本 SQL 脚本、压缩的自定义格式或 tar 格式。

- **-h, --host=主机名**  
  指定数据库服务器的主机地址。

- **-p, --port=端口号**  
  指定连接的端口号。

- **-U, --username=用户名**  
  指定连接数据库的用户名。

- **-d, --dbname=数据库名**  
  要备份的目标数据库名称。

- **-F, --format=格式**  
  指定输出格式。  
  - `p`：纯文本 SQL 脚本（默认）。  
  - `c`：自定义格式（压缩格式，可供 pg_restore 使用）。  
  - `t`：tar 格式。

- **-f, --file=文件名**  
  指定备份输出文件的路径。

- **-v, --verbose**  
  输出详细信息，有助于了解备份进程。

- **--schema=模式名称**  
  仅备份指定模式的数据和结构。

- **--table=表名**  
  仅备份指定表的数据和结构，可以使用多次来指定多个表。

**示例：**
```sql
导出为纯文本 SQL 脚本
pg_dump -U postgres -d mydb -F p -f mydb_dump.sql

导出为自定义格式
pg_dump -U postgres -d mydb -F c -f mydb_dump.backup
```



## 3. pg_restore 工具参数详解

pg_restore 用于还原由 pg_dump 生成的非纯文本格式的备份文件（例如自定义格式或 tar 格式）。

- **-d, --dbname=数据库名**  
  指定将备份还原到哪个数据库中。注意，pg_restore 将直接连接到该数据库。

- **-U, --username=用户名**  
  指定连接数据库的用户名。

- **-h, --host=主机名**  
  指定数据库服务器的地址。

- **-p, --port=端口号**  
  指定连接的端口号。

- **-f, --file=文件名**  
  指定将还原过程中的输出写入文件（用于调试或生成 SQL 脚本），注意不能与 -d 同时使用。  
  如果目标是生成 SQL 脚本而不是直接还原数据库，则使用 -f 而不指定 -d。

- **-v, --verbose**  
  输出详细的还原过程信息。

- **-c, --clean**  
  在还原之前先删除数据库中已经存在的相应对象。

- **-C, --create**  
  生成创建数据库的命令，在还原过程中自动创建数据库（适用于还原到新数据库环境）。

**示例：**
```sql
-- 直接将自定义格式备份还原到目标数据库中
pg_restore -U postgres -d mydb -v mydb_dump.backup

-- 生成 SQL 脚本（不直接还原）
pg_restore -U postgres -f mydb_dump.sql -v mydb_dump.backup
```
