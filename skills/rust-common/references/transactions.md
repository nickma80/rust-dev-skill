# 事务与并发详细规范

> 本参考文件是 [rust-common](../SKILL.md) 的深度参考，用于 SeaORM 事务与并发控制的详细指导。

## 1. 事务使用场景

| 场景 | 是否需要事务 |
|------|-------------|
| 单表写操作 | 否（单条 SQL 原子性） |
| 多表写操作 | 是 |
| 先查后改（保证一致性） | 是 |
| 纯查询 | 否 |

## 2. SeaORM 事务标准用法

```rust
use sea_orm::{DatabaseTransaction, TransactionTrait};

// 事务包裹多表操作
let db = state.db;
let result = db.transaction::<_, (), sea_orm::DbErr>(|txn| {
    Box::pin(async move {
        // 扣减库存
        crate::features::inventory::repository::decrease(
            txn, &item, Quantity::new(2),
        ).await?;

        // 创建订单
        crate::features::order::repository::insert(
            txn, &order,
        ).await?;

        Ok(())
    })
}).await?;
```

### 事务内使用 domain 代码

```rust
// 领域层只定义纯逻辑，事务回调在应用层
let order = Order::place(customer_id, items)?;  // 纯领域逻辑
let events = order.take_events();

let result = db.transaction(|txn| {
    Box::pin(async move {
        order_repo.save(txn, &order).await?;
        inventory_repo.decrease(txn, &order.line_items).await?;
        Ok(())
    })
}).await?;
```

## 3. 事务规范

### 禁止事项

- 禁止在事务内进行 HTTP/RPC 外部调用（长事务持锁）
- 禁止大事务（事务回调超过 20 行需拆分）
- 禁止事务内 `await` 长时间阻塞操作
- 禁止吞掉事务错误

### 事务超时

```rust
// 设置事务超时（可选）
let txn = db.begin().await?;
// 通过连接池的超时配置兜底
```

## 4. 乐观锁

SeaORM 不内置 `@Version`，需手动实现：

```rust
// 实体携带 version 字段
#[derive(Clone, Debug, PartialEq, DeriveEntityModel)]
#[sea_orm(table_name = "orders")]
pub struct Model {
    #[sea_orm(primary_key)]
    pub id: i64,
    pub status: OrderStatus,
    pub version: u32,  // 乐观锁版本
}

// 更新时带版本条件
let result = Entity::update_many()
    .col_expr(Column::Status, Expr::value(new_status))
    .col_expr(Column::Version, Expr::col(Column::Version).add(1))
    .filter(Column::Id.eq(order_id))
    .filter(Column::Version.eq(expect_version))
    .exec(db)
    .await?;

// 影响行数为 0 → 版本冲突
if result.rows_affected == 0 {
    return Err(OrderError::ConcurrentUpdate);
}
```

**适用**：冲突概率低、读多写少。

## 5. 悲观锁（行级锁）

```rust
use sea_orm::{QueryTrait, Locked, LockType};

// SELECT ... FOR UPDATE
let locked = Entity::find_by_id(order_id)
    .lock_with_relation(Locked::Exclusive)  // FOR UPDATE
    .one(db)
    .await?;
```

**适用**：冲突概率高、必须成功。需配合事务使用。

## 6. 连接池配置

```rust
// SeaORM 基于 sqlx 连接池
let mut options = sea_orm::ConnectOptions::new(database_url);
options
    .max_connections(10)          // 建议 = CPU 核数 × 2
    .min_connections(2)
    .connect_timeout(std::time::Duration::from_secs(5))
    .acquire_timeout(std::time::Duration::from_secs(5))
    .idle_timeout(std::time::Duration::from_secs(60))
    .sqlx_logging(true);

let db = sea_orm::Database::connect(options).await?;
```

### 连接池建议

- 初始 5-10 连接，按负载调整
- 避免连接池耗尽导致超时
- 长事务会占用连接，注意并发上限

## 7. N+1 查询预防

```rust
// ✗ N+1：循环内逐条查询
for item in items {
    let product = product_repo.find_by_id(item.product_id).await?;  // N 次查询
}

// ✓ 批量查询
let product_ids: Vec<i64> = items.iter().map(|i| i.product_id).collect();
let products = product_repo.find_by_ids(&product_ids).await?;
let map: HashMap<i64, Product> = products.into_iter()
    .map(|p| (p.id, p))
    .collect();
```

## 8. 批量操作

```rust
// 分批插入（每批 ≤ 500）
for chunk in large_list.chunks(500) {
    Entity::insert_many(chunk.iter().cloned())
        .exec(db)
        .await?;
}
```

## 9. 常见陷阱

| 陷阱 | 正确做法 |
|------|----------|
| 事务内 HTTP 调用 | 事务外调用，事务内只做数据操作 |
| 大事务持锁超时 | 拆分为小事务 |
| 版本冲突静默失败 | 检查 `rows_affected` 并返回并发错误 |
| N+1 查询 | JOIN 或批量 `IN` 查询 |
| 连接池耗尽 | 合理配置 + 控制长事务数量 |
