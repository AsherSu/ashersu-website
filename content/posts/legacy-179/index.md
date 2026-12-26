---
title: "Mockito单元测试"
date: 2025-01-14T00:02:08+08:00
lastmod: 2025-04-24T11:26:23+08:00
description: "Mockito 是 Java 中广泛使用的 Mock 框架，主要用于单元测试中模拟依赖项的行为，确保测试聚焦于被测试的代码逻辑，而非依赖的外部组件。 一、公共方法 公共方法是单元测试的重点对象。通常，公共方法是对外暴露的接口，直接测试其输入和输出是否符合预期。 示例代码 二、私有方法 私有方法不能直接测试，需要通过调用公共方法间接触发私有方法的逻辑。对..."
categories: ["测试"]
tags: []
draft: false
toc: true
legacyId: 179
legacyFeatured: false
legacyTop: false
---
`Mockito` 是 `Java` 中广泛使用的 `Mock` 框架，主要用于单元测试中模拟依赖项的行为，确保测试聚焦于被测试的代码逻辑，而非依赖的外部组件。


## 一、公共方法

公共方法是单元测试的重点对象。通常，公共方法是对外暴露的接口，直接测试其输入和输出是否符合预期。

### 示例代码
```java
@Test
public void testPublicMethod() {
    // 创建被测试的类
    MyService myService = Mockito.mock(MyService.class);

    // 模拟行为
    Mockito.when(myService.publicMethod(Mockito.anyString())).thenReturn("Mock Result");

    // 调用方法
    String result = myService.publicMethod("Test");

    // 验证行为
    Mockito.verify(myService).publicMethod("Test");
    assertEquals("Mock Result", result);
}
```
## 二、私有方法
私有方法不能直接测试，需要通过调用公共方法间接触发私有方法的逻辑。对于复杂的私有方法逻辑，可以考虑使用 `PowerMock` 进行测试。

示例代码（PowerMockito 示例）
```java
@Test
public void testPrivateMethod() throws Exception {
    // 创建被测试类的实例
    MyService myService = PowerMockito.spy(new MyService());

    // 使用 PowerMockito 模拟私有方法
    PowerMockito.doReturn("Mock Private Result").when(myService, "privateMethod", Mockito.anyString());

    // 测试公共方法
    String result = myService.publicMethod("Test");

    // 验证结果
    assertEquals("Expected Result", result);
}
```
## 三、静态方法
静态方法属于类级别方法，通常使用 `PowerMock` 扩展 `Mockito` 来处理静态方法的 `Mock`。

示例代码
```java
@Test
public void testStaticMethod() {
    PowerMockito.mockStatic(StaticUtil.class);

    // 模拟静态方法
    Mockito.when(StaticUtil.staticMethod(Mockito.anyString())).thenReturn("Mock Static Result");

    // 调用静态方法
    String result = StaticUtil.staticMethod("Test");

    // 验证行为
    PowerMockito.verifyStatic(StaticUtil.class);
    StaticUtil.staticMethod("Test");

    // 验证结果
    assertEquals("Mock Static Result", result);
}
```
## 四、数据库操作
对于数据库操作，可以通过 Mock 数据访问对象（`DAO`）或使用内存数据库（如 `H2`）进行测试。

示例代码
```java
@Test
public void testDatabaseOperation() {
    // 模拟 DAO
    MyDao myDao = Mockito.mock(MyDao.class);

    // 模拟数据库行为
    Mockito.when(myDao.findById(1L)).thenReturn(new Entity(1L, "Mock Entity"));

    // 调用方法
    Entity result = myDao.findById(1L);

    // 验证结果
    assertNotNull(result);
    assertEquals("Mock Entity", result.getName());
}
```
## 五、Bean
在 `Spring` 环境中，可以使用 `@MockBean` 或 `@InjectMocks` 注解来简化对 `Bean` 的模拟。

示例代码
```java
@SpringBootTest
public class MyServiceTest {

    @MockBean
    private MyRepository myRepository;

    @Autowired
    private MyService myService;

    @Test
    public void testService() {
        // 模拟 Repository 方法
        Mockito.when(myRepository.findById(1L)).thenReturn(Optional.of(new Entity(1L, "Mock Entity")));

        // 调用 Service 方法
        String result = myService.getEntityNameById(1L);

        // 验证结果
        assertEquals("Mock Entity", result);
    }
}
```
## 六、异常
在测试异常处理逻辑时，`Mockito` 提供了 `thenThrow` 方法，用于模拟方法抛出异常。

示例代码
```java
@Test
public void testExceptionHandling() {
    MyService myService = Mockito.mock(MyService.class);

    // 模拟方法抛出异常
    Mockito.when(myService.methodThatThrowsException()).thenThrow(new RuntimeException("Mock Exception"));

    // 验证异常
    RuntimeException exception = assertThrows(RuntimeException.class, () -> {
        myService.methodThatThrowsException();
    });

    assertEquals("Mock Exception", exception.getMessage());
}
```
