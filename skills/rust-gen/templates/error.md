# 领域错误模板

> 用于 /rust-gen model 生成领域错误类型（thiserror）。领域层错误独立于框架，由接口层映射为 HTTP 响应。

## 模板

```rust
// src/features/{module}/error.rs
use thiserror::Error;

#[derive(Error, Debug)]
pub enum {Entity}Error {
    #[error("{中文错误描述}: {field}")]
    {Variant} { field: {type} },

    #[error("{中文错误描述}")]
    {SimpleVariant},

    #[error("持久化失败: {0}")]
    Persistence(#[from] sea_orm::DbErr),
}

/// 业务错误码映射（供接口层使用）
impl {Entity}Error {
    pub fn code(&self) -> i32 {
        match self {
            Self::{Variant} { .. } => {module}_code,
            Self::{SimpleVariant} => {module}_code,
            Self::Persistence(_) => 12001,
        }
    }
}
```

## 示例

```rust
// src/features/order/error.rs
use thiserror::Error;

#[derive(Error, Debug)]
pub enum OrderError {
    #[error("订单不存在: {order_id}")]
    NotFound { order_id: i64 },

    #[error("库存不足，当前 {stock}，需要 {required}")]
    InsufficientStock { stock: u32, required: u32 },

    #[error("订单状态不允许该操作")]
    InvalidStatus,

    #[error("订单行项不能为空")]
    EmptyItems,

    #[error("金额溢出")]
    Overflow,

    #[error("持久化失败: {0}")]
    Persistence(#[from] sea_orm::DbErr),
}

impl OrderError {
    /// 业务错误码（30000 段：订单模块）
    pub fn code(&self) -> i32 {
        match self {
            Self::NotFound { .. } => 30001,
            Self::InsufficientStock { .. } => 30002,
            Self::InvalidStatus => 30003,
            Self::EmptyItems => 30004,
            Self::Overflow => 30005,
            Self::Persistence(_) => 12001,
        }
    }
}
```

## 错误码分配规范

| 错误段 | 模块 | 示例 |
|--------|------|------|
| 10000-10999 | 通用参数 | 10000 参数不合法 |
| 11000-11999 | 鉴权 | 11001 未登录 |
| 12000-12999 | 系统 | 12001 系统繁忙 |
| 20000-29999 | 模块一业务 | 20001 用户已存在 |
| 30000-39999 | 模块二业务 | 30001 订单不存在 |

## 注意事项

1. 每个变体有清晰的 `#[error]` 中文消息
2. 底层错误用 `#[from]` 自动转换
3. `code()` 方法集中管理错误码，禁止在 handler 中散落硬编码
4. 错误消息小写开头（英文）或直接使用中文
