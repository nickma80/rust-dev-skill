# 集成测试模板

> 用于 /rust-gen-test 生成完整接口流程的集成测试（真实数据库 + 路由）。

## 目录结构

```
tests/
├── common/
│   └── mod.rs          # 共享测试工具（连接、迁移、清理）
└── api/
    └── order_api_test.rs   # 接口集成测试
```

## 1. 共享测试工具

```rust
// tests/common/mod.rs
use sea_orm::{Database, DatabaseConnection};
use serde::de::DeserializeOwned;
use axum::{body::Body, http::Request, Router};
use tower::ServiceExt; // 提供 oneshot

pub async fn setup_db() -> DatabaseConnection {
    let url = std::env::var("TEST_DATABASE_URL").expect("缺少 TEST_DATABASE_URL");
    // 执行迁移
    Database::connect(&url).await.expect("连接测试库失败")
}

pub async fn setup_router(db: DatabaseConnection) -> Router {
    crate::app::build_router(AppState { db })
}

/// 发送请求并解析统一响应
pub async fn send_request<T: DeserializeOwned>(
    router: Router,
    request: Request<Body>,
) -> (u16, ApiResponse<T>) {
    let response = router.oneshot(request).await.unwrap();
    let status = response.status().as_u16();
    let body = axum::body::to_bytes(response.into_body(), usize::MAX).await.unwrap();
    let api: ApiResponse<T> = serde_json::from_slice(&body).unwrap();
    (status, api)
}
```

## 2. 接口集成测试

```rust
// tests/api/order_api_test.rs
use axum::{
    body::Body,
    http::{Request, StatusCode},
};
use serde_json::json;
use tower::ServiceExt;

use crate::common::*;

#[tokio::test]
async fn create_order_full_flow() {
    let db = setup_db().await;
    let router = setup_router(db.clone()).await;

    // 1. 创建订单
    let (status, resp) = send_request::<serde_json::Value>(
        router.clone(),
        Request::builder()
            .method("POST")
            .uri("/api/v1/orders")
            .header("content-type", "application/json")
            .body(Body::from(json!({
                "order_no": "202607010001",
                "amount": 1000
            }).to_string()))
            .unwrap(),
    ).await;

    assert_eq!(status, StatusCode::OK);
    assert_eq!(resp.code, 0);
    let order_id = resp.data.unwrap()["id"].as_i64().unwrap();

    // 2. 查询详情
    let (status, resp) = send_request::<serde_json::Value>(
        router.clone(),
        Request::builder()
            .method("GET")
            .uri(format!("/api/v1/orders/{order_id}"))
            .body(Body::empty())
            .unwrap(),
    ).await;

    assert_eq!(resp.code, 0);
    assert_eq!(resp.data.unwrap()["order_no"], "202607010001");

    // 3. 验证错误路径：不存在的订单
    let (status, resp) = send_request::<serde_json::Value>(
        router,
        Request::builder()
            .method("GET")
            .uri("/api/v1/orders/999999")
            .body(Body::empty())
            .unwrap(),
    ).await;

    assert_eq!(resp.code, 30001); // 订单不存在
}

#[tokio::test]
async fn create_order_validation_error() {
    let db = setup_db().await;
    let router = setup_router(db).await;

    let (_, resp) = send_request::<serde_json::Value>(
        router,
        Request::builder()
            .method("POST")
            .uri("/api/v1/orders")
            .header("content-type", "application/json")
            .body(Body::from(json!({ "order_no": "" }).to_string()))
            .unwrap(),
    ).await;

    assert_eq!(resp.code, 10000); // 参数错误
}
```

## 3. 数据库准备与隔离

### 方式一：独立测试库（推荐）

```bash
# .env 或 CI 中配置
TEST_DATABASE_URL=mysql://user:pass@localhost:3306/app_test
```

- 测试启动时执行 `sea-orm-cli migrate up`（或迁移器）
- 每个测试用例清理测试数据

### 方式二：事务回滚

```rust
#[tokio::test]
async fn test_with_transaction() {
    let db = setup_db().await;
    let txn = db.begin().await.unwrap();
    // 在事务中执行测试逻辑
    // 测试结束 drop txn → 自动回滚，数据不污染
}
```

## 4. 覆盖要求

- [ ] 每个核心接口的成功路径
- [ ] 参数校验失败路径
- [ ] 业务错误路径（错误码正确）
- [ ] 关键流程全链路（创建 → 查询 → 状态流转 → 删除）

## 注意事项

1. 集成测试使用真实数据库（测试库），迁移先行
2. 每个测试独立数据（事务回滚或清理）
3. 测试库与开发库隔离，禁止在开发库运行
4. CI 中配置数据库服务后再执行测试
