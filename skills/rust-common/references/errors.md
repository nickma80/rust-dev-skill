# 错误处理详细规范

> 本参考文件是 [rust-common](../SKILL.md) 的深度参考，用于实现错误类型、传播错误、选择 panic 与 Result 时的详细指导。

## 1. 错误分层设计

| 层 | 错误类型 | 说明 |
|----|----------|------|
| 领域层 | `{模块}Error`（thiserror 枚举） | 领域规则失败、状态不合法 |
| 应用/接口层 | `anyhow::Result` 或 `AppError` | 用例编排、上下文链 |
| 基础设施层 | 底层错误（`DbErr`、`io::Error`） | 通过 `#[from]` 转换上抛 |

### 分层原则

- 领域层**不依赖**任何框架（axum/sea-orm/tokio）
- 基础设施层错误必须转换为领域错误或通过 `#[from]` 包装
- 接口层负责把领域错误映射为 HTTP 响应（`IntoResponse`）

## 2. 领域错误（thiserror）

```rust
use thiserror::Error;

#[derive(Error, Debug)]
pub enum OrderError {
    #[error("订单不存在: {order_id}")]
    NotFound { order_id: i64 },

    #[error("库存不足，当前库存 {stock}，需要 {required}")]
    InsufficientStock { stock: u32, required: u32 },

    #[error("订单状态不能从 {from} 流转到 {to}")]
    InvalidTransition { from: OrderStatus, to: OrderStatus },

    #[error("持久化失败: {0}")]
    Persistence(#[from] sea_orm::DbErr),
}
```

### 设计要点

- 一个错误枚举只包含调用方**真正关心**的失败模式
- 使用 `#[from]` 自动生成 `From` 转换
- 使用 `{field}` 在消息中嵌入结构化字段
- 每个变体都有清晰的 `#[error]` 消息，小写开头

## 3. 应用错误（anyhow）

```rust
use anyhow::{Context, Result, bail, ensure};

async fn process_payment(order_id: i64) -> Result<()> {
    let order = repository.find(order_id).await
        .context("查询订单失败")?;

    ensure!(order.status == OrderStatus::Pending, "订单状态不允许支付");

    let result = payment_gateway.charge(&order).await
        .with_context(|| format!("调用支付网关失败, 订单 {}", order_id))?;

    if !result.success {
        bail!("支付被拒绝: {}", result.message);
    }
    Ok(())
}
```

### 使用要点

- 每个跨边界调用添加 `.context()`，说明**业务上**发生了什么
- 不要每行都加 context，只加调用方真正需要的信息
- `ensure!` / `bail!` 用于快速校验与提前返回

## 4. panic vs Result 决策

| 场景 | 选择 | 示例 |
|------|------|------|
| 用户输入非法 | `Result` | 邮箱格式错误 |
| 外部服务不可用 | `Result` | 支付网关超时 |
| 配置缺失 | 启动时 `expect` | `env::var("APP_DB_URL").expect("缺少 APP_DB_URL")` |
| 不变量被破坏 | `panic!` | `debug_assert!`、`unreachable!` |
| 测试断言 | `unwrap()` | 测试中允许 |
| 索引越界但保证不越界 | `expect("msg")` | 与逻辑一致性绑定 |

**判断标准**：调用方能否对失败采取行动（重试、默认值、反馈用户）？能 → `Result`；不能且表示程序逻辑错误 → panic。

## 5. HTTP 错误映射（Axum）

```rust
use axum::{
    response::{IntoResponse, Response},
    http::StatusCode,
    Json,
};

#[derive(serde::Serialize)]
struct ErrorBody {
    code: i32,
    message: String,
}

impl IntoResponse for AppError {
    fn into_response(self) -> Response {
        let (status, code, message) = match self {
            AppError::NotFound(m) => (StatusCode::NOT_FOUND, 40400, m),
            AppError::Validation(m) => (StatusCode::BAD_REQUEST, 40000, m),
            AppError::Domain(e) => (StatusCode::OK, e.code(), e.to_string()),
            AppError::Internal(e) => {
                tracing::error!(?e, "内部错误");
                (StatusCode::INTERNAL_SERVER_ERROR, 50000, "系统繁忙".into())
            }
        };
        (status, Json(ErrorBody { code, message })).into_response()
    }
}
```

### 映射原则

- 领域错误 → HTTP 200 + 业务错误码（业务失败不是 HTTP 错误）
- 参数错误 → 400
- 未登录/无权限 → 401/403
- 未找到 → 404
- 系统异常 → 500（对外隐藏细节，完整上下文进日志）

## 6. 常见陷阱

| 陷阱 | 正确做法 |
|------|----------|
| `unwrap()` 到处飞 | 用 `?` + `anyhow`，测试和启动期配置除外 |
| 错误枚举 15+ 变体 | 按调用方关心的失败模式收敛 |
| `Box<dyn Error>` 返回 | 库用 `thiserror`，应用用 `anyhow` |
| 每行都 `.context()` | 只在跨边界调用处添加 |
| 库代码 panic | 返回 `Result` |
| 错误消息大写开头 | 统一小写开头 |
