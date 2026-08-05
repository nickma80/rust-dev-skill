# 枚举模板

> 用于 /rust-gen entity 生成数据库枚举列映射（DeriveActiveEnum）。数据库状态列必须使用枚举，禁止 String。

## 模板

```rust
use sea_orm::{EnumIter, DeriveActiveEnum};

#[derive(Debug, Clone, PartialEq, Eq, EnumIter, DeriveActiveEnum)]
#[sea_orm(rs_type = "String", db_type = "String(Some({max_len}))")]
pub enum {Entity}{Name} {
    #[sea_orm(string_value = "{db_value}")]
    {Variant},
    // ...
}
```

## 示例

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
```

## 命名与取值规范

| 项 | 规范 | 示例 |
|----|------|------|
| 枚举名 | `{Entity}{概念}` | `OrderStatus`、`UserRole` |
| 变体 | UpperCamelCase | `Pending` |
| 数据库值 | 小写 snake_case | `pending` |
| 数据库列类型 | VARCHAR(16) 或按需加长 | `String(Some(16))` |

## 与领域枚举的关系

数据库枚举（DeriveActiveEnum）与领域枚举（model.rs）**相互独立**：

- 数据库枚举：表示持久化形态，位于基础设施/实体层
- 领域枚举：表示业务规则，位于领域层，可携带更多业务语义
- 映射在仓储层完成：

```rust
impl From<DbOrderStatus> for DomainOrderStatus {
    fn from(v: DbOrderStatus) -> Self {
        match v {
            DbOrderStatus::Pending => DomainOrderStatus::Pending,
            DbOrderStatus::Paid => DomainOrderStatus::Paid,
            DbOrderStatus::Cancelled => DomainOrderStatus::Cancelled,
        }
    }
}
```

## 注意事项

1. 数据库值变更（新增/修改）必须通过迁移执行 `ALTER TABLE`
2. 简单 CRUD 项目可直接复用领域枚举 + DeriveActiveEnum，避免双重定义
3. 枚举值禁止使用数字（可读性差），使用语义化字符串
