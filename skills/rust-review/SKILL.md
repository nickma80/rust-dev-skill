---
name: rust-review
description: 代码审查检查清单和流程。用于代码提交前的自检、PR审查、代码质量检查。基于 Rust 生态规范（所有权、错误处理、异步、Clippy）。
---

# 代码审查（Rust）

## 适用场景

- 代码提交前自检
- Pull Request 审查
- 代码质量检查

---

## 审查流程

```
前置: 任务文档校验 → Step 0: 编译检查 → Step 1: 功能检查 → Step 2: 规范检查 → Step 3: 安全与错误处理检查 → Step 4: 性能检查 → Step 5: 自动修复 → Step 6: 测试检查 → Step 7: 输出报告
```

---

## 前置：任务文档校验

- 确认全流程任务文档存在
- 若缺失，先创建任务文档骨架并补齐流程状态与上下文快照
- 将“代码审查”状态标记为进行中

---

## Step 0: 编译检查（前置）

```bash
cargo check          # 快速编译检查
cargo clippy -- -D warnings   # Lint 严格模式
```

- 编译错误：先修复再继续审查
- Clippy 警告：按严重级别处理

---

## 审查清单

### 1. 功能检查

- [ ] 功能是否符合需求（对照需求文档）
- [ ] 边界条件是否处理（None、空集合、零值、最大值）
- [ ] 错误路径是否处理
- [ ] 是否有遗漏的场景

### 2. 代码规范（Rust 专属）

- [ ] 命名符合 rust-common 规范（snake_case / UpperCamelCase）
- [ ] 是否存在不必要的 `.clone()`（热路径）
- [ ] 是否存在不必要的 `Arc<Mutex<T>>`（考虑 RwLock/原子类型）
- [ ] 是否存在 `&String` / `&Vec<T>`（应 `&str` / `&[T]`）
- [ ] 模块职责是否单一（无上帝服务，文件即用例）
- [ ] 领域层是否零框架依赖（无 axum/sea_orm import）
- [ ] 注释是否清晰必要
- [ ] 是否存在重复代码

### 3. 错误处理检查（Rust 安全红线）

**强制规则 - 违反必须修复**：
- [ ] **禁止非测试代码 `.unwrap()` / `.expect()`**（除非启动期配置/不变量）
- [ ] **禁止吞掉错误**（`let _ = ...` 需明确注释）
- [ ] **禁止库代码 panic**（应返回 `Result`）
- [ ] **错误类型是否正确**（领域用 thiserror，应用用 anyhow）
- [ ] **错误消息是否有意义**（调用方能理解）

**其他安全检查**：
- [ ] 密码/敏感信息是否哈希存储（argon2/bcrypt，禁止明文）
- [ ] 是否打印敏感信息（Token、密码、手机号）
- [ ] SQL 是否参数化（SeaORM 条件构造，无字符串拼接）
- [ ] 权限校验是否完整（用户 ID 从 Token 获取，禁止信任前端）
- [ ] 输入是否有校验（validator）

### 4. 异步与并发检查（性能红线）

**强制规则 - 违反必须修复**：
- [ ] **禁止异步代码中阻塞调用**（`std::thread::sleep` → `tokio::time::sleep`）
- [ ] **禁止循环内查询数据库**（N+1 → 批量 IN/JOIN）
- [ ] **禁止无界 channel**（必须指定容量）
- [ ] **禁止跨 `.await` 持有非 Send 锁**

**其他性能检查**：
- [ ] 是否在循环中执行数据库操作
- [ ] 是否有不必要的查询（重复查询同一数据）
- [ ] 大数据量是否分页处理（单次 ≤ 1000）
- [ ] 批量操作是否分批执行（每批 ≤ 500）
- [ ] 是否有全表扫描（缺索引，检查迁移）
- [ ] 是否在热路径 clone 大结构

### 5. 所有权检查

- [ ] 结构体是否持有所有权而非 `&'a` 引用泛滥
- [ ] 智能指针选择是否合理（Arc vs Rc vs Box）
- [ ] 是否滥用 `unsafe`（应最小化并注释安全前提）

### 6. 日志检查

- [ ] 关键操作是否有日志（tracing）
- [ ] 日志字段是否结构化（`info!(order_id = ...)`）
- [ ] 是否打印敏感信息
- [ ] 是否在循环中打印日志

### 7. 数据库检查

- [ ] 实体与迁移文件表结构一致
- [ ] 枚举列使用 DeriveActiveEnum（非 String）
- [ ] 事务边界正确（跨表写有事务）
- [ ] 分页正确使用 `paginate`

---

## Step 5: 自动修复

对于以下问题，直接修复而非仅报告：

| 问题类型 | 修复方式 |
|----------|----------|
| `.unwrap()` 滥用 | 改用 `?` + 错误传播（`?` / `.ok_or()` / `.context()`） |
| 命名不规范 | 按 rust-common 规范重命名 |
| 不必要的 clone | 改用引用或重构所有权 |
| `&String` → `&str` | 调整参数类型 |
| 阻塞调用 | 替换为 `tokio::time` 等异步版本 |
| 硬编码错误码 | 提取到错误枚举 `code()` 方法 |

---

## Step 6: 测试检查

- [ ] 是否有单元测试（领域模型规则）
- [ ] 是否有服务测试（mock 仓储）
- [ ] 边界条件是否测试
- [ ] 错误路径是否测试
- [ ] 测试是否通过（`cargo test`）

---

## 常见问题（Rust 专属）

### unwrap 滥用

```rust
// ✗ 生产代码 unwrap
let user = repo.find_by_id(id).await.unwrap();

// ✓ 错误传播
let user = repo.find_by_id(id).await
    .map_err(AppError::from)?;
```

### N+1 查询

```rust
// ✗ N+1
for order in orders {
    let items = OrderItem::find().filter(OrderItem::Column::OrderId.eq(order.id)).all(db).await?;
}

// ✓ 批量/预加载
let orders = Order::find()
    .find_with_related(OrderItem)
    .all(db)
    .await?;
```

### 异步阻塞

```rust
// ✗ 阻塞
std::thread::sleep(Duration::from_secs(1));

// ✓ 异步
tokio::time::sleep(Duration::from_secs(1)).await;
```

### 领域泄漏框架

```rust
// ✗ 领域层依赖框架
pub struct Order { pub model: sea_orm::Model }

// ✓ 领域纯净
pub struct Order { id: OrderId, status: OrderStatus }
```

---

## Step 7: 输出报告

使用模板生成审查报告：[审查报告模板](templates/review-report.md)

同步更新任务文档：
- 产物清单记录审查报告路径
- 流程状态总览标记“代码审查”为已完成
- 更新下一步指令（生成测试或运行测试）

---

## 注意事项

1. **客观公正** - 基于规范和最佳实践
2. **具体明确** - 指出具体问题和位置
3. **提供建议** - 不只指出问题，也给出解决方案
4. **区分级别** - 严重问题必须修复（红色清单），建议可选
