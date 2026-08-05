# 服务用例测试模板

> 用于 /rust-gen-test 生成用例（service）测试，使用 mockall 模拟仓储依赖。

## 1. 仓储 mock 准备

```rust
// tests/order_service_test.rs 或 features/order/tests.rs
use mockall::mock;
use mockall::predicate::*;

mock! {
    pub OrderRepository {
        async fn find_by_id(&self, id: i64) -> Result<Option<Order>, OrderError>;
        async fn save(&self, order: &Order) -> Result<(), OrderError>;
    }
}
```

> 建议为仓储 trait 添加 `#[automock]` 或提供 mock 模块，避免手工编写 mock!。

### 为仓储 trait 启用 automock

```rust
// repository.rs
#[cfg_attr(test, mockall::automock)]
#[async_trait]
pub trait OrderRepository: Send + Sync {
    async fn find_by_id(&self, id: i64) -> Result<Option<Order>, OrderError>;
    async fn save(&self, order: &Order) -> Result<(), OrderError>;
}
```

## 2. 测试模板

```rust
#[cfg(test)]
mod tests {
    use super::*;
    use crate::features::order::dto::OrderCreateRequest;

    fn mock_repo() -> MockOrderRepository {
        MockOrderRepository::new()
    }

    #[tokio::test]
    async fn create_order_Success() {
        let mut repo = mock_repo();
        repo.expect_save()
            .times(1)
            .returning(|_| Ok(()));

        let result = create_order(&repo, OrderCreateRequest {
            // ...
        }).await;

        assert!(result.is_ok());
    }

    #[tokio::test]
    async fn create_order_EmptyItems_ReturnsError() {
        let mut repo = mock_repo();
        repo.expect_save().never();

        let result = create_order(&repo, OrderCreateRequest {
            // 空行项
        }).await;

        assert!(matches!(result, Err(OrderError::EmptyItems)));
        // 验证 save 未被调用
    }

    #[tokio::test]
    async fn cancel_order_NotFound_ReturnsError() {
        let mut repo = mock_repo();
        repo.expect_find_by_id()
            .times(1)
            .returning(|_| Ok(None));

        let result = cancel_order(&repo, 999).await;
        assert!(matches!(result, Err(OrderError::NotFound { .. })));
    }

    #[tokio::test]
    async fn cancel_order_RepoFails_PropagatesError() {
        let mut repo = mock_repo();
        repo.expect_find_by_id()
            .returning(|_| Err(OrderError::Persistence(sea_orm::DbErr::Custom("db down".into()))));

        let result = cancel_order(&repo, 1).await;
        assert!(result.is_err());
    }
}
```

## 3. Mock 使用要点

| 场景 | 方法 |
|------|------|
| 期望被调用 | `.expect_save().times(1)` |
| 期望不被调用 | `.expect_save().never()` |
| 返回固定值 | `.returning(\|_\| Ok(()))` |
| 按参数匹配 | `.with(eq(1))` |
| 返回错误 | `.returning(\|_\| Err(OrderError::...))` |
| 任意次数 | `.returning(...)`（默认不限） |

## 4. 覆盖要求

- [ ] 每个用例：成功路径 + 失败路径
- [ ] 校验失败时验证仓储未被调用
- [ ] 仓储错误是否正确传播
- [ ] 领域事件是否发布（如 mock publisher）

## 注意事项

1. 异步测试用 `#[tokio::test]`
2. Mock 严格断言调用次数，防止绕过校验
3. 使用 `#[cfg_attr(test, mockall::automock)]` 简化仓储 mock
