---
title: "Retrofit2 使用详解"
date: 2025-04-26T13:35:59+08:00
lastmod: 2025-04-27T08:29:29+08:00
description: "1. 添加 Maven 依赖 在项目的 pom.xml 中，引入 Retrofit 核心库、Gson 转换器，以及可选的 RxJava 适配器和日志拦截器： 2. 定义数据模型（POJO） 假设我们要解析如下 JSON： 对应的 Java 类： --- 3. 定义 API 接口 使用 Retrofit，所有 HTTP 请求都通过接口方法和注解来声明：..."
categories: ["开发"]
tags: []
draft: false
toc: true
legacyId: 247
legacyFeatured: false
legacyTop: false
---
## 1. 添加 Maven 依赖

在项目的 `pom.xml` 中，引入 Retrofit 核心库、Gson 转换器，以及可选的 RxJava 适配器和日志拦截器：  
```xml
<dependencies>
  <!-- Retrofit 核心 -->
  <dependency>
    <groupId>com.squareup.retrofit2</groupId>
    <artifactId>retrofit</artifactId>
    <version>2.9.0</version>
  </dependency>

  <!-- Gson 转换器（JSON ↔ Java 对象） -->
  <dependency>
    <groupId>com.squareup.retrofit2</groupId>
    <artifactId>converter-gson</artifactId>
    <version>2.9.0</version>
  </dependency>

  <!-- 可选：RxJava2 适配器 -->
  <dependency>
    <groupId>com.squareup.retrofit2</groupId>
    <artifactId>adapter-rxjava2</artifactId>
    <version>2.9.0</version>
  </dependency>

  <!-- 可选：OkHttp 日志拦截器 -->
  <dependency>
    <groupId>com.squareup.okhttp3</groupId>
    <artifactId>logging-interceptor</artifactId>
    <version>4.9.0</version>
  </dependency>
</dependencies>
```


## 2. 定义数据模型（POJO）

假设我们要解析如下 JSON：
```json
{
  "id": 123,
  "name": "Retrofit",
  "description": "Type-safe HTTP client"
}
```

对应的 Java 类：
```java
public class Library {
    private int id;
    private String name;
    private String description;

    // Getter & Setter 略
}
```

---

## 3. 定义 API 接口

使用 Retrofit，所有 HTTP 请求都通过接口方法和注解来声明：

```java
import retrofit2.Call;
import retrofit2.http.GET;
import retrofit2.http.Path;
import retrofit2.http.Query;

public interface LibraryService {
  
    // GET /libraries/{id}
    @GET("libraries/{id}")
    Call<Library> getLibraryById(@Path("id") int id);

    // GET /libraries?sort=asc&page=2
    @GET("libraries")
    Call<List<Library>> listLibraries(
        @Query("sort") String sort,
        @Query("page") int page
    );
}
```

常用注解：
- `@GET`, `@POST`, `@PUT`, `@DELETE`：指定 HTTP 方法及路径
- `@Path`：替换 URL 中的占位符
- `@Query`：添加查询参数
- `@Field`、`@FormUrlEncoded`：表单提交
- `@Body`：直接发送 POJO 作为请求体（通常用于 JSON POST）


## 4. 创建 Retrofit 实例

```java
import okhttp3.OkHttpClient;
import okhttp3.logging.HttpLoggingInterceptor;
import retrofit2.Retrofit;
import retrofit2.adapter.rxjava2.RxJava2CallAdapterFactory;
import retrofit2.converter.gson.GsonConverterFactory;

public class RetrofitClient {
    private static final String BASE_URL = "https://api.example.com/";
    private static Retrofit retrofit;

    public static Retrofit getInstance() {
        if (retrofit == null) {
            // 日志拦截器（可选）
            HttpLoggingInterceptor logging = new HttpLoggingInterceptor();
            logging.setLevel(HttpLoggingInterceptor.Level.BODY);

            OkHttpClient client = new OkHttpClient.Builder()
                    .addInterceptor(logging)
                    .build();

            retrofit = new Retrofit.Builder()
                    .baseUrl(BASE_URL)
                    .client(client)                                    // 可选：自定义 OkHttpClient
                    .addConverterFactory(GsonConverterFactory.create())// 必需：转换器
                    .addCallAdapterFactory(RxJava2CallAdapterFactory.create()) // 可选：RxJava 支持
                    .build();
        }
        return retrofit;
    }
}
```



## 5. 同步与异步调用

### 同步调用
```java
LibraryService service = RetrofitClient.getInstance().create(LibraryService.class);
Call<Library> call = service.getLibraryById(123);

try {
    Response<Library> response = call.execute();  // 同步
    if (response.isSuccessful()) {
        Library lib = response.body();
        // 处理 lib
    } else {
        // HTTP 错误处理
    }
} catch (IOException e) {
    // 网络或转换异常
}
```

### 异步调用
```java
call.enqueue(new Callback<Library>() {
    @Override
    public void onResponse(Call<Library> call, Response<Library> response) {
        if (response.isSuccessful()) {
            Library lib = response.body();
            // 更新 UI 等操作（在主线程）
        } else {
            // 请求失败（4xx, 5xx）
        }
    }

    @Override
    public void onFailure(Call<Library> call, Throwable t) {
        // 网络错误或反序列化失败
    }
});
```



## 6. 使用 RxJava（可选）

如果项目中使用 RxJava，可以将接口方法返回类型改为 `Observable<T>` / `Single<T>` 等：

```java
import io.reactivex.Single;
import retrofit2.http.GET;
import retrofit2.http.Path;

public interface LibraryRxService {
    @GET("libraries/{id}")
    Single<Library> getLibraryById(@Path("id") int id);
}
```

调用示例：
```java
LibraryRxService rxService = RetrofitClient.getInstance().create(LibraryRxService.class);
rxService.getLibraryById(123)
    .subscribeOn(Schedulers.io())
    .observeOn(AndroidSchedulers.mainThread())
    .subscribe(
        lib -> { /* 成功 */ },
        throwable -> { /* 错误 */ }
    );
```



## 7. 高级配置

1. **超时设置**  
   ```java
   OkHttpClient client = new OkHttpClient.Builder()
       .connectTimeout(10, TimeUnit.SECONDS)
       .readTimeout(30, TimeUnit.SECONDS)
       .writeTimeout(30, TimeUnit.SECONDS)
       .build();
   ```
2. **全局请求头**  
   ```java
   OkHttpClient client = new OkHttpClient.Builder()
       .addInterceptor(chain -> {
           Request original = chain.request();
           Request request = original.newBuilder()
               .header("Authorization", "Bearer " + token)
               .build();
           return chain.proceed(request);
       })
       .build();
   ```
3. **自定义 Converter**  
   如果需要处理 XML、Protobuf 等，可实现 `Converter.Factory` 并通过 `addConverterFactory()` 注册。


## 8. 完整示例

```java
public class Main {
    public static void main(String[] args) {
        LibraryService service = RetrofitClient.getInstance()
            .create(LibraryService.class);

        service.listLibraries("asc", 1).enqueue(new Callback<List<Library>>() {
            @Override
            public void onResponse(Call<List<Library>> call, Response<List<Library>> resp) {
                if (resp.isSuccessful()) {
                    resp.body().forEach(lib ->
                        System.out.printf("ID=%d, Name=%s%n", lib.getId(), lib.getName()));
                } else {
                    System.err.println("Error: " + resp.code());
                }
            }
            @Override
            public void onFailure(Call<List<Library>> call, Throwable t) {
                t.printStackTrace();
            }
        });
    }
}
```
