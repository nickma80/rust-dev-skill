# 统一响应与错误码详细规范

> 本参考文件是 [rust-common](../SKILL.md) 的深度参考，用于统一 API 响应格式与错误码设计。

## 1. 统一响应结构

```rust
use serde::Serialize;

#[derive(Debug, Serialize)]
pub struct ApiResponse<T> {
    pub code: i32,
    pub message: String,
    #[serde(skip_serializing_if = "Option::is_none")]
    pub data: Option<T>,
}

#[derive(Debug, Serialize)]
pub struct PageResult<T> {
    pub records: Vec<T>,
    pub total: u64,
    pub page_no: u64,
    pub page_size: u64,
    pub pages: u64,
}

impl<T> ApiResponse<T> {
    pub fn success(data: T) -> Self {
        Self { code: 0, message: "成功".into(), data: Some(data) }
    }

    pub fn success_no_data() -> ApiResponse<()> {
        ApiResponse { code: 0, message: "成功".into(), data: None }
    }

    pub fn fail(code: i32, message: impl Into<String>) -> ApiResponse<()> {
        ApiResponse { code, message: message.into(), data: None }
    }
}
```

## 2. 错误码设计

### 分段约定

| 区间 | 含义 | 示例 |
|------|------|------|
| 0 | 成功 | 0 |
| 10000-10999 | 通用参数错误 | 10000 参数不合法 |
| 11000-11999 | 鉴权错误 | 11001 未登录、11002 无权限 |
| 12000-12999 | 系统错误 | 12001 系统繁忙 |
| 20000-29999 | 业务模块错误 | 20001 用户已存在 |
| 30000-39999 | 其他业务模块 | 30001 订单不存在 |

### 推荐实现：错误码枚举 + 业务错误

```rust
// 通用错误码
#[derive(Debug, Clone, Copy)]
pub enum ErrorCode {
    Success = 0,
    ParamError = 10000,
    Unauthorized = 11001,
    Forbidden = 11002,
    SystemError = 12001,
}

impl ErrorCode {
    pub fn code(&self) -> i32 { *self as i32 }
    pub fn message(&self) -> &'static str {
        match self {
            Self::Success => "成功",
            Self::ParamError => "参数不合法",
            Self::Unauthorized => "未登录",
            Self::Forbidden => "无权限",
            Self::SystemError => "系统繁忙",
        }
    }
}

// 业务错误（各领域自行扩展，区间 20000+）
#[derive(Debug, Clone, Copy)]
pub enum BizErrorCode {
    UserExists = 20001,
    OrderNotFound = 30001,
}
```

### 使用方式

```rust
// 领域错误 → 业务错误码映射
impl OrderError {
    pub fn code(&self) -> i32 {
        match self {
            Self::NotFound { .. } => 30001,
            Self::InsufficientStock { .. } => 30002,
            _ => 12001,
        }
    }
}
```

## 3. Axum 中的统一响应

### 方式一：显式返回

```rust
async fn list_orders(State(state): State<AppState>) -> ApiResponse<Vec<OrderResponse>> {
    let orders = state.order_service.list().await;
    match orders {
        Ok(list) => ApiResponse::success(list),
        Err(e) => ApiResponse::fail(e.code(), e.to_string()),
    }
}
```

### 方式二：Handler 返回 `Result<ApiResponse<T>, AppError>`

```rust
type HandlerResult<T> = std::result::Result<ApiResponse<T>, AppError>;

async fn get_order(
    State(state): State<AppState>,
    Path(id): Path<i64>,
) -> HandlerResult<OrderResponse> {
    let order = state.order_service.get_by_id(id).await?;
    Ok(ApiResponse::success(order.into()))
}
```

## 4. JSON 响应示例

### 成功

```json
{
  "code": 0,
  "message": "成功",
  "data": {
    "id": 1,
    "order_no": "202607010001",
    "status": "Pending"
  }
}
```

### 分页

```json
{
  "code": 0,
  "message": "成功",
  "data": {
    "records": [],
    "total": 100,
    "page_no": 1,
    "page_size": 20,
    "pages": 5
  }
}
```

### 失败（业务）

```json
{
  "code": 30001,
  "message": "订单不存在: 123",
  "data": null
}
```

## 5. 校验错误

```rust
// 使用 validator 库做入参校验
use validator::Validate;

#[derive(serde::Deserialize, validator::Validate)]
pub struct OrderCreateRequest {
    #[validate(length(min = 1, message = "订单号不能为空"))]
    pub order_no: String,

    #[validate(range(min = 1, message = "金额必须大于 0"))]
    pub amount: u64,
}

// 校验结果 → 统一错误码
async fn create_order(Json(payload): Json<OrderCreateRequest>) -> HandlerResult<OrderResponse> {
    payload.validate().map_err(|e| AppError::Validation(e.to_string()))?;
    // ...
}
```

## 6. 常见陷阱

| 陷阱 | 正确做法 |
|------|----------|
| 错误码散落硬编码 | 统一从枚举/错误的 `code()` 获取 |
| HTTP 500 表示业务失败 | 业务失败用 200 + 业务码 |
| 错误消息泄露内部细节 | 对外安全消息，细节进日志 |
| 分页字段命名不统一 | 统一 `records/total/page_no/page_size/pages` |
