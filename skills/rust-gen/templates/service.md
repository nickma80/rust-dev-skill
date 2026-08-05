# 用例模板

> 用于 /rust-gen service 生成用例函数（文件即用例，替代上帝服务）。用例是应用层编排，不含业务规则。

## 模板

```rust
// src/features/{module}/service/{action}_{entity}.rs
use crate::features::{module}::repository::{Entity}Repository;
use crate::features::{module}::model::{Entity};
use crate::features::{module}::error::{Entity}Error;
use crate::features::{module}::dto::{Entity}CreateRequest;

/// 用例：{中文描述}
/// - 校验输入（委托给聚合/值对象构造）
/// - 调用仓储持久化
/// - 保存后发布领域事件
pub async fn {action}_{entity}(
    repo: &dyn {Entity}Repository,
    request: {Entity}CreateRequest,
) -> Result<{Entity}, {Entity}Error> {
    // 1. 领域对象构造（业务规则由构造器保证）
    let entity = {Entity}::new(
        request.id,
        // ...
    )?;

    // 2. 持久化
    repo.save(&entity).await?;

    // 3. 发布领域事件（如聚合收集了事件）
    // let events = entity.take_events();
    // publisher.publish(events).await;

    Ok(entity)
}
```

## 事务用例模板（跨表）

```rust
// 需要事务的用例：事务回调在应用层，领域逻辑保持纯净
use sea_orm::{DatabaseTransaction, TransactionTrait};

pub async fn {action}_{entity}(
    db: &DatabaseConnection,
    request: {Entity}CreateRequest,
) -> Result<{Entity}, {Entity}Error> {
    // 领域校验在事务外
    let entity = {Entity}::new(request.id)?;

    // 事务内持久化多个聚合
    db.transaction(|txn| {
        Box::pin(async move {
            order_repo::save(txn, &entity).await?;
            inventory_repo::decrease(txn, &entity.line_items).await?;
            Ok(())
        })
    })
    .await
    .map_err({Entity}Error::Persistence)?;

    Ok(entity)
}
```

## 命名规范

| 用例类型 | 命名 | 示例 |
|----------|------|------|
| 创建 | `create_{entity}` | `create_order` |
| 更新 | `update_{entity}` | `update_order` |
| 删除 | `delete_{entity}` | `delete_order` |
| 查询 | `get_{entity}_by_id` / `list_{entity}s` | `get_order_by_id` |
| 状态操作 | `{action}_{entity}` | `cancel_order`、`pay_order` |

## 注意事项

1. **用例层只做编排**：校验 → 领域调用 → 持久化 → 事件发布
2. 业务规则在聚合命令方法/值对象构造器中，不在用例中
3. 事务边界在用例层（跨聚合），聚合内部修改单事务
4. 每个用例一个文件，只依赖需要的 2-3 个依赖
5. 用例返回领域对象，由 Handler 层转换为 DTO
