# Handler 模板

> 用于 /rust-gen handler 生成 Axum 接口层。Handler 保持薄，负责参数提取、校验、DTO 转换。

## 模板

```rust
// src/features/{module}/handler.rs
use axum::{
    extract::{State, Path, Query},
    Json,
};
use validator::Validate;

use crate::shared::app_state::AppState;
use crate::shared::response::{ApiResponse, PageResult};
use crate::shared::error::AppError;
use crate::features::{module}::dto::*;
use crate::features::{module}::service::{create_{entity}, list_{entity}s};

/// 创建{中文实体}
pub async fn create_{entity}(
    State(state): State<AppState>,
    Json(payload): Json<{Entity}CreateRequest>,
) -> Result<ApiResponse<{Entity}Response>, AppError> {
    payload.validate()?;
    let entity = create_{entity}(state.{module}_repo.as_ref(), payload).await?;
    Ok(ApiResponse::success(entity.into()))
}

/// 查询{中文实体}详情
pub async fn get_{entity}(
    State(state): State<AppState>,
    Path(id): Path<i64>,
) -> Result<ApiResponse<{Entity}Response>, AppError> {
    let entity = get_{entity}_by_id(state.{module}_repo.as_ref(), id).await?;
    Ok(ApiResponse::success(entity.into()))
}

/// 分页查询{中文实体}
pub async fn list_{entity}s(
    State(state): State<AppState>,
    Query(params): Query<{Entity}QueryRequest>,
) -> Result<ApiResponse<PageResult<{Entity}Response>>, AppError> {
    params.validate()?;
    let (items, total) = list_{entity}s(state.{module}_repo.as_ref(), &params).await?;
    let page = PageResult::new(
        items.into_iter().map(Into::into).collect(),
        total,
        params.page_no,
        params.page_size,
    );
    Ok(ApiResponse::success(page))
}
```

## 路由注册

```rust
// src/features/{module}/router.rs
use axum::{routing::{get, post, put, delete}, Router};

use crate::shared::app_state::AppState;
use super::handler::*;

pub fn router() -> Router<AppState> {
    Router::new()
        .route("/{module}", get(list_{entity}s).post(create_{entity}))
        .route("/{module}/{{id}}", get(get_{entity}).put(update_{entity}).delete(delete_{entity}))
        .route("/{module}/{{id}}/cancel", post(cancel_{entity}))
}
```

## 状态操作 Handler（带状态校验）

```rust
/// 取消订单
pub async fn cancel_order(
    State(state): State<AppState>,
    Path(id): Path<i64>,
) -> Result<ApiResponse<()>, AppError> {
    cancel_order_use_case(state.order_repo.as_ref(), id).await?;
    Ok(ApiResponse::success_no_data())
}
```

## 自检清单

- [ ] Handler 无业务逻辑（只做提取/校验/转换）
- [ ] 入参使用 DTO + validator 校验
- [ ] 响应统一 ApiResponse 包装
- [ ] 领域错误通过 AppError 转换（IntoResponse）
- [ ] 路由路径符合 RESTful 规范
