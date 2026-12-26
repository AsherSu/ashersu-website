---
title: "DDD 领域设计基础"
date: 2025-04-19T15:39:03+08:00
lastmod: 2025-04-27T11:38:14+08:00
description: "一、DDD 核心理念 | 关键词 | 说明 | | ----------------------------------- | ------------------------------------------------------------ | | 领域（Domain） | 问题空间本身；即你的业务语义世界。 | | 通用语言（Ubiquito..."
categories: ["开发"]
tags: []
draft: false
toc: true
legacyId: 228
legacyFeatured: false
legacyTop: false
---
## 一、DDD 核心理念



| 关键词                              | 说明                                                         |
| ----------------------------------- | ------------------------------------------------------------ |
| **领域（Domain）**                  | 问题空间本身；即你的业务语义世界。                           |
| **通用语言（Ubiquitous Language）** | 业务专家与技术团队共同使用的一套精确定义的词汇，用代码、文档和对话都保持一致。[GeeksforGeeks](https://www.geeksforgeeks.org/domain-driven-design-ddd/) |
| **限界上下文（Bounded Context）**   | 对通用语言适用范围的逻辑边界，不同上下文之间模型可同名异义；通过 *Context Map* 描述相互关系。[GeeksforGeeks](https://www.geeksforgeeks.org/domain-driven-design-ddd/) |
| **实体（Entity）**                  | 具有持久身份且生命周期可变的对象，如 `Customer`。            |
| **值对象（Value Object）**          | 无身份、不可变、通过属性取值相等的对象，如 `Money`。         |
| **聚合（Aggregate）**               | 以一个 **聚合根** 为事务一致性边界的对象簇；所有外部操作必须经由根。[Medium](https://medium.com/ssense-tech/ddd-beyond-the-basics-mastering-aggregate-design-26591e218c8c) |
| **仓储（Repository）**              | 隐藏持久化细节，充当 *Domain Collection*；接口位于领域层，具体实现落在基础设施层。 |
| **工厂（Factory）**                 | 封装复杂创建逻辑，保证聚合在“合法状态”下诞生。               |
| **领域服务 / 应用服务**             | 当业务行为不自然属于某个实体时使用领域服务；应用服务负责编排场景、事务和授权，不承载领域规则。 |
| **领域事件**                        | 记录已发生的不可变事实，支持解耦与最终一致性。               |
| **防腐层（ACL）**                   | 隔绝不同模型之间的相互污染，典型用于旧系统或第三方集成。[GeeksforGeeks](https://www.geeksforgeeks.org/domain-driven-design-ddd/) |

------

## 二、战略设计要点

1. **限界上下文划分**：对齐业务子域（核心/支撑/泛化），小到能独立部署，大到语义一致。
2. **上下文映射**：伙伴关系、共享内核、客户–供应商、开放主机服务等模式组合，有助于团队协同。
3. **演进式建模**：先粗分上下文，再在每个上下文内部用战术模式不断提炼。

------

## 三、分层与架构

```text
┌───────────────────────────────┐
│        Interface / API        │  ← 控制器 / GraphQL / RPC
├───────────────────────────────┤
│      Application Layer        │  ← 用例/事务/授权/跨聚合编排
├───────────────────────────────┤
│        Domain Layer           │  ← 实体/值对象/聚合/领域服务
├───────────────────────────────┤
│   Infrastructure Layer        │  ← ORM/消息/缓存/外部网关
└───────────────────────────────┘
```

在实现上常结合 **六边形(Ports & Adapters)** 或 **洋葱** 架构：Domain 不依赖任何外层代码，方向朝内。

------

## 四、推荐项目目录（示例：Java + Maven 多模块）

```scss
📦sales-order-service
 ├─ 📂order-context               // 限界上下文
 │   ├─ 📂application             // 应用层
 │   ├─ 📂domain
 │   │   ├─ 📂model
 │   │   │   ├─ Order.java
 │   │   │   ├─ OrderItem.java
 │   │   │   └─ Money.java
 │   │   ├─ 📂repository
 │   │   └─ 📂service
 │   ├─ 📂infrastructure          // JPA、Kafka、Redis…
 │   └─ 📂interfaces              // REST / gRPC / CLI
 ├─ 📂shared-kernel               // 跨上下文共享少量模型
 └─ pom.xml
```

> **按上下文/子域归档优于按技术类型分散**，能减少跨模块耦合并天然支持模块化部署。[DEV Community](https://dev.to/stevescruz/domain-driven-design-ddd-file-structure-4pja)[Stack Overflow](https://stackoverflow.com/questions/75805314/what-is-the-better-approach-for-creating-folder-structure-on-a-ddd-project)

------

## 五、关键代码片段（Java）

### 1. 值对象 `Money`

```java
@Embeddable
public record Money(BigDecimal amount, Currency currency) {

    public Money add(Money other) {
        assertSameCurrency(other);
        return new Money(amount.add(other.amount), currency);
    }

    private void assertSameCurrency(Money other) {
        if (!currency.equals(other.currency)) {
            throw new IllegalArgumentException("Currency mismatch");
        }
    }
}
```

### 2. 聚合根 `Order`

```java
@Entity
public class Order {

    @Id @GeneratedValue
    private Long id;

    @Embedded
    private List<OrderItem> items = new ArrayList<>();

    @Enumerated(EnumType.STRING)
    private Status status = Status.DRAFT;

    public void submit() {
        if (items.isEmpty()) throw new IllegalStateException("empty order");
        this.status = Status.SUBMITTED;
        DomainEvents.raise(new OrderSubmitted(id));
    }

    // 省略构造器/Getter
}
```

### 3. 仓储接口 & 应用服务

```java
public interface OrderRepository {
    Optional<Order> findById(Long id);
    Order save(Order order);
}

@Service
@Transactional
public class SubmitOrderService {
    private final OrderRepository repo;

    public void handle(SubmitOrderCommand cmd) {
        Order order = repo.findById(cmd.id())
                          .orElseThrow(() -> new NotFoundException(cmd.id()));
        order.submit();
        repo.save(order);
    }
}
```

------

## 六、TypeScript 轻量示例（NestJS 风格）

```ts
// value-object/Email.ts
export class Email {
  private constructor(readonly value: string) {}
  static of(addr: string) {
    if (!/\S+@\S+\.\S+/.test(addr)) throw new Error('Invalid email');
    return new Email(addr.toLowerCase());
  }
}

// aggregate/User.ts
export class User {
  constructor(private props: { id: UUID; email: Email; active: boolean }) {}
  activate() { this.props.active = true; }
  get email() { return this.props.email; }
}

// repository/UserRepo.ts
export interface UserRepo {
  find(id: UUID): Promise<User | null>;
  save(u: User): Promise<void>;
}
```

------

## 七、落地最佳实践速览

1. **从语义驱动目录**：每个子域/上下文独立 package；技术实现 (ORM/client) 隐至 `infra`。
2. **聚合建模三问**：
   - 是否需要 **一致性边界**？
   - 根实体能否保护不变量？
   - 聚合是否过大导致并发锁或性能瓶颈？[Medium](https://medium.com/ssense-tech/ddd-beyond-the-basics-mastering-aggregate-design-26591e218c8c)
3. **保持纯净领域**：领域模型不得依赖框架/持久化注解（可用 **DTO–Mapper** 适配）。
4. **使用领域事件 + 事务外盒(Outbox)** 处理跨聚合或跨服务一致性。
5. **分支演进**：先以单体模块化（Modular Monolith）开发，稳定后再拆微服务。
6. **学习曲线**：DDD 适合高复杂度核心域，简单 CRUD 系统不必强行套用。
{{< external-image src="https://pic.ashersu.cn/aurora/articles/ea7c47cf790f1a07cc6c69f55fdda0a7.png" alt="image.png" >}}


------

## 进一步阅读 & 参考实现

- Eric Evans《Domain‑Driven Design》与 Vaughn Vernon《Implementing DDD》代码仓库（Java/C# 版本）[GitHub](https://github.com/VaughnVernon/IDDD_Samples?utm_source=chatgpt.com)
- **awesome‑ddd** 开源清单，收集了各语言模板、示例、话题文章等[GitHub](https://github.com/heynickc/awesome-ddd?utm_source=chatgpt.com)
- Medium「Mastering Aggregate Design」系列文章，深入解析聚合边界与一致性[Medium](https://medium.com/ssense-tech/ddd-beyond-the-basics-mastering-aggregate-design-26591e218c8c)
