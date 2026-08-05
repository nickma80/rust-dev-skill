---
name: rust-fix
description: 快速定位和修复 Bug，简化流程。用于线上/测试环境发现 Bug、功能异常需要修复。涵盖 Rust 常见问题（编译错误、借用/所有权、异步死锁、unwrap 恐慌等）。
---

# Bug 修复（Rust）

## 触发词

- "有个 Bug"
- "报错了"
- "功能不正常"
- "修复一下"

---

## 执行流程

```
Step 0: 校验任务文档 → Step 1: 问题收集 → Step 2: 问题定位 → Step 3: 修复方案 → Step 4: 代码修复 → Step 5: 验证
```

---

## Step 0: 校验任务文档

- 确认全流程任务文档存在
- 若缺失，先创建任务文档骨架并补齐流程状态与上下文快照

---

## Step 1: 问题收集

```markdown
## Bug 信息

**问题描述：** {用户描述的问题}
**复现步骤：** {如何复现}
**期望行为：** {正确的行为}
**实际行为：** {当前错误的行为}
**错误信息：** {报错日志 / cargo 编译输出 / tracing 运行日志}
```

同步更新任务文档（不写细节）：
- 上下文快照记录“Bug 修复中”与一句话问题摘要
- 流程状态总览标记“业务开发”为进行中

---

## Step 2: 问题定位

> **修复前先思考所有权设计**：该问题是借用/所有权设计不当，还是错误处理缺失？
> 先对照 [rust-common](../rust-common/SKILL.md) 的错误处理规范与所有权规范定位根因，再动手改代码。

### 编译错误

| 错误类型 | 可能原因 | 排查方向 |
|----------|----------|----------|
| 借用/所有权错误（`use of moved value` / `cannot borrow as mutable`） | 所有权设计不当、过早 move | 检查所有权转移点，改用 `&T` / `&mut T` 或调整作用域；必要时 `.clone()` |
| 生命周期错误（`lifetime may not live long enough`） | 引用的生命周期标注不足 | 检查引用来源，引入生命周期参数，或改为持有所有权（`String` / `Vec<T>` / `Arc<T>`） |
| 类型不匹配（`mismatched types`） | 实体/DTO/模型类型不一致、`i64` 与 `i32` 混用 | 检查字段类型与转换，使用 `From` / `TryFrom`、`as`，或对齐 SeaORM 映射类型 |
| trait bound 不满足（`the trait bound X: Send is not satisfied` 等） | 泛型约束缺失、类型未实现所需 trait | 补充 trait bound，或调整类型实现（如错误类型实现 `IntoResponse`） |

### 运行时错误

| 错误类型 | 可能原因 | 排查方向 |
|----------|----------|----------|
| panic / `unwrap()` 恐慌（`called Option::unwrap() on a None value`） | 对可能为 `None` / `Err` 的值直接解包 | 改用 `?` 传播、`ok_or_else`、`unwrap_or_default`，或显式错误处理 |
| `Option` 为 `None` | 数据不存在、查询条件错误、关联外键缺失 | 检查查询参数、实体关联定义、迁移数据是否完整 |
| 死锁 / 请求超时 | 锁嵌套、持有锁时 `.await`、同步锁跨 `.await` 边界 | 检查锁获取顺序；异步代码必须用 `tokio::sync::Mutex`，避免持锁 `.await` |
| 连接池超时（`connection pool timed out`） | 连接耗尽、事务未提交/回滚、慢查询 | 检查连接池大小、事务是否 commit/rollback、SQL 执行计划 |
| HTTP 404 / 500 | 路由未注册、Handler 错误未转换 | 检查路由注册（`Router`）、错误类型是否实现 `IntoResponse`、查看 tracing 日志 |

### 异步错误

| 错误类型 | 可能原因 | 排查方向 |
|----------|----------|----------|
| 阻塞调用 | 异步代码中使用 `std::thread::sleep`、同步文件/网络 IO | 改为 `tokio::time::sleep`、`tokio::task::spawn_blocking` |
| `Send` 不满足（`future is not Send`） | 跨 `.await` 持有非 `Send` 类型（`Rc<T>`、裸指针、`std::sync::MutexGuard`） | 用 `Arc<T>` / `tokio::sync` 类型替换，检查闭包捕获 |
| `.await` 永不返回（请求挂起） | 通道无接收方、`tokio::spawn` 任务 panic、循环等待 | 检查 channel 生命周期、任务错误处理、是否有竞态条件 |

---

## Step 3: 修复方案

```markdown
## 修复方案

**修复方式：** {如何修复}
**修改文件：** {需要修改的文件}
**注意事项：** {风险点}
```

向用户展示方案并确认后进入修复。

---

## Step 4: 代码修复

**修复原则：**
- 最小改动原则 - 只改必要的代码
- 不要顺手重构 - 专注于修复 Bug
- 保持代码风格一致（遵循 [rust-common](../rust-common/SKILL.md) 规范）
- 优先通过错误处理（`?` / `Result` / `Option`）修复，而非 `.unwrap()` / `.expect()`

---

## Step 5: 验证

```markdown
## 验证清单

- [ ] 问题是否已修复
- [ ] cargo check 通过（无编译错误/警告）
- [ ] cargo test 通过（相关用例）
- [ ] 原有功能是否正常
- [ ] 是否引入新问题
```

同步更新任务文档：
- 产物清单记录测试/验证结果路径
- 更新下一步指令

---

## 常见修复示例

### unwrap 恐慌

```rust
// ✗ 修复前
pub async fn get_order(id: i64) -> Result<Order, AppError> {
    let order = Order::find_by_id(id)
        .one(db)
        .await
        .unwrap()          // 数据库错误时 panic
        .unwrap();         // 订单不存在时 panic
    Ok(order)
}

// ✓ 修复后：错误传播 + None 显式转换
pub async fn get_order(id: i64) -> Result<Order, AppError> {
    let order = Order::find_by_id(id)
        .one(db)
        .await?
        .ok_or(AppError::NotFound { id })?;
    Ok(order)
}
```

### 借用/所有权错误

```rust
// ✗ 修复前（编译错误：borrow of moved value）
let name = user.name;              // user.name 所有权被移走
println!("{}", user.name);         // error[E0382]

// ✓ 修复后：按需借用，或调整所有权转移时机
let name = &user.name;             // 仅读取时借用
println!("{}", name);
// 若之后不再使用 user，则按值转移所有权
let name = user.name;
```

### 异步死锁

```rust
// ✗ 修复前：异步中持有 std 同步锁跨 .await
let guard = cache.lock().unwrap(); // std::sync::Mutex
let value = compute(&guard).await; // 持有锁等待，可能死锁

// ✓ 修复后：使用 tokio::sync::Mutex，或先取数据后释放锁
let value = {
    let guard = cache.lock().await; // tokio::sync::Mutex
    guard.get(&key).cloned()
};
let result = compute(value).await;
```

---

## Git 提交规范

```
fix: {简要描述问题}

- 问题原因：{原因}
- 修复方式：{方式}
```

---

## 注意事项

1. **先定位后修复** - 不要盲目改代码
2. **最小改动** - 只改必要的部分
3. **充分验证** - `cargo check` / `cargo test` 通过后再提交
4. **记录问题** - 重要 Bug 记录到文档
5. **举一反三** - 检查是否有类似问题（同类 unwrap、同类借用模式）
6. **任务文档同步** - 全程维护流程状态、产物清单、上下文快照、下一步指令
