---
name: rust-database
description: SeaORM 数据库建模与迁移（阶段五统一入口）。实体定义、枚举映射、关系建模、连接池、事务、数据库版本迁移（sea-orm-cli）、领域对象与数据库行映射。用于数据库建模、迁移管理、仓储实现、数据访问层开发。
---

# SeaORM 数据库建模与迁移

> **前置条件**：技术方案已确认，表结构已设计（/rust-analyze-design）
> **目标**：将表结构落地为迁移与 SeaORM 实体/关系，并实现仓储/数据访问层
> **产出**：迁移文件、实体代码、枚举代码、仓储实现、连接池配置
> **定位**：本技能是阶段五「SeaORM 建模与迁移」的**统一入口**，建模与迁移一体执行，常规流程**无需单独调用 /rust-migrate**。仅在回滚、状态查询、CI、生产手动执行等特殊场景才单独调用 /rust-migrate。

---

## 执行流程

```
Step 0: 校验任务文档 → Step 1: 配置依赖与连接 → Step 2: 生成并执行迁移（建表）
→ Step 3: 定义实体与枚举 → Step 4: 定义关系 → Step 5: 实现仓储/数据访问
→ Step 6: 配置连接池 → Step 7: 数据库测试
```

---

## Step 0: 校验任务文档

- 确认全流程任务文档存在
- 确认技术方案已确认，表结构与迁移计划明确
- 将“代码开发”阶段标记为进行中

---

## Step 1: 配置依赖与连接

### Cargo.toml 依赖

```toml
[dependencies]
sea-orm = { version = "1", features = ["sqlx-mysql", "runtime-tokio-rustls", "macros", "with-json", "with-chrono"] }
tokio = { version = "1", features = ["full"] }
chrono = { version = "0.4", features = ["serde"] }
serde = { version = "1", features = ["derive"] }
```

### 数据库连接

```rust
use sea_orm::{Database, DatabaseConnection, ConnectOptions};

pub async fn init_db(database_url: &str) -> Result<DatabaseConnection, sea_orm::DbErr> {
    let mut options = ConnectOptions::new(database_url.to_owned());
    options
        .max_connections(10)
        .min_connections(2)
        .connect_timeout(std::time::Duration::from_secs(5))
        .acquire_timeout(std::time::Duration::from_secs(5))
        .idle_timeout(std::time::Duration::from_secs(60))
        .sqlx_logging(true)
        .sqlx_logging_level(log::LevelFilter::Info);
    Database::connect(options).await
}
```

---

## Step 2: 生成并执行迁移（建表）

**迁移是建模的前置动作**：先通过迁移把表结构落地到数据库，再定义实体与之对应。

```bash
# 生成迁移文件（迁移规范与写法遵循 /rust-migrate 技能）
sea-orm-cli migrate generate create_orders_table

# 执行迁移
DATABASE_URL="mysql://user:pass@localhost:3306/app" sea-orm-cli migrate up
```

**要点**：
- 每张表一个迁移文件，包含 `up`（建表/索引）与 `down`（回滚）
- 枚举列在迁移中定义为 `VARCHAR(n)`，值域与领域枚举保持一致
- 通用字段（`created_at`/`updated_at`）随表创建
- 涉及已有表变更（加列、改字段、加枚举值）**必须新增迁移文件**，禁止修改已执行迁移

> 详细迁移操作（建表、加列、索引、数据迁移、回滚）见 [rust-migrate](../rust-migrate/SKILL.md)。

---

## Step 3: 定义实体与枚举

### 3.1 实体定义

```rust
use sea_orm::entity::prelude::*;

#[derive(Clone, Debug, PartialEq, DeriveEntityModel, Eq)]
#[sea_orm(table_name = "orders")]
pub struct Model {
    #[sea_orm(primary_key)]
    pub id: i64,
    pub order_no: String,
    pub customer_id: i64,
    pub status: OrderStatus,
    pub total_amount: i64,
    pub remark: Option<String>,
    pub created_at: DateTimeUtc,
    pub updated_at: DateTimeUtc,
}

#[derive(Copy, Clone, Debug, EnumIter, DeriveRelation)]
pub enum Relation {}

impl ActiveModelBehavior for ActiveModel {}
```

### 3.2 枚举列映射（关键规范）

**数据库状态列必须映射为 Rust 枚举，禁止使用 String。**

```rust
use sea_orm::{EnumIter, DeriveActiveEnum};

#[derive(Debug, Clone, PartialEq, Eq, EnumIter, DeriveActiveEnum)]
#[sea_orm(rs_type = "String", db_type = "String(Some(16))")]
pub enum OrderStatus {
    #[sea_orm(string_value = "pending")]
    Pending,
    #[sea_orm(string_value = "paid")]
    Paid,
    #[sea_orm(string_value = "cancelled")]
    Cancelled,
}

impl OrderStatus {
    /// 状态流转合法性由领域层命令方法保证，此处仅为展示
    pub fn as_str(&self) -> &'static str {
        match self {
            Self::Pending => "pending",
            Self::Paid => "paid",
            Self::Cancelled => "cancelled",
        }
    }
}
```

### 3.3 字段映射约定

| 数据库类型 | Rust 类型 | 说明 |
|------------|-----------|------|
| BIGINT | `i64` / `i64`（自增） | 主键常用 |
| VARCHAR | `String` | |
| TEXT | `String` | |
| DATETIME | `DateTimeUtc` | 统一 UTC |
| DATE | `Date` | chrono |
| DECIMAL | `Decimal`（`with-rust_decimal`） | 金额等精确数值 |
| TINYINT(1) | `bool` | 布尔 |
| JSON | `Json` | `with-json` 特性 |

---

## Step 4: 定义关系

```rust
#[derive(Copy, Clone, Debug, EnumIter, DeriveRelation)]
pub enum Relation {
    #[sea_orm(has_many = "super::order_item::Entity")]
    OrderItems,
    #[sea_orm(belongs_to = "super::customer::Entity", from = "Column::CustomerId", to = "super::customer::Column::Id")]
    Customer,
}
```

### 关联查询

```rust
// 查询订单并预加载行项
let order = Order::find_by_id(id)
    .find_with_related(OrderItem)
    .all(db)
    .await?;

// 通过关联字段查询
let items = OrderItem::find()
    .filter(OrderItem::Column::OrderId.eq(order_id))
    .all(db)
    .await?;
```

### 关系选择

| 关系类型 | 使用场景 | 注解 |
|----------|----------|------|
| 一对多 | 订单 → 行项 | `has_many` + `belongs_to` |
| 多对多 | 用户 ↔ 角色 | 关联表 + 两个一对多 |
| 一对一 | 用户 → 用户资料 | `has_one` |

---

## Step 5: 实现仓储/数据访问

### 5.1 仓储 trait（领域层）与实现分离

```rust
// features/order/repository.rs —— 领域层 trait
#[async_trait::async_trait]
pub trait OrderRepository: Send + Sync {
    async fn find_by_id(&self, id: OrderId) -> Result<Option<Order>, OrderError>;
    async fn save(&self, order: &Order) -> Result<(), OrderError>;
}

// src/infrastructure/persistence/order_repo.rs —— 基础设施层实现
pub struct SeaOrderRepository {
    db: DatabaseConnection,
}

#[async_trait::async_trait]
impl OrderRepository for SeaOrderRepository {
    async fn find_by_id(&self, id: OrderId) -> Result<Option<Order>, OrderError> {
        let entity = OrderEntity::find_by_id(id.0)
            .one(&self.db)
            .await
            .map_err(OrderError::Persistence)?;
        entity.map(order_from_row).transpose()
    }

    async fn save(&self, order: &Order) -> Result<(), OrderError> {
        let row: OrderRow = order.into();
        let active: OrderActiveModel = row.into();
        active.save(&self.db).await.map_err(OrderError::Persistence)?;
        Ok(())
    }
}
```

### 5.2 领域对象 ↔ 数据库行映射

```rust
// DB 行（实体 Model）→ 领域对象
pub fn order_from_row(row: OrderModel) -> Result<Order, OrderError> {
    let id = OrderId::new(row.id);
    let status = match row.status {
        OrderStatusEnum::Pending => OrderStatus::Pending,
        OrderStatusEnum::Paid => OrderStatus::Paid,
        OrderStatusEnum::Cancelled => OrderStatus::Cancelled,
    };
    Ok(Order::reconstitute(
        id,
        CustomerId::new(row.customer_id),
        status,
        // ... 其余字段
    ))
}

// 领域对象 → ActiveModel
impl From<&Order> for OrderActiveModel {
    fn from(order: &Order) -> Self {
        Self {
            order_no: Set(order.order_no().to_string()),
            status: Set(match order.status() {
                OrderStatus::Pending => OrderStatusEnum::Pending,
                _ => OrderStatusEnum::Pending,
            }),
            // ...
        }
    }
}
```

### 5.3 查询模式

```rust
// 条件查询（编译期检查，无 SQL 拼接）
let orders = Order::find()
    .filter(Order::Column::Status.eq(OrderStatus::Pending))
    .order_by_desc(Order::Column::CreatedAt)
    .paginate(db, page_size)
    .fetch_page(page_no)
    .await?;

// 动态条件
let mut query = Order::find();
if let Some(status) = filter.status {
    query = query.filter(Order::Column::Status.eq(status));
}
let total = query.clone().count(db).await?;
let rows = query.paginate(db, size).fetch_page(page).await?;
```

---

## Step 6: 配置连接池

- 连接池大小建议：CPU 核数 × 2，起步 5-10
- 通过 `AppState` 共享 `DatabaseConnection`（`Arc` 已内部处理，直接 Clone）

```rust
#[derive(Clone)]
pub struct AppState {
    pub db: DatabaseConnection,
    // 其他依赖
}

// 路由中提取
async fn list(State(state): State<AppState>) -> ... {
    // state.db
}
```

---

## Step 7: 数据库测试

### 策略

- **单元测试**：领域模型纯逻辑（无数据库）
- **仓储测试**：真实数据库（sqlx 测试库或事务回滚）
- **集成测试**：完整接口 + 数据库

```rust
#[cfg(test)]
mod tests {
    use super::*;

    async fn setup() -> DatabaseConnection {
        // 使用测试数据库连接（如 TEST_DATABASE_URL）
        Database::connect(std::env::var("TEST_DATABASE_URL").unwrap()).await.unwrap()
    }

    #[tokio::test]
    async fn find_by_id_returns_order() {
        let db = setup().await;
        let repo = SeaOrderRepository { db };
        let order = repo.find_by_id(OrderId::new(1)).await.unwrap();
        assert!(order.is_some());
    }
}
```

---

## 深度参考

| 文件 | 使用时机 |
|------|----------|
| [references/transactions.md](references/transactions.md) | 事务、乐观锁、悲观锁（复用 rust-common 规范） |
| rust-common → references/transactions.md | 事务边界与并发控制 |

## 跨引用

| 场景 | 引用 |
|------|------|
| 事务与并发 | rust-common → references/transactions.md |
| 迁移创建与执行 | rust-migrate |
| 领域对象 ↔ DB 映射 | rust-ddd → references/building-blocks.md |
| 实体/仓储代码生成 | rust-gen |
| 错误处理（DbErr 转换） | rust-common → references/errors.md |
