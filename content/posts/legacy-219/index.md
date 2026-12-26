---
title: "RxJava 原理详解"
date: 2025-04-14T20:15:58+08:00
lastmod: 2025-04-24T09:33:10+08:00
description: "1. RxJava 的基本原理 1.1. 响应式编程思想 - 异步数据流 RxJava 通过将数据看作一个流（Stream）来处理，把数据的传递和处理抽象成事件流，每个数据项依次“流动”到订阅者。 - 声明式编程 开发者可以通过运算符（Operators）对数据流进行各种转换、过滤、合并等操作，代码风格更接近声明式、函数式编程，逻辑更加直观。 1.2...."
categories: ["开发"]
tags: []
draft: false
toc: true
legacyId: 219
legacyFeatured: false
legacyTop: false
---
## 1. RxJava 的基本原理

### 1.1. 响应式编程思想

- **异步数据流**
   RxJava 通过将数据看作一个流（Stream）来处理，把数据的传递和处理抽象成事件流，每个数据项依次“流动”到订阅者。
- **声明式编程**
   开发者可以通过运算符（Operators）对数据流进行各种转换、过滤、合并等操作，代码风格更接近声明式、函数式编程，逻辑更加直观。

### 1.2. 观察者模式

- **Observable/Flowable**
   数据生产者（发布者）负责发射一系列数据事件。
  - **Observable**：适合较低的数据量，不支持背压（Backpressure）。
  - **Flowable**：支持背压控制，适合数据量非常大或速率失衡的场景。
- **Observer/Subscriber**
   数据消费者（订阅者）接收数据、错误或完成事件，按照预先定义的逻辑进行处理。
- **事件传递流程**
  1. 当调用 `subscribe()` 时，Observer 与 Observable 建立连接。
  2. Observable 开始发射数据，并依次调用 Observer 的 `onNext()` 方法。
  3. 如遇到错误或数据流结束，会调用 `onError()` 或 `onComplete()`，终止数据传递。

### 1.3. 运算符（Operators）

- 运算符是 RxJava 的精髓所在，它们可以对数据流进行转换、过滤、合并、延迟等操作。常用运算符包括：
  - `map()`: 对数据进行逐项转换。
  - `flatMap()`: 将每个数据项转化为一个 Observable，然后合并所有子 Observable 的数据。
  - `filter()`: 根据条件过滤数据。
  - `reduce()`: 将数据流归约成单一值。
  - `zip()`: 将多个数据流按位置一一配对处理。

### 1.4. 线程调度（Schedulers）

- **Schedulers** 用于指定数据流的产生和消费在不同的线程上执行，从而实现异步处理和并发控制。
  - 例如：`Schedulers.io()` 专为 IO 操作设计，`Schedulers.computation()` 则适用于 CPU 密集型任务，`Schedulers.newThread()` 每次都会创建新线程。

### 1.5. 背压（Backpressure）

- 当数据源产生数据过快，而消费者处理不过来时，会出现“背压”问题。
- RxJava 提供了 **Flowable** 和相关的背压策略（如 `onBackpressureBuffer()`）来协调数据流速，确保消费者不被压垮。

------

## 2. 常见示例代码

下面将给出几个常见示例代码，帮助理解 RxJava 的基本使用和核心概念。

### 示例 1：简单的 Observable 与 Observer

利用 Observable 发射数据，然后 Observer 接收并打印数据：

```java
import io.reactivex.Observable;
import io.reactivex.Observer;
import io.reactivex.disposables.Disposable;

public class SimpleObservableExample {
    public static void main(String[] args) {
        // 创建 Observable，发射三个字符串
        Observable<String> observable = Observable.just("Hello", "RxJava", "World");
        
        // 创建 Observer
        Observer<String> observer = new Observer<String>() {
            @Override
            public void onSubscribe(Disposable d) {
                System.out.println("Subscribed!");
            }

            @Override
            public void onNext(String s) {
                System.out.println("Received: " + s);
            }

            @Override
            public void onError(Throwable e) {
                System.out.println("Error: " + e.getMessage());
            }

            @Override
            public void onComplete() {
                System.out.println("Completed!");
            }
        };

        // 建立订阅关系
        observable.subscribe(observer);
    }
}
```

### 示例 2：使用运算符对数据流进行处理

通过链式调用运算符，实现数据过滤和转换：

```java
import io.reactivex.Observable;

public class OperatorExample {
    public static void main(String[] args) {
        Observable<Integer> observable = Observable.range(1, 10)
            .filter(number -> number % 2 == 0)  // 过滤偶数
            .map(number -> number * number);    // 求平方

        observable.subscribe(
            number -> System.out.println("Received: " + number),  // onNext 回调
            throwable -> System.err.println("Error: " + throwable), // onError 回调
            () -> System.out.println("Completed!")                // onComplete 回调
        );
    }
}
```

### 示例 3：线程调度与异步操作

展示如何利用不同的 Scheduler 来分离数据产生和数据消费的线程：

```java
import io.reactivex.Observable;
import io.reactivex.schedulers.Schedulers;

public class SchedulerExample {
    public static void main(String[] args) throws InterruptedException {
        Observable.just("Task 1", "Task 2", "Task 3")
            .subscribeOn(Schedulers.io())  // 在 IO 线程上产生数据
            .observeOn(Schedulers.computation())  // 在计算线程上处理数据
            .map(task -> {
                System.out.println("Processing " + task + " on thread " + Thread.currentThread().getName());
                return task + " processed";
            })
            .observeOn(Schedulers.single())  // 最终结果在单线程上输出
            .subscribe(result -> System.out.println("Result: " + result + " on thread " + Thread.currentThread().getName()));

        // 主线程等待，确保异步任务执行完毕
        Thread.sleep(3000);
    }
}
```

### 示例 4：Flowable 示例与背压处理

利用 Flowable 处理大量数据，通过请求（request）的方式控制数据处理速率，避免因背压问题导致内存溢出：

```java
import io.reactivex.Flowable;
import io.reactivex.schedulers.Schedulers;
import org.reactivestreams.Subscriber;
import org.reactivestreams.Subscription;

public class FlowableExample {
    public static void main(String[] args) {
        Flowable.range(1, 100)
            .onBackpressureBuffer()  // 使用缓冲区处理背压
            .observeOn(Schedulers.computation())
            .subscribe(new Subscriber<Integer>() {
                Subscription subscription;
                
                @Override
                public void onSubscribe(Subscription s) {
                    this.subscription = s;
                    // 初始请求一个数据
                    s.request(1);
                }

                @Override
                public void onNext(Integer number) {
                    System.out.println("Received: " + number + " on thread " + Thread.currentThread().getName());
                    // 每处理完一个数据再请求下一个
                    subscription.request(1);
                }

                @Override
                public void onError(Throwable t) {
                    t.printStackTrace();
                }

                @Override
                public void onComplete() {
                    System.out.println("Completed!");
                }
            });
        
        // 主线程等待观察结果
        try {
            Thread.sleep(3000);
        } catch (InterruptedException e) {
            e.printStackTrace();
        }
    }
}
```
