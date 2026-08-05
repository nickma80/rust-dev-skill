---
name: rust-refactor
description: 代码重构指南和常见重构模式。用于改善代码质量、消除代码坏味道、优化代码结构。涵盖 Rust 特有坏味道（过度 clone、上帝服务、贫血模型等）。
---

# 代码重构（Rust）

## 适用场景

- 代码质量改善
- 消除代码坏味道
- 优化代码结构
- 提高可维护性

---

## 重构流程

```
Step 0: 校验任务文档 → Step 1: 识别问题 → Step 2: 确定范围 → Step 3: 编写测试 → Step 4: 小步重构 → Step 5: 验证
```

---

## Step 0: 校验任务文档

- 确认全流程任务文档存在
- 若缺失，先创建任务文档骨架并补齐流程状态与上下文快照
- 在上下文快照记录“重构中”与一句话范围说明

---

## Step 1: 识别问题

- 依据下方“常见代码坏味道”逐项对照检查
- 区分“坏味道”与“必要复杂度”：仅重构影响可维护性的部分

---

## Step 2: 确定范围

- 明确本次重构的模块与文件边界
- 拒绝范围蔓延：重构与新增功能分开进行

---

## Step 3: 编写测试

- 没有测试覆盖的代码先补测试（参考 [rust-gen-test](../rust-gen-test/SKILL.md)）
- 测试通过后记录基线，再开始重构

---

## Step 4: 小步重构

- 每次只做一个小改动（提取一个函数、替换一个模式）
- 每步后运行 `cargo test` 确认未破坏功能
- 及时提交（每个小步骤后提交）

---

## Step 5: 验证

- `cargo check` 通过，无新警告
- `cargo test` 全部通过
- 代码是否更清晰、是否引入新问题

**同步任务文档**：
- 产物清单记录相关测试/报告路径（如有）
- 更新下一步指令为“验证/继续开发”

---

## 重构原则

1. **小步前进** - 每次只做一个小改动
2. **保持功能** - 重构不改变外部行为
3. **测试保障** - 有测试覆盖再重构
4. **及时提交** - 每个小步骤后提交

---

## 常见代码坏味道（Rust）

### 1. 过长函数

**问题：** 函数超过 50 行

**重构方法：** 提取函数

```rust
// ✗ 重构前
pub async fn create_order(payload: CreateOrderRequest) -> Result<Order, AppError> {
    // 校验（10 行）...
    // 计算金额与折扣（15 行）...
    // 构建订单并落库（15 行）...
    // 发送通知（10 行）...
    Ok(order)
}

// ✓ 重构后
pub async fn create_order(payload: CreateOrderRequest) -> Result<Order, AppError> {
    validate_payload(&payload)?;
    let total = calculate_total(&payload.items)?;
    let order = build_order(payload, total);
    let saved = order_repository.save(&order).await?;
    notify_order_created(&saved).await?;
    Ok(saved)
}
```

### 2. 上帝服务 / 过大文件

**问题：** 单个服务结构体或文件超过 500 行，职责过多

**重构方法：** 文件即用例拆分（纵向切片）

```rust
// ✗ 重构前
pub struct OrderService; // 订单 + 支付 + 库存 + 物流... 500+ 行

// ✓ 重构后：按用例拆分为独立文件，每个文件一个用例函数
// features/order/place_order.rs
pub async fn place_order(db: &DatabaseConnection, cmd: PlaceOrder) -> Result<Order, OrderError> { ... }
// features/order/cancel_order.rs
pub async fn cancel_order(db: &DatabaseConnection, order_id: OrderId) -> Result<(), OrderError> { ... }
```

### 3. 重复代码

**问题：** 相同代码出现多处

**重构方法：** 提取公共函数 / 泛型

```rust
// ✗ 重构前
fn list_users(page: u64, size: u64) -> ... {
    let offset = (page - 1) * size;
    // ...
}
fn list_orders(page: u64, size: u64) -> ... {
    let offset = (page - 1) * size;
    // ...
}

// ✓ 重构后
fn page_offset(page: u64, size: u64) -> u64 {
    page.saturating_sub(1) * size
}
fn list_users(page: u64, size: u64) -> ... { let offset = page_offset(page, size); /* ... */ }
fn list_orders(page: u64, size: u64) -> ... { let offset = page_offset(page, size); /* ... */ }
```

### 4. 贫血模型

**问题：** 模型只有字段（getter/setter），业务规则全在 Service

**重构方法：** 规则移到聚合命令方法（参考 [rust-ddd](../rust-ddd/SKILL.md)）

```rust
// ✗ 重构前：规则在 Service 中
pub struct Order { pub status: OrderStatus, pub paid_at: Option<DateTime<Utc>> }

// service.rs
pub fn cancel(order: &mut Order) -> Result<(), OrderError> {
    if order.status != OrderStatus::Pending {
        return Err(OrderError::InvalidStatus { current: order.status });
    }
    order.status = OrderStatus::Cancelled;
    Ok(())
}

// ✓ 重构后：规则移到聚合方法
impl Order {
    pub fn cancel(&mut self) -> Result<(), OrderError> {
        if self.status != OrderStatus::Pending {
            return Err(OrderError::InvalidStatus { current: self.status });
        }
        self.status = OrderStatus::Cancelled;
        Ok(())
    }
}
```

### 5. 过度 clone

**问题：** 为绕过借用检查而滥用 `.clone()`（性能敏感路径）

**重构方法：** 引用 / 所有权重构

```rust
// ✗ 重构前
let name = user.name.clone();   // 仅需读取
log(&name);
do_something(name);             // 之后仍使用 user

// ✓ 重构后：按需借用，或按值转移所有权
let name = &user.name;
log(name);
do_something(name);
// 若之后不再使用 user，则直接转移所有权
let name = user.name;
```

### 6. 魔法值

**问题：** 硬编码的状态字符串 / 数字

**重构方法：** 使用枚举（Rust enum + SeaORM `DeriveActiveEnum`）

```rust
// ✗ 重构前
if order.status == "paid" { ... }
if order.status == 1 { ... }

// ✓ 重构后
#[derive(Debug, Clone, Copy, PartialEq, Eq)]
#[sea_orm(rs_type = "String", db_type = "String(16)")]
pub enum OrderStatus {
    Pending, Paid, Cancelled,
}
if order.status == OrderStatus::Paid { ... }
```

### 7. 过深嵌套

**问题：** if/match 嵌套超过 3 层

**重构方法：** 提前 return / `map_or` / `and_then` / `?` 运算符

```rust
// ✗ 重构前
pub async fn get_order(id: i64) -> Result<Order, AppError> {
    match repo.find_by_id(id).await {
        Ok(Some(order)) => {
            match order.validate() {
                Ok(_) => Ok(order),
                Err(e) => Err(e.into()),
            }
        }
        Ok(None) => Err(AppError::NotFound),
        Err(e) => Err(e.into()),
    }
}

// ✓ 重构后
pub async fn get_order(id: i64) -> Result<Order, AppError> {
    let order = repo.find_by_id(id).await?.ok_or(AppError::NotFound)?;
    order.validate()?;
    Ok(order)
}
```

### 8. 不必要的 `Arc<Mutex<T>>`

**问题：** 简单共享状态使用了 `Arc<Mutex<T>>`，产生锁竞争与死锁风险

**重构方法：** 原子类型 / `RwLock` / 只读 `Arc<T>`

```rust
// ✗ 重构前
pub struct AppState {
    pub request_count: Arc<Mutex<u64>>,                    // 简单计数
    pub cache: Arc<Mutex<HashMap<String, String>>>,        // 读多写少
}

// ✓ 重构后
pub struct AppState {
    pub request_count: AtomicU64,                          // 原子类型，无锁
    pub cache: Arc<RwLock<HashMap<String, String>>>,       // 读多写少用 RwLock
}
```

---

## 重构检查清单

- [ ] 是否有测试覆盖（`cargo test` 通过）
- [ ] 重构后功能是否正常（外部行为不变）
- [ ] 代码是否更清晰
- [ ] 是否引入新问题（新 panic、新阻塞、`Send` 破坏）
- [ ] 是否需要更新文档

---

## 注意事项

1. **不要同时重构和加功能** - 分开进行
2. **有测试再重构** - 没有测试先补测试
3. **小步提交** - 便于回滚
4. **保持克制** - 只重构必要的部分
5. **先想所有权设计** - Rust 重构的本质是重新设计数据所有权与边界，遵循 [rust-common](../rust-common/SKILL.md) 所有权规范
6. **任务文档同步** - 维护流程状态、产物清单、上下文快照、下一步指令
