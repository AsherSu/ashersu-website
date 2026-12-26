---
title: "PostgreSQL 常用命令"
date: 2025-03-28T15:29:14+08:00
lastmod: 2025-04-23T16:03:52+08:00
description: "用户相关操作 一、基础概念 1. 角色（Role） PostgreSQL 中的角色可以包含多个权限属性（如 SUPERUSER 、 CREATEDB 、 CREATEROLE 等），并可决定是否能登录数据库（ LOGIN ）。 2. 用户（User） PostgreSQL 中的“用户”实际上是带有 LOGIN 属性的角色，通常使用 CREATE USE..."
categories: ["开发"]
tags: []
draft: false
toc: true
legacyId: 191
legacyFeatured: false
legacyTop: false
---
## 用户相关操作
### 一、基础概念
**1. 角色（Role）**
PostgreSQL 中的角色可以包含多个权限属性（如 ``SUPERUSER``、``CREATEDB``、``CREATEROLE`` 等），并可决定是否能登录数据库（``LOGIN``）。

**2. 用户（User）**
``PostgreSQL`` 中的“用户”实际上是带有 ``LOGIN`` 属性的角色，通常使用 ``CREATE USER`` 命令创建，底层等价于 ``CREATE ROLE name WITH LOGIN``。

### 二、创建用户/角色
**1. 用户（Role）**

```sql
CREATE USER name [ [ WITH ] option [ ... ] ];
```
**其中 option 可以包含：**

- ``SUPERUSER`` | ``NOSUPERUSER``
是否赋予超级用户权限。超级用户拥有对数据库几乎所有操作的权限，应谨慎使用。

- ``CREATEDB`` | ``NOCREATEDB``
是否允许创建数据库。

- ``CREATEROLE`` | ``NOCREATEROLE``
是否允许创建/管理其他角色。

- ``INHERIT`` | ``NOINHERIT``
是否继承其所在角色组的权限（默认 INHERIT）。

- ``LOGIN`` | ``NOLOGIN``
是否允许登录数据库。CREATE USER 默认带有 LOGIN。

- ``REPLICATION`` | ``NOREPLICATION``
是否允许进行复制（主要用于流复制配置）。

- ``BYPASSRLS`` | ``NOBYPASSRLS``
是否绕过行级安全策略（Row-Level Security）。

- ``CONNECTION LIMIT limit``
限制该角色的同时连接数。

- ``PASSWORD 'password'`` | ``ENCRYPTED`` | ``UNENCRYPTED``
设置登录密码，并指定是否加密存储（从 ``PostgreSQL 14`` 开始，默认使用 ``SCRAM-SHA-256`` 进行加密）。

- ``VALID UNTIL 'timestamp'``
该角色密码的有效期。

**示例：**
```sql
-- 创建一个可登录的普通用户，并设置密码
CREATE USER myuser WITH PASSWORD 'mypassword';

-- 创建一个带超级用户权限的用户
CREATE USER adminuser WITH SUPERUSER PASSWORD 'adminpass';
```
**2. 角色（Role）**
```sql
CREATE ROLE name [ [ WITH ] option [ ... ] ];

```
**大部分参数与 ``CREATE USER`` 相同**
```sql
-- 若需要将此角色视为用户，需要添加 ``LOGIN`` 属性：
CREATE ROLE myrole WITH LOGIN PASSWORD 'rolepass';
-- 若仅需创建一个不能登录的角色（如权限组），则省略 LOGIN：
CREATE ROLE read_only;
```
### 三、修改用户/角色
**1. 用户（User）**
```sql
ALTER USER name [ [ WITH ] option [ ... ] ];
```
**可修改与创建时相同的一些选项，例如密码、权限属性等。**

**常见示例：**

```sql
-- 修改密码
ALTER USER myuser WITH PASSWORD 'newpassword';

-- 设置为超级用户
ALTER USER myuser WITH SUPERUSER;

-- 移除超级用户权限
ALTER USER myuser WITH NOSUPERUSER;

-- 禁止登录
ALTER USER myuser NOLOGIN;

-- 设置密码过期时间
ALTER USER myuser VALID UNTIL '2025-12-31';
```
**2. 角色（Role）**

**与 ALTER USER 类似，只是针对角色层面的语法，常见参数也相同。例如：**
```sql
-- 赋予登陆权限
ALTER ROLE myrole WITH LOGIN;

-- 禁止登录
ALTER ROLE myrole WITH NOLOGIN;

-- 重命名角色名
ALTER ROLE myrole RENAME TO newrole;
```

### 四、删除用户/角色
**1. 用户（``User``）**
```sql
DROP USER name;
```
&emsp;&emsp;**删除用户前，需确保该用户不拥有任何数据库对象，也不在使用中。否则需要先转移对象所有权或删除相应对象。**

**2. 角色（``Role``）**
```sql
DROP ROLE name;
```

&emsp;&emsp;**与 ``DROP USER`` 类似。**

**注意事项：**

&emsp;&emsp;*1. 若角色拥有数据库中的对象（表、序列、函数等），需要先重新分配或删除这些对象。例如：*
```sql
REASSIGN OWNED BY olduser TO newuser;
DROP OWNED BY olduser;
```

&emsp;&emsp;*2. 若角色在使用中或有连接存在，也会导致删除失败，需要先终止连接或等待空闲。*

### 五、角色权限管理
**1、授予/回收权限**
在 ``PostgreSQL`` 中，权限管理包括数据库级、模式（``schema``）级、表级、函数级等多层级。核心命令是：

- ``GRANT``：授予权限或角色成员资格
- ``REVOKE``：回收权限或角色成员资格

**常见示例：**
```sql
-- 授予用户 myuser 对数据库 mydb 的连接权限
GRANT CONNECT ON DATABASE mydb TO myuser;

-- 授予用户 myuser 在某个 schema 下的 usage 权限
GRANT USAGE ON SCHEMA public TO myuser;

-- 授予用户 myuser 对某张表的 SELECT、INSERT 权限
GRANT SELECT, INSERT ON TABLE mytable TO myuser;

-- 回收 myuser 在 mytable 上的 INSERT 权限
REVOKE INSERT ON TABLE mytable FROM myuser;
```


**如果想让一个角色继承另一个角色的权限，可以使用：**

```sql
GRANT role_b TO role_a;
```

这样 ``role_a`` 会成为 ``role_b`` 的成员，并继承 role_b 所拥有的权限（前提是 ``INHERIT`` 属性开启）。

**2、常见权限类型**

``CONNECT``：是否能连接到数据库。

``CREATE``：是否能在指定数据库/模式中创建对象。

``USAGE``：是否能使用 schema（查看 schema 中对象，但不代表能操作对象）。

``SELECT``, ``INSERT``, ``UPDATE``, ``DELETE``：对表/视图进行查询或修改的权限。

``EXECUTE``：对函数或存储过程的执行权限。

### 六、查看用户/角色信息
**在 psql 客户端中，可使用以下元命令查看角色/用户信息：**

```sql
-- 显示所有角色信息（包含登录权限、超级用户等属性）
\du

-- 与 \du 类似，在某些版本中二者相同
\dg

-- 显示更详细的角色信息（包括描述等）
\du+
```

**也可查询系统视图：**
```sql
SELECT * FROM pg_roles;
SELECT * FROM pg_shadow;  -- 仅包含可登录用户的信息
```
## 数据库的相关操作
### 1、创建数据库
```sql
CREATE DATABASE dbname
    [ WITH ]
    [ OWNER = owner_name ]
    [ ENCODING = 'encoding' ]
    [ LC_COLLATE = 'locale' ]
    [ LC_CTYPE = 'locale' ]
    [ TEMPLATE = template ]
    [ TABLESPACE = tablespace ]
    [ CONNECTION LIMIT = max_connections ];
```
参数说明：

- ``OWNER``：指定数据库所有者（必须为已存在的角色）。

- ``ENCODING``：数据库编码方式，如 'UTF8'。

- ``LC_COLLATE`` 和 ``LC_CTYPE``：分别用于排序规则和字符分类，决定字符串比较和大小写规则。

- ``TEMPLATE``：用于创建数据库的模板（通常为 ``template1``）。

- ``CONNECTION LIMIT``：限制该数据库允许的同时连接数，设为 ``-1`` 表示无限制。

**示例：**

```sql
CREATE DATABASE mydb
    WITH OWNER = myuser
         ENCODING = 'UTF8'
         LC_COLLATE = 'en_US.UTF-8'
         LC_CTYPE = 'en_US.UTF-8'
         CONNECTION LIMIT = 50;
```

### 2、删除数据库

```sql
DROP DATABASE dbname;
```
**示例：**
```
DROP DATABASE mydb;
```

### 3、修改数据库
- 设置连接数限制：
```sql
ALTER DATABASE mydb CONNECTION LIMIT 20;
```

- 修改数据库所有者：

```sql
ALTER DATABASE mydb OWNER TO newowner;
```

- 设置数据库的默认配置参数（例如时区、区域设置等）：

```sql
ALTER DATABASE mydb SET timezone TO 'Asia/Shanghai';
```

**说明：**
这些修改通常在数据库空闲时执行，对已有连接的影响可能有限。

### 4、数据库权限管理
数据库对象同样可以授予或回收访问权限。对于数据库级别的权限，主要涉及以下内容：

连接权限（``CONNECT``）
用于控制用户是否可以连接到指定数据库。

**示例：**
```sql
--授予用户连接权限
GRANT CONNECT ON DATABASE mydb TO someuser;

--回收用户的连接权限
REVOKE CONNECT ON DATABASE mydb FROM someuser;
```

此外，还可以对数据库设置 ``TEMPORARY`` 权限，允许用户创建临时表。

### 5、数据库连接与查看
在 ``psql`` 客户端中，还可以使用一些内置命令对数据库进行操作或查看状态：
``` shell
-- 连接数据库
使用 \c 或 \connect
\c mydb

-- 查看所有数据库：
使用 \l 命令（或 \list）
\l

-- 查看当前连接信息：
\conninfo
```
### 6. 其他数据库相关操作
添加注释：
为数据库添加描述信息，有助于文档管理。

COMMENT ON DATABASE mydb IS '这是一个用于存放客户数据的数据库';
维护操作：
虽然很多维护操作（如 VACUUM、REINDEX、ANALYZE）主要是针对表或索引，但也可以在整个数据库层面执行这些命令以维护数据库健康。

VACUUM FULL mydb;
REINDEX DATABASE mydb;
ANALYZE mydb;
备份与恢复：
使用工具（如 pg_dump 和 pg_restore）对数据库进行备份和恢复，这是数据库操作中非常重要的部分，通常在命令行中执行：

备份：

bash
复制
pg_dump -U username -F c -b -v -f mydb.backup mydb
恢复：

bash
复制
pg_restore -U username -d mydb -v mydb.backup

## 数据表的相关操作
