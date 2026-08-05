# 仓储模板

> 用于 /rust-gen repo 生成仓储 trait（领域层）与 SeaORM 实现（基础设施层）。

## 1. 仓储 trait（领域层）

```rust
// src/features/{module}/repository.rs
use async_trait::async_trait;
use crate::features::{module}::model::{Entity};
use crate::features::{module}::error::{Entity}Error;

#[async_trait]
pub trait {Entity}Repository: Send + Sync {
    /// 按 ID 查询
    async fn find_by_id(&self, id: i64) -> Result<Option<{Entity}>, {Entity}Error>;
    /// 保存（新建/更新）
    async fn save(&self, entity: &{Entity}) -> Result<(), {Entity}Error>;
    /// 删除
    async fn delete(&self, id: i64) -> Result<(), {Entity}Error>;
}
```

## 2. SeaORM 实现（基础设施层）

```rust
// src/infrastructure/persistence/{module}_repo.rs
use async_trait::async_trait;
use sea_orm::{DatabaseConnection, EntityTrait, Set, QueryFilter, ColumnTrait};

use crate::features::{module}::repository::{Entity}Repository;
use crate::features::{module}::model::{Entity};
use crate::features::{module}::error::{Entity}Error;
use crate::features::{module}::entity::Entity as {Entity}Entity;
use crate::features::{module}::entity::Model as {Entity}Row;

pub struct Sea{Entity}Repository {
    db: DatabaseConnection,
}

impl Sea{Entity}Repository {
    pub fn new(db: DatabaseConnection) -> Self {
        Self { db }
    }
}

#[async_trait]
impl {Entity}Repository for Sea{Entity}Repository {
    async fn find_by_id(&self, id: i64) -> Result<Option<{Entity}>, {Entity}Error> {
        let row = {Entity}Entity::find_by_id(id)
            .one(&self.db)
            .await
            .map_err({Entity}Error::Persistence)?;
        row.map(row_to_domain).transpose()
    }

    async fn save(&self, entity: &{Entity}) -> Result<(), {Entity}Error> {
        let active: {Entity}ActiveModel = entity.into();
        active.save(&self.db).await.map_err({Entity}Error::Persistence)?;
        Ok(())
    }

    async fn delete(&self, id: i64) -> Result<(), {Entity}Error> {
        {Entity}Entity::delete_by_id(id)
            .exec(&self.db)
            .await
            .map_err({Entity}Error::Persistence)?;
        Ok(())
    }
}

/// DB 行 → 领域对象
fn row_to_domain(row: {Entity}Row) -> Result<{Entity}, {Entity}Error> {
    {Entity}::reconstitute(
        row.id,
        // ... 其他字段映射
    )
}

/// 领域对象 → ActiveModel
impl From<&{Entity}> for {Entity}ActiveModel {
    fn from(entity: &{Entity}) -> Self {
        Self {
            // id: Set(entity.id()),
            // field: Set(...),
            ..Default::default()
        }
    }
}
```

## 3. 动态查询模板（列表）

```rust
// 仓储 trait 增加
async fn find_page(
    &self,
    page: u64,
    size: u64,
    filter: &{Entity}QueryFilter,
) -> Result<(Vec<{Entity}>, u64), {Entity}Error>;

// 实现
async fn find_page(
    &self,
    page: u64,
    size: u64,
    filter: &{Entity}QueryFilter,
) -> Result<(Vec<{Entity}>, u64), {Entity}Error> {
    let mut query = {Entity}Entity::find();

    if let Some(status) = filter.status {
        query = query.filter({Entity}Entity::Column::Status.eq(status));
    }
    if let Some(keyword) = &filter.keyword {
        query = query.filter({Entity}Entity::Column::Name.like(format!("%{keyword}%")));
    }

    let total = query.clone().count(&self.db).await.map_err({Entity}Error::Persistence)?;
    let rows = query
        .order_by_desc({Entity}Entity::Column::CreatedAt)
        .paginate(&self.db, size)
        .fetch_page(page)
        .await
        .map_err({Entity}Error::Persistence)?;

    let items = rows.into_iter().map(row_to_domain).collect::<Result<Vec<_>, _>>()?;
    Ok((items, total))
}
```

## 注意事项

1. **trait 在领域层，实现在基础设施层**（依赖倒置）
2. trait 方法名使用领域语言（`find_by_id`、`save`），不用 ORM 术语
3. 分页使用 `paginate(...).fetch_page(...)`
4. 领域对象 ↔ DB 行映射集中在本文件
5. 复杂查询（多表 JOIN）可直接写条件查询，避免 N+1
