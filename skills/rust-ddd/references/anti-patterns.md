# DDD 反模式检查（深度参考）

> 本文件是 [rust-ddd](../SKILL.md) 的深度参考，用于审查领域模型代码，识别常见设计错误。

## 1. 贫血模型（Anemic Domain Model）

**症状**：聚合/实体只有字段与 getter/setter，业务规则全部放在 Service 中。

```rust
// ✗ 贫血模型
pub struct Order {
    pub id: i64,
    pub status: String,       // String 而非枚举
    pub items: Vec<OrderItem>,
}
// Service 中到处 match order.status.as_str() 判断流转

// ✓ 富模型
pub struct Order { id: OrderId, status: OrderStatus, items: Vec<OrderItem> }
impl Order {
    pub fn cancel(&mut self) -> Result<(), OrderError> { /* 规则内聚 */ }
}
```

**修正**：将业务规则迁移到聚合命令方法；Service 只做编排。

## 2. 上帝服务（God Service）

**症状**：Service 500+ 行、注入 10+ 依赖、承载多个用例。

**修正**：文件即用例（file-per-use-case），每个用例只依赖需要的 2-3 个依赖。

## 3. 泄漏 DB 类型

**症状**：领域模型 `use sea_orm::...`，实体字段直接使用 ORM 类型，仓储概念缺失。

```rust
// ✗ 泄漏
pub struct Order {
    pub id: i64,
    pub model: OrderEntity,  // sea_orm 实体直接进入领域层
}

// ✓ 隔离
pub struct Order { id: OrderId, /* 纯领域类型 */ }
// 基础设施层负责 Order ↔ 数据库行 映射
```

**修正**：领域层零框架依赖；仓储在基础设施层映射 DB 行与领域对象。

## 4. 过度建模（Over-engineering）

**症状**：简单 CRUD（无状态流转、无跨实体不变量）也使用聚合、领域事件、多层抽象。

**判断**：需求为「一个实体 + 增删改查 + 列表」时，直接用普通实体 + 仓储 + 用例，跳过聚合与事件。

**修正**：DDD 只在领域丰富时使用，否则增加成本。

## 5. 事件外泄与事件滥用

**症状**：聚合直接调用事件总线发布；或对同一聚合的同步修改也发事件。

```rust
// ✗ 聚合直接发布
impl Order {
    pub fn cancel(&mut self) {
        self.status = Cancelled;
        bus.publish(OrderCancelled { ... });  // 聚合感知基础设施
    }
}

// ✓ 聚合只收集
impl Order {
    pub fn cancel(&mut self) -> Result<(), OrderError> {
        // ... 修改状态
        self.events.push(OrderEvent::OrderCancelled { ... });
        Ok(())
    }
}
```

**修正**：聚合只收集事件，用例在持久化后调用 `take_events()` 发布。

## 6. 跨聚合事务误用

**症状**：把多个聚合放进同一个大事务，或在聚合内部操作其他聚合。

**修正**：
- 聚合内部修改 = 单一事务
- 跨聚合用例 = 应用层事务编排 + 领域事件补偿
- 尽量避免跨上下文强一致事务，用最终一致性

## 7. 值对象可变

**症状**：值对象暴露 `pub` 字段或提供 `&mut` 访问，允许调用方修改。

```rust
// ✗ 可变值对象
pub struct Money { pub amount: u64, pub currency: Currency }

// ✓ 不可变
pub struct Money { amount: u64, currency: Currency }
impl Money { pub fn amount(&self) -> u64 { self.amount } }
```

**修正**：值对象字段私有 + 只读访问器 + 不可变操作返回新实例。

## 8. 使用状态枚举的字符串替代

**症状**：`status: String` + 到处字符串比较，编译器无法保证穷尽性。

```rust
// ✗ String 状态
if order.status == "PAID" { ... }   // 拼写错误无法发现

// ✓ 枚举状态
match order.status {
    OrderStatus::Paid => { ... }
    // 编译器强制处理所有分支
}
```

**修正**：状态用枚举 + `sea_orm::Enum`（见 rust-database），非法状态无法表示。

---

## 审查流程

1. 检查领域层是否零框架依赖（grep `use sea_orm` / `use axum`）
2. 检查聚合字段是否私有，业务规则是否在命令方法
3. 检查 Service 是否有 500+ 行 / 多个用例职责
4. 检查是否有跨聚合直接引用内部实体
5. 检查值对象是否不可变
6. 检查状态流转是否用枚举
