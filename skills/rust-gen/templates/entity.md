# SeaORM 实体模板

> 用于 /rust-gen entity 生成 SeaORM 实体代码。表结构见技术方案，迁移文件见 rust-migrate。

## 模板

```rust
use sea_orm::entity::prelude::*;

#[derive(Clone, Debug, PartialEq, DeriveEntityModel, Eq)]
#[sea_orm(table_name = "{table_name}")]
pub struct Model {
    #[sea_orm(primary_key)]
    pub id: i64,
    // {字段名}: {字段说明}
    pub {field}: {rust_type},
    // 可空字段
    pub {optional_field}: Option<{rust_type}>,
    pub created_at: DateTimeUtc,
    pub updated_at: DateTimeUtc,
}

#[derive(Copy, Clone, Debug, EnumIter, DeriveRelation)]
pub enum Relation {
    // 示例：一对多关系
    // #[sea_orm(has_many = "super::order_item::Entity")]
    // OrderItems,
}

impl ActiveModelBehavior for ActiveModel {}
```

## 字段类型映射

| 数据库类型 | Rust 类型 | 说明 |
|------------|-----------|------|
| BIGINT | `i64` | 主键/长整型 |
| VARCHAR(n) | `String` | 字符串 |
| TEXT | `String` | 长文本 |
| DATETIME | `DateTimeUtc` | UTC 时间（需 `with-chrono`） |
| DATE | `Date` | 日期 |
| DECIMAL(p,s) | `Decimal` | 金额等（需 `with-rust_decimal`） |
| TINYINT(1) | `bool` | 布尔 |
| JSON | `Json` | 需 `with-json` |
| 枚举列 | `{Entity}Status` | 见枚举模板 |

## 关系模板

```rust
#[derive(Copy, Clone, Debug, EnumIter, DeriveRelation)]
pub enum Relation {
    // 一对多：Order → OrderItem
    #[sea_orm(has_many = "super::order_item::Entity")]
    OrderItems,

    // 多对一：Order → Customer
    #[sea_orm(
        belongs_to = "super::customer::Entity",
        from = "Column::CustomerId",
        to = "super::customer::Column::Id"
    )]
    Customer,
}
```

## 示例（完整）

```rust
use sea_orm::entity::prelude::*;
use crate::enums::OrderStatus;

#[derive(Clone, Debug, PartialEq, DeriveEntityModel, Eq)]
#[sea_orm(table_name = "orders")]
pub struct Model {
    #[sea_orm(primary_key)]
    pub id: i64,
    /// 订单号
    pub order_no: String,
    /// 客户 ID
    pub customer_id: i64,
    /// 状态
    pub status: OrderStatus,
    /// 总金额（分）
    pub total_amount: i64,
    /// 备注
    pub remark: Option<String>,
    pub created_at: DateTimeUtc,
    pub updated_at: DateTimeUtc,
}

#[derive(Copy, Clone, Debug, EnumIter, DeriveRelation)]
pub enum Relation {
    #[sea_orm(has_many = "super::order_item::Entity")]
    OrderItems,
}

impl ActiveModelBehavior for ActiveModel {}
```

## 注意事项

1. 表名与迁移文件一致（复数小写下划线）
2. 时间字段统一 `DateTimeUtc`
3. 金额用 `i64`（分）或 `Decimal`，禁止 `f64`
4. 状态/类型列必须使用枚举（见枚举模板），禁止 String
5. 每个字段必须有 `///` 中文注释
