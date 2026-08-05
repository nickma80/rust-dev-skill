# 领域模型模板

> 用于 /rust-gen model 生成领域模型（聚合/实体/值对象）。领域模型**零框架依赖**（不 import axum/sea-orm）。

## 模板

```rust
// src/features/{module}/model.rs

use crate::features::{module}::error::{Entity}Error;

/// {实体} ID 值对象
#[derive(Debug, Clone, Copy, PartialEq, Eq, Hash)]
pub struct {Entity}Id(pub i64);

impl {Entity}Id {
    pub fn new(v: i64) -> Self {
        debug_assert!(v > 0, "{entity} ID 必须为正数");
        Self(v)
    }
}

/// 值对象：{名称}
#[derive(Debug, Clone, Copy, PartialEq, Eq, Hash)]
pub struct {ValueObject}({inner_type});

impl {ValueObject} {
    pub fn new(v: {inner_type}) -> Result<Self, {Entity}Error> {
        // {校验规则}
        Ok(Self(v))
    }
}

/// {实体}状态（领域枚举）
#[derive(Debug, Clone, Copy, PartialEq, Eq, Hash)]
pub enum {Entity}Status {
    {Variant1},
    {Variant2},
}

/// {聚合/实体}
#[derive(Debug, Clone)]
pub struct {Entity} {
    id: {Entity}Id,
    // {字段}
    status: {Entity}Status,
    // 从属实体（聚合模式）
    // items: Vec<{Entity}Item>,
}

impl {Entity} {
    /// 构造方法（校验业务规则）
    pub fn new(id: {Entity}Id, /* ... */) -> Result<Self, {Entity}Error> {
        // {构造校验}
        Ok(Self { id, /* ... */ })
    }

    /// 命令方法：{说明}
    pub fn {command}(&mut self) -> Result<(), {Entity}Error> {
        // {业务规则}
        Ok(())
    }

    pub fn id(&self) -> {Entity}Id { self.id }
    pub fn status(&self) -> {Entity}Status { self.status }

    /// 从 DB 行重建（仅基础设施调用）
    pub(crate) fn reconstitute(id: {Entity}Id, status: {Entity}Status) -> Self {
        Self { id, status }
    }
}
```

## 聚合模式（含领域事件）

```rust
/// 领域事件
#[derive(Debug, Clone)]
pub enum {Entity}Event {
    {EventName} { {entity}_id: {Entity}Id, /* 数据 */ },
}

pub struct {Entity} {
    // ... 字段
    events: Vec<{Entity}Event>,
}

impl {Entity} {
    pub fn new(/* ... */) -> Result<Self, {Entity}Error> {
        let mut entity = Self { /* ... */, events: Vec::new() };
        entity.events.push({Entity}Event::{EventName} { /* ... */ });
        Ok(entity)
    }

    /// 用例保存后调用
    pub fn take_events(&mut self) -> Vec<{Entity}Event> {
        std::mem::take(&mut self.events)
    }
}
```

## 示例（完整）

```rust
// src/features/order/model.rs
use crate::features::order::error::OrderError;

#[derive(Debug, Clone, Copy, PartialEq, Eq, Hash)]
pub struct OrderId(pub i64);

#[derive(Debug, Clone, Copy, PartialEq, Eq, Hash)]
pub struct Quantity(u32);

impl Quantity {
    pub fn new(v: u32) -> Result<Self, OrderError> {
        if v == 0 {
            return Err(OrderError::InvalidQuantity);
        }
        Ok(Self(v))
    }
}

#[derive(Debug, Clone, Copy, PartialEq, Eq, Hash)]
pub enum OrderStatus {
    Pending,
    Paid,
    Cancelled,
}

pub struct Order {
    id: OrderId,
    customer_id: i64,
    status: OrderStatus,
    events: Vec<OrderEvent>,
}

#[derive(Debug, Clone)]
pub enum OrderEvent {
    OrderPlaced { order_id: OrderId },
    OrderCancelled { order_id: OrderId },
}

impl Order {
    pub fn place(id: OrderId, customer_id: i64) -> Result<Self, OrderError> {
        let mut order = Self {
            id,
            customer_id,
            status: OrderStatus::Pending,
            events: Vec::new(),
        };
        order.events.push(OrderEvent::OrderPlaced { order_id: id });
        Ok(order)
    }

    pub fn cancel(&mut self) -> Result<(), OrderError> {
        match self.status {
            OrderStatus::Pending => {
                self.status = OrderStatus::Cancelled;
                self.events.push(OrderEvent::OrderCancelled { order_id: self.id });
                Ok(())
            }
            _ => Err(OrderError::InvalidStatus),
        }
    }

    pub fn id(&self) -> OrderId { self.id }
    pub fn status(&self) -> OrderStatus { self.status }
    pub fn take_events(&mut self) -> Vec<OrderEvent> {
        std::mem::take(&mut self.events)
    }

    pub(crate) fn reconstitute(id: OrderId, customer_id: i64, status: OrderStatus) -> Self {
        Self { id, customer_id, status, events: Vec::new() }
    }
}
```

## 注意事项

1. **零框架依赖**：禁止 `use sea_orm`、`use axum`、`use serde`（DTO 层负责序列化）
2. **字段私有**：外部通过方法访问，命令方法保证不变量
3. **值对象不可变**：构造时校验，只读访问器
4. **金额用 i64/u64 或 Decimal**，禁止 f64
5. `reconstitute()` 用于从 DB 重建，跳过校验与事件
