---
title: "Java 中的时间操作"
date: 2025-04-22T13:31:05+08:00
lastmod: 2025-04-23T15:58:10+08:00
description: "Java 中与时间（日期/时间）相关的类，可以分为两大类： 1. Java 8 之前（java.util） 2. Java 8 及以后（java.time） 1. Java 8 之前的包 java.util.Date 1. 创建 Date 实例 2. 获取/设置时间戳 3. 格式化与解析（与 Date 配合使用） 4. 比较日期先后 建议 ：只用 ge..."
categories: ["开发"]
tags: []
draft: false
toc: true
legacyId: 238
legacyFeatured: false
legacyTop: false
---
Java 中与时间（日期/时间）相关的类，可以分为两大类：  
1. **Java 8 之前（java.util）**  
2. **Java 8 及以后（java.time）**

## 1. Java 8 之前的包

### `java.util.Date`

#### 1. 创建 `Date` 实例

```java
// 默认构造 – 表示当前时间
Date now = new Date();

// 使用毫秒值构造 – 1970-01-01 00:00:00 UTC 开始的偏移量（毫秒）
long millis = System.currentTimeMillis();
Date fromMillis = new Date(millis);
```

#### 2. 获取/设置时间戳

```java
Date d = new Date();
// 获得自 1970-01-01 起的毫秒值
long ts = d.getTime();

// 修改时间戳
d.setTime(ts + 3600_000);  // 后移 1 小时
```

#### 3. 格式化与解析（与 `Date` 配合使用）

```java
import java.text.SimpleDateFormat;

// 创建格式化器（线程不安全，避免在多线程中复用同一个实例）
SimpleDateFormat fmt = new SimpleDateFormat("yyyy-MM-dd HH:mm:ss");

// 格式化 Date → 字符串
String text = fmt.format(now);  
// 例： "2025-04-23 15:20:30"

// 解析 字符串 → Date
Date parsed = fmt.parse("2025-04-23 15:20:30");
```


#### 4. 比较日期先后

```java
Date d1 = new Date();
Date d2 = new Date(d1.getTime() + 5000);  // d1 之后 5 秒

// 方法一：使用 compareTo
int cmp = d1.compareTo(d2);  
// cmp < 0 表示 d1 在 d2 之前

// 方法二：使用 before/after
boolean before = d1.before(d2);  // true
boolean after  = d1.after(d2);   // false

// 方法三：直接比较毫秒
boolean isEarlier = d1.getTime() < d2.getTime();
```

**建议**：只用 `getTime()`/`setTime()`，其它操作都交给 `Calendar`、`SimpleDateFormat` 或 Java 8+ 的 `java.time` API 来做。


### `java.util.Calendar`
- 抽象类，提供按字段（年、月、日、时、分、秒）操作日期的能力。  
- 常用子类：`GregorianCalendar`。

```java
Calendar cal = Calendar.getInstance();
cal.set(Calendar.YEAR, 2025);
cal.set(Calendar.MONTH, Calendar.APRIL);  // 0-based!
cal.set(Calendar.DAY_OF_MONTH, 23);
Date date = cal.getTime();
```

## 2. Java 8 及以后的包

### `java.time`

Java 8 引入全新的 `java.time`（JSR-310），彻底改进了日期/时间 API，设计灵活、线程安全、易用。

| 类                        | 用途                                                         |
|---------------------------|--------------------------------------------------------------|
| `Instant`                 | 时间线上的一个瞬时点，精确到纳秒，常用于时间戳。              |
| `LocalDate`               | 仅表示日期（年-月-日），无时区、无时间。                      |
| `LocalTime`               | 仅表示时间（时:分:秒.纳秒），无日期、无时区。                  |
| `LocalDateTime`           | 同时表示日期和时间，但无时区信息。                            |
| `ZonedDateTime`           | 带时区的日期时间（推荐用于需要时区场景）。                    |
| `OffsetDateTime`          | 带固定时区偏移（如 +08:00）的日期时间。                       |
| `Duration`                | 两个时间点间的秒/纳秒差（多用于时间量，比如“相差 5 小时”）。    |
| `Period`                  | 两个日期间的年/月/日差（多用于日期量，比如“相差 2 年 3 个月”）。|
| `DateTimeFormatter`       | 线程安全的日期时间格式化与解析。                              |
| `ZoneId` / `ZoneOffset`   | 时区标识（如 `Asia/Shanghai`）或固定偏移（如 `+08:00`）。      |
| `Year` / `YearMonth` / `MonthDay` | 表示年、年-月、月-日的组合场景。                   |

### 示例

```java
// 当前瞬时点
Instant inst = Instant.now();

// 仅日期
LocalDate today = LocalDate.now();               // 2025-04-23

// 仅时间
LocalTime time = LocalTime.of(14, 35, 0);         // 14:35:00

// 日期+时间
LocalDateTime ldt = LocalDateTime.now();         // 2025-04-23T14:35:00

// 带时区的日期时间
ZonedDateTime zdt = ZonedDateTime.now(ZoneId.of("Asia/Shanghai"));
// 或
OffsetDateTime odt = OffsetDateTime.now(ZoneOffset.ofHours(8));

// Duration 与 Period
Duration dur = Duration.between(LocalTime.of(9,0), LocalTime.of(17,0)); // 8 小时
Period per = Period.between(LocalDate.of(2023,1,1), LocalDate.of(2025,4,23)); // 2 年 3 月 22 天

// 格式化与解析
DateTimeFormatter fmt = DateTimeFormatter.ofPattern("yyyy/MM/dd HH:mm:ss");
String formatted = ldt.format(fmt);               // "2025/04/23 14:35:00"
LocalDateTime parsed = LocalDateTime.parse("2025/04/23 14:35:00", fmt);
```

## 3. 与旧版 API 互转

- **`Date` 与 `Calendar` 互转**  
  ```java
  // Date → Calendar
  Calendar cal = Calendar.getInstance();
  cal.setTime(now);
  
  // Calendar → Date
  Date backToDate = cal.getTime();
  ```

- **`Date` 与 `java.time` 互转**  
  ```java
  // Date → Instant → LocalDateTime
  Instant inst = now.toInstant();
  LocalDateTime ldt = LocalDateTime.ofInstant(inst, ZoneId.systemDefault());
  
  // LocalDateTime → Instant → Date
  Instant inst2 = ldt.atZone(ZoneId.systemDefault()).toInstant();
  Date fromLdt = Date.from(inst2);
  ```
