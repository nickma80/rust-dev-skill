# Rust DDD 构造块（深度参考）

> 本文件是 [rust-ddd](../SKILL.md) 的深度参考，提供聚合、实体、值对象、领域事件、仓储的完整代码示例与设计要点。

## 1. 值对象（Value Object）

### 特征
- 无唯一标识，靠值相等（`PartialEq`）
- 不可变：字段私有，构造时校验
- 零成本：newtype 模式，编译期无开销

### 实现模板

```rust
/// 金额值对象
#[derive(Debug, Clone, Copy, PartialEq, Eq, Hash)]
pub struct Money {
    amount: u64,        // 以最小单位存储，避免浮点误差
    currency: Currency,
}

#[derive(Debug, Clone, Copy, PartialEq, Eq, Hash)]
pub enum Currency { CNY, USD }

impl Money {
    pub fn new(amount: u64, currency: Currency) -> Result<Self, MoneyError> {
        if amount == 0 {
            return Err(MoneyError::Zero);
        }
        Ok(Self { amount, currency })
    }

    pub fn amount(&self) -> u64 { self.amount }
    pub fn currency(&self) -> Currency { self.currency }

    pub fn add(&self, other: &Money) -> Result<Self, MoneyError> {
        if self.currency != other.currency {
            return Err(MoneyError::CurrencyMismatch);
        }
        Ok(Self { amount: self.amount + other.amount, currency: self.currency })
    }
}

/// 简单值对象用 newtype
#[derive(Debug, Clone, Copy, PartialEq, Eq, Hash)]
pub struct Quantity(u32);

impl Quantity {
    pub fn new(v: u32) -> Result<Self, QuantityError> {
        if v == 0 {
            return Err(QuantityError::Zero);
        }
        Ok(Self(v))
    }
}
```

### 要点
- 使用 `u64`/`i64` 而非 `f64` 表示金额（避免精度问题）
- 派生 `Debug, Clone, Copy, PartialEq, Eq, Hash`（如适用）
- 对外只暴露构造器与只读访问器

## 2. 实体（Entity）

### 特征
- 有唯一标识（ID），ID 用值对象表达
- 生命周期内可变，由聚合根管理
- 用 ID 判断相等，而非全部字段

```rust
/// 订单行项（从属实体，由订单聚合管理）
#[derive(Debug, Clone, PartialEq)]
pub struct OrderItem {
    id: OrderItemId,
    product_id: ProductId,
    quantity: Quantity,
    unit_price: Money,
}

impl OrderItem {
    pub fn new(product_id: ProductId, quantity: Quantity, unit_price: Money) -> Result<Self, OrderError> {
        Ok(Self {
            id: OrderItemId::new(),
            product_id,
            quantity,
            unit_price,
        })
    }

    pub fn subtotal(&self) -> Result<Money, OrderError> {
        let amount = self.unit_price.amount()
            .checked_mul(self.quantity.0 as u64)
            .ok_or(OrderError::Overflow)?;
        Money::new(amount, self.unit_price.currency())
    }
}
```

## 3. 聚合（Aggregate）

### 特征
- 聚合根是外部访问的唯一入口
- 内部实体私有，外部不能直接修改
- 不变量由聚合根的命令方法保证
- 命令方法修改状态并收集领域事件

```rust
pub struct Order {
    id: OrderId,
    customer_id: CustomerId,
    status: OrderStatus,
    items: Vec<OrderItem>,
    total: Money,
    events: Vec<OrderEvent>,
}

impl Order {
    /// 工厂方法：构造并产生 OrderPlaced 事件
    pub fn place(customer_id: CustomerId, items: Vec<OrderItem>) -> Result<Self, OrderError> {
        if items.is_empty() {
            return Err(OrderError::EmptyItems);
        }
        let total = items.iter().try_fold(
            Money::new(0, Currency::CNY).unwrap(),
            |acc, item| acc.add(&item.subtotal()?),
        )?;

        let mut order = Self {
            id: OrderId::new(),
            customer_id,
            status: OrderStatus::Pending,
            items,
            total,
            events: Vec::new(),
        };
        order.events.push(OrderEvent::OrderPlaced {
            order_id: order.id,
            customer_id: order.customer_id,
            items: order.items.clone(),
        });
        Ok(order)
    }

    pub fn id(&self) -> OrderId { self.id }
    pub fn status(&self) -> &OrderStatus { &self.status }
    pub fn total(&self) -> Money { self.total }

    /// 命令方法：&mut self 保证单写者
    pub fn add_item(&mut self, item: OrderItem) -> Result<(), OrderError> {
        // 规则：已付款订单不可修改
        if self.status != OrderStatus::Pending {
            return Err(OrderError::CannotModify { status: self.status.clone() });
        }
        self.total = self.total.add(&item.subtotal()?)?;
        self.items.push(item);
        Ok(())
    }

    pub fn cancel(&mut self) -> Result<(), OrderError> {
        match self.status {
            OrderStatus::Pending => {
                self.status = OrderStatus::Cancelled;
                self.events.push(OrderEvent::OrderCancelled { order_id: self.id });
                Ok(())
            }
            ref s => Err(OrderError::InvalidTransition {
                from: s.clone(),
                to: OrderStatus::Cancelled,
            }),
        }
    }

    /// 用例处理器保存后调用，取出并清空事件
    pub fn take_events(&mut self) -> Vec<OrderEvent> {
        std::mem::take(&mut self.events)
    }

    /// 基础设施专用：从 DB 行重建，不校验、不产生事件
    pub(crate) fn reconstitute(
        id: OrderId,
        customer_id: CustomerId,
        status: OrderStatus,
        items: Vec<OrderItem>,
        total: Money,
    ) -> Self {
        Self { id, customer_id, status, items, total, events: Vec::new() }
    }
}
```

### 聚合设计检查
- [ ] 聚合内实体是否只能通过聚合根访问？
- [ ] 跨聚合操作是否都在用例层编排（事务在应用层）？
- [ ] 聚合是否避免超大（一条规则：聚合不宜跨多个不相干业务）？
- [ ] 聚合重建是否使用 `reconstitute()` 绕过校验？

## 4. 领域事件

```rust
#[derive(Debug, Clone)]
pub enum OrderEvent {
    OrderPlaced { order_id: OrderId, customer_id: CustomerId, items: Vec<OrderItem> },
    OrderCancelled { order_id: OrderId },
    OrderPaid { order_id: OrderId, amount: Money },
}
```

### 事件发布模式（用例层）

```rust
// 用例：下单
pub async fn create_order_use_case(
    repo: &dyn OrderRepository,
    publisher: &dyn EventPublisher,
    customer_id: CustomerId,
    items: Vec<OrderItem>,
) -> Result<OrderId, OrderError> {
    let mut order = Order::place(customer_id, items)?;
    let id = order.id();
    repo.save(&order).await?;
    let events = order.take_events();
    publisher.publish(events).await;
    Ok(id)
}
```

### 要点
- 事件先持久化（事务提交后）再发布，避免丢失
- 跨服务/跨上下文事件用 `outbox` 模式保证最终一致性
- 事件携带数据量最小化

## 5. 领域错误

```rust
#[derive(thiserror::Error, Debug)]
pub enum OrderError {
    #[error("订单不存在: {order_id}")]
    NotFound { order_id: OrderId },

    #[error("订单行项不能为空")]
    EmptyItems,

    #[error("订单状态不能从 {from} 流转到 {to}")]
    InvalidTransition { from: OrderStatus, to: OrderStatus },

    #[error("已 {status} 的订单不能修改")]
    CannotModify { status: OrderStatus },

    #[error("金额溢出")]
    Overflow,

    #[error("持久化失败: {0}")]
    Persistence(#[from] sea_orm::DbErr),
}
```

## 6. 常见反模式

| 反模式 | 症状 | 修正 |
|--------|------|------|
| 贫血模型 | 聚合只有 getter/setter，规则在 Service | 把规则移到命令方法 |
| 上帝服务 | Service 500+ 行、10+ 依赖 | 文件即用例，聚合承载逻辑 |
| 泄漏 DB 类型 | 领域模型依赖 sea_orm 类型 | 领域零框架依赖，仓储映射 |
| 过度建模 | 简单 CRUD 也用聚合/事件 | 简单模块跳过 DDD |
| 事件外泄 | 聚合直接调用总线 | 只收集事件，由用例发布 |
| 跳过校验 | 重建聚合直接构造 | 用 `reconstitute()` 明确语义 |
