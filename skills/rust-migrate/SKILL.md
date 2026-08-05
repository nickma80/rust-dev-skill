---
name: rust-migrate
description: 数据库版本迁移（SeaORM）。初始化迁移目录、生成迁移文件、执行/回滚迁移、CI 集成。用于表结构变更、数据库版本管理。
---

# 数据库版本迁移（SeaORM）

> **前置条件**：技术方案已确认，表结构已设计；SeaORM 依赖已配置
> **目标**：通过 sea-orm-cli 管理数据库结构变更，保证可追溯、可回滚
> **产出**：迁移文件（`migration/` 目录）、迁移执行记录
> **定位**：常规流程由 /rust-database（阶段五统一入口）**内部调用**本技能完成建模与迁移；本技能仅在**特殊场景**单独调用——回滚、迁移状态查询、CI 环境执行、生产手动执行、独立管理已有迁移。

---

## 执行流程

```
Step 0: 校验任务文档 → Step 1: 安装 sea-orm-cli → Step 2: 初始化迁移项目 → Step 3: 生成迁移文件
→ Step 4: 编写迁移内容 → Step 5: 执行迁移 → Step 6: 回滚与验证
```

---

## Step 0: 校验任务文档

- 确认全流程任务文档存在
- 将涉及数据库的任务标记为进行中
- 确认当前数据库迁移状态（是否已有未提交迁移）

---

## Step 1: 安装 sea-orm-cli

```bash
cargo install sea-orm-cli
```

> 需要 `sea-orm-cli` 命令；如已安装可跳过。也可使用 `cargo sea-orm-cli` 方式。

---

## Step 2: 初始化迁移项目

在项目根目录（workspace 或单 crate）初始化迁移：

```bash
sea-orm-cli migrate init
```

生成目录结构：

```
migration/
├── Cargo.toml
├── README.md
└── src/
    ├── lib.rs
    ├── main.rs
    └── m20220101_000001_create_table.rs
```

### workspace 集成

在根 `Cargo.toml` 添加：

```toml
[workspace]
members = ["migration"]

[dependencies]
sea-orm = { version = "1", features = ["macros"] }
```

`migration/Cargo.toml`：

```toml
[dependencies]
sea-orm-migration = "1"
sea-orm = { version = "1", features = ["sqlx-mysql", "runtime-tokio-rustls", "macros"] }
tokio = { version = "1", features = ["macros", "rt-multi-thread"] }
```

---

## Step 3: 生成迁移文件

```bash
sea-orm-cli migrate generate create_orders_table
```

生成：`migration/src/m20250101_000001_create_orders_table.rs`

> 迁移文件名包含时间戳，保证顺序；同一时间生成的迁移按时间戳排序执行。

---

## Step 4: 编写迁移内容

```rust
use sea_orm_migration::prelude::*;

#[derive(DeriveMigrationName)]
pub struct Migration;

#[async_trait::async_trait]
impl MigrationTrait for Migration {
    async fn up(&self, manager: &SchemaManager) -> Result<(), DbErr> {
        // 建表
        manager
            .create_table(
                Table::create()
                    .table(Orders::Table)
                    .if_not_exists()
                    .col(ColumnDef::new(Orders::Id).big_integer().not_null().auto_increment().primary_key())
                    .col(ColumnDef::new(Orders::OrderNo).string_len(64).not_null())
                    .col(ColumnDef::new(Orders::CustomerId).big_integer().not_null())
                    .col(ColumnDef::new(Orders::Status).string_len(16).not_null().default("pending"))
                    .col(ColumnDef::new(Orders::TotalAmount).big_integer().not_null())
                    .col(ColumnDef::new(Orders::Remark).string())
                    .col(ColumnDef::new(Orders::CreatedAt).date_time().not_null().default(Expr::current_timestamp()))
                    .col(ColumnDef::new(Orders::UpdatedAt).date_time().not_null().default(Expr::current_timestamp()))
                    .to_owned(),
            )
            .await?;

        // 索引
        manager
            .create_index(
                Index::create()
                    .name("idx_orders_status")
                    .table(Orders::Table)
                    .col(Orders::Status)
                    .to_owned(),
            )
            .await
    }

    async fn down(&self, manager: &SchemaManager) -> Result<(), DbErr> {
        // 回滚：删表
        manager
            .drop_table(Table::drop_table().table(Orders::Table).to_owned())
            .await
    }
}

#[derive(DeriveIden)]
enum Orders {
    Table,
    Id,
    OrderNo,
    CustomerId,
    Status,
    TotalAmount,
    Remark,
    CreatedAt,
    UpdatedAt,
}
```

### 常见迁移操作

| 操作 | API |
|------|-----|
| 建表 | `manager.create_table(...)` |
| 删表 | `manager.drop_table(...)` |
| 加列 | `manager.alter_table(...).add_column(...)` |
| 删列 | `manager.alter_table(...).drop_column(...)` |
| 建索引 | `manager.create_index(...)` |
| 删索引 | `manager.drop_index(...)` |
| 外键 | `ColumnDef::...foreign_key()` |

### 修改已有表示例

```rust
async fn up(&self, manager: &SchemaManager) -> Result<(), DbErr> {
    manager
        .alter_table(
            Table::alter()
                .table(Orders::Table)
                .add_column(
                    ColumnDef::new(Orders::DiscountAmount)
                        .big_integer()
                        .not_null()
                        .default(0),
                )
                .to_owned(),
        )
        .await
}

async fn down(&self, manager: &SchemaManager) -> Result<(), DbErr> {
    manager
        .alter_table(
            Table::alter()
                .table(Orders::Table)
                .drop_column(Orders::DiscountAmount)
                .to_owned(),
        )
        .await
}
```

### 迁移规范

1. **每个迁移文件一个职责**（建表、加列、改索引分开）
2. **必须实现 down**（可回滚）
3. **禁止修改已执行的迁移**（创建新迁移修复）
4. **枚举列变更**：如状态枚举新增值，新增迁移执行 `ALTER TABLE ... MODIFY`
5. **数据迁移**：用 SQL 语句（`manager.get_connection().execute_unprepared()` 或 SeaORM 查询）

```rust
// 数据迁移示例
use sea_orm::{ConnectionTrait, Statement};
manager.get_connection()
    .execute(Statement::from_string(
        manager.get_database_backend(),
        "UPDATE orders SET status = 'paid' WHERE paid_at IS NOT NULL",
    ))
    .await?;
```

---

## Step 5: 执行迁移

```bash
# 设置数据库连接（默认读取 DATABASE_URL 环境变量）
export DATABASE_URL="mysql://user:pass@localhost:3306/app"

# 执行全部迁移
sea-orm-cli migrate up

# 执行到指定版本
sea-orm-cli migrate up -n 20250101_000001

# 查看状态
sea-orm-cli migrate status

# 回滚最近一次
sea-orm-cli migrate down

# 回滚到指定版本
sea-orm-cli migrate down -n 20250101_000001
```

### 程序启动时自动迁移（可选）

```rust
// main.rs 或 init 阶段
pub async fn run_migrations(db: &DatabaseConnection) -> Result<(), DbErr> {
    let migrator = migration::Migrator;
    migrator.up(db, None).await
}
```

---

## Step 6: 回滚与验证

### 验证清单

- [ ] `migrate up` 执行成功
- [ ] 表结构符合技术方案（字段、类型、索引、默认值）
- [ ] 枚举列值符合领域枚举
- [ ] `migrate down` 可正常回滚
- [ ] 迁移文件已提交 Git

### 常见问题

| 问题 | 原因 | 解决 |
|------|------|------|
| 迁移执行一半失败 | 无事务包裹 | 手动修复数据库或回滚后重试 |
| 已执行的迁移被修改 | 版本冲突 | 新建迁移，不改旧文件 |
| 生产与本地不一致 | 迁移文件未同步 | 确保迁移文件入库并统一执行 |

---

## CI 集成

在 CI 流程中（如 GitHub Actions），启动数据库服务后执行：

```bash
DATABASE_URL=mysql://... sea-orm-cli migrate up
cargo test
```

---

## 跨引用

| 场景 | 引用 |
|------|------|
| 实体/枚举定义 | rust-database |
| 表结构设计 | rust-analyze-design → templates/design-doc.md |
| 数据库连接配置 | rust-database → Step 1 |
| 部署时迁移 | rust-deploy（容器启动时执行迁移） |
