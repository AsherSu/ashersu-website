---
title: "代码注释悖论"
date: 2025-01-19T22:08:31+08:00
lastmod: 2025-04-24T11:19:16+08:00
description: "1、代码的可读性优于注释 注释会产生额外的阅读成本，所有优化代码优于使用注释。 优化前： 优化后： 2、哪些地方需要使用注释 通过代码无法表达的信息都需要通过注释表现出来。 2.1、意图注释 2.2、逻辑分割注释 2.3、用法注释 2.4、警戒注释 2.5、TODO注释 2.6、总结性注释 3、不要为了注释而注释"
categories: ["开发"]
tags: []
draft: false
toc: true
legacyId: 183
legacyFeatured: false
legacyTop: false
---
### 1、代码的可读性优于注释
注释会产生额外的阅读成本，所有优化代码优于使用注释。
优化前：
```java
//check to see if the employee is eligible for full benefits
if((employee.flags & HOURLY_FLAG)&&(employee.age >65)){
}
```
优化后：
```java
if(employee.isEligibleForFullBenefits()){
}
```
### 2、哪些地方需要使用注释
通过代码无法表达的信息都需要通过注释表现出来。
#### 2.1、意图注释
```java
//使用双重检测机制是为了避免重复创建业务线程池，因为在获取锁之后有可能业务线程池已经创建好了
...
```
#### 2.2、逻辑分割注释
```java
public void login(User user){
	//验证用户信息格式
	...

	//验证用户是否注册
	...

	//创建并存储登陆认证token
	...

	//发送消息到MQ做在线统计
	...
}
```
#### 2.3、用法注释
```java
/**
* 使用此配置类时，需要先调用init()初始化配置、用法如下:
* Configuration cfg=new ConfigurationBasedRedis();
* cfg.init();
* String mqAddress = cfg.get("mq.address")
*/
...
```
#### 2.4、警戒注释
```java
//在数据量超过1万时、此函数执行时间大于1秒，数据量大并目对响应时间有要求的场景，慎用此函数
...
```
#### 2.5、TODO注释
```java
//TODO(wangzheng):暂时使用double来存储金额、后续应该统一为BigDecimal
...
```
#### 2.6、总结性注释
```java
/**
* 用来创建和管理Bean的工厂类
* 这个类的功能类似Spring IOC框架、但更加轻量级
* 目前这个类按照如下顺序从不同的数据源创建Bean:
* 用户指定对象->SPI->配置文件->默认对象
*/
...
```
### 3、不要为了注释而注释
