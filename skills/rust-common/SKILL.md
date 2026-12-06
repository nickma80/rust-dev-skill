---
name: rust-common
description: Rust 项目公共规范与通用约定。包括错误处理（thiserror/anyhow）、异步（tokio）、所有权与借用、统一响应格式、命名规范、日志规范、需求追溯等。用于任何 Rust 项目开发中保证代码风格一致，被其他 rust-* 技能引用。
---

# Rust 公共规范与通用约定

> 本技能是整套技能集的基础，定义 Rust 项目开发中的统一约定。其他技能（rust-gen、rust-review、rust-fix 等）都会引用本规范。

## 任务文档同步

- 如引用本规范中的约束，将关键约束记录到任务文档“上下文快照”

---

## 1. 错误处理规范

### 核心决策

| 场景 | 选择 | 原因 |
|------|------|------|
| 库（Library）公共 API | `thiserror` 枚举 | 类型化错误，调用方可 match |
| 应用（Application）内部 | `anyhow` | 上下文链式传播，无需自定义类型 |
| 库 + 应用混合 | 公共 API 用 `thiserror`，内部用 `anyhow` | 兼得两者优势 |
| 可预期失败 | `Result<T, E>` | 调用方决定如何处理 |
| 值可能不存在 | `Option<T>` | 无需错误信息 |
| 不变量被破坏（代码 Bug） | `panic!` / `expect()` | 正确代码中不应发生 |
| 用户可感知的 HTTP 错误 | 自定义 `AppError` 实现 `IntoResponse` | 安全消息给用户，完整上下文进日志 |

### 核心问题

**这个失败是可预期的还是 Bug？**
- 可预期（文件不存在、输入非法、超时）→ `Result<T, E>`
- 缺失（可选值）→ `Option<T>`
- Bug（不变量被破坏）→ `panic!`

### 错误类型设计

```rust
// 库/领域层：使用 thiserror
#[derive(thiserror::Error, Debug)]
pub enum OrderError {
    #[error("订单不存在: {order_id}")]
    NotFound { order_id: i64 },

    #[error("订单状态不允许该操作: 当前 {current}")]
    InvalidStatus { current: OrderStatus },

    #[error("数据库错误: {0}")]
    Database(#[from] sea_orm::DbErr),
}

// 应用/接口层：使用 anyhow 组合
pub async fn create_order(payload: CreateOrder) -> anyhow::Result<Order> {
    let order = Order::new(payload)?;      // 内部校验
    repository.save(&order).await?;        // 错误上抛
    Ok(order)
}
```

### 错误消息约定

- 小写开头，不加结尾标点：`"invalid input"` 而非 `"Invalid input."`
- 错误码保持大写：`"DNS lookup failed"`、`"HTTP 503"`
- 上下文链自然可读：`"failed to load config: invalid toml: expected '=' at line 3"`

### 使用 `?` 运算符

`?` 是错误传播的骨干，通过 `From` 自动转换：

```rust
fn load_config(path: &Path) -> Result<Config, AppError> {
    let content = std::fs::read_to_string(path)?;   // io::Error → AppError
    let config: Config = toml::from_str(&content)?; // toml::Error → AppError
    Ok(config)
}
```

### 禁止事项

- 禁止在非测试代码中滥用 `.unwrap()` / `.expect()`
- 禁止吞掉错误（`let _ = ...` 需明确注释原因）
- 禁止在库代码中 panic（应返回 `Result`）
- 禁止错误枚举膨胀到 15+ 变体且调用方无法区分处理

详细规范见 [错误处理参考](references/errors.md)

---

## 2. 异步规范（tokio）

### 核心决策

| 场景 | 选择 | 原因 |
|------|------|------|
| Web 服务运行时 | `tokio` 多线程运行时 | 默认选择，`#[tokio::main]` |
| 高并发 IO | `tokio::spawn` + channel | 轻量任务并发 |
| 任务间通信 | `tokio::sync::mpsc` / `oneshot` | 有界缓冲，背压 |
| 共享状态 | `Arc<Mutex<T>>` 或 `RwLock` | 跨任务共享 |
| 只读配置共享 | `Arc<T>` | 零成本共享 |
| CPU 密集任务 | `rayon` / `spawn_blocking` | 避免阻塞运行时线程 |
| 定时任务 | `tokio::time` | 原生支持 |

### 关键规则

1. **保持 `Send`** - 跨 `.await` 边界的变量必须 `Send`
2. **禁止阻塞** - 禁止在异步代码中使用 `std::thread::sleep` 等阻塞调用，用 `tokio::time::sleep`
3. **有界缓冲** - channel 必须指定容量（`mpsc::channel(100)`），避免无界增长
4. **合理并发** - 连接池大小与并发任务数匹配（SeaORM 连接池默认 10）

```rust
#[tokio::main]
async fn main() -> anyhow::Result<()> {
    let (tx, mut rx) = tokio::sync::mpsc::channel(100);

    tokio::spawn(async move {
        tx.send(payload).await.unwrap();
    });

    while let Some(msg) = rx.recv().await {
        handle(msg).await?;
    }
    Ok(())
}
```

详细规范见 [异步参考](references/async.md)

---

## 3. 所有权与借用规范

### 核心问题

**谁拥有这份数据？作用域边界是否在正确的位置？**

### 关键决策

| 场景 | 选择 |
|------|------|
| 数据被移动到闭包/任务 | `move` 显式转移所有权 |
| 需要多处只读访问 | `&T` 共享引用 |
| 需要一处可变访问 | `&mut T` 可变引用 |
| 跨任务/线程共享 | `Arc<T>` / `Arc<Mutex<T>>` |
| 函数参数不想转移所有权 | `&T` 或 `&mut T` |
| 递归数据结构 | `Box<T>` / `Rc<T>` |
| 编译器报 moved value | 先思考所有权设计，再考虑 `.clone()` |

### 禁止事项

- 禁止为绕过借用检查而滥用 `.clone()`（性能敏感路径）
- 禁止不必要的 `&String` / `&Vec<T>`（应使用 `&str` / `&[T]`）
- 禁止在热路径上无谓的 `Arc<Mutex<T>>`（考虑 `RwLock` 或原子类型）

详细规范见 [所有权参考](references/ownership.md)

---

## 4. 统一响应格式

### 统一响应结构

```rust
#[derive(serde::Serialize)]
pub struct ApiResponse<T> {
    pub code: i32,
    pub message: String,
    pub data: Option<T>,
}
```

### 成功 / 失败

```rust
impl<T> ApiResponse<T> {
    pub fn success(data: T) -> Self {
        Self { code: 0, message: "成功".into(), data: Some(data) }
    }
    pub fn fail(code: i32, message: impl Into<String>) -> Self {
        Self { code, message: message.into(), data: None }
    }
}
```

### JSON 示例

```json
{ "code": 0, "message": "成功", "data": {} }
{ "code": 40400, "message": "订单不存在", "data": null }
```

### 分页响应

```rust
#[derive(serde::Serialize)]
pub struct PageResult<T> {
    pub records: Vec<T>,
    pub total: u64,
    pub page_no: u64,
    pub page_size: u64,
    pub pages: u64,
}
```

### 错误码分段约定

| 区间 | 含义 |
|------|------|
| 0 | 成功 |
| 10000-19999 | 通用错误（参数、鉴权、系统） |
| 20000-29999 | 模块 A 业务错误 |
| 30000-39999 | 模块 B 业务错误 |

错误码由错误枚举的 `code()` 方法统一提供，禁止在 handler 中散落硬编码。

详细规范见 [响应与错误码参考](references/response.md)

---

## 5. 命名规范

| 类型 | 规则 | 示例 |
|------|------|------|
| 模块/目录 | 小写下划线 | `features/order/`、`shared/` |
| 结构体/枚举/特征 | UpperCamelCase | `OrderAggregate`、`OrderStatus` |
| 函数/方法/变量 | snake_case | `create_order`、`order_id` |
| 常量/静态 | 大写下划线 | `MAX_PAGE_SIZE` |
| 泛型参数 | 单个大写字母 | `T`、`E` |
| 数据库表 | 小写下划线（复数约定见 rust-database） | `orders`、`order_items` |
| 数据库字段 | 小写下划线 | `order_id`、`created_at` |
| 枚举变体 | UpperCamelCase | `OrderStatus::Pending` |

### 领域命名约定

| 类型 | 格式 | 示例 |
|------|------|------|
| 实体 | `{Entity}` | `Order` |
| 值对象 | `{概念}` | `OrderId`、`Money`、`Email` |
| 聚合 | `{Aggregate}` | `OrderAggregate` |
| 仓储特征 | `{Entity}Repository` | `OrderRepository` |
| 领域服务 | `{DomainService}` | `PricingService` |
| 用例处理函数 | `{动作}_{实体}` | `create_order` |
| 请求 DTO | `{Entity}{Action}Request` | `OrderCreateRequest` |
| 响应 DTO | `{Entity}Response` | `OrderResponse` |
| 错误类型 | `{Entity}Error` | `OrderError` |

---

## 6. 日志规范（tracing）

### 基础

```rust
use tracing::{info, warn, error, debug};

info!(order_id = order.id, "订单创建成功");
warn!(user_id = %user.id, "登录失败次数超限");
error!(?err, "支付回调处理失败");
```

### 级别约定

| 级别 | 场景 |
|------|------|
| ERROR | 系统错误、影响业务的异常 |
| WARN | 潜在问题、可恢复异常 |
| INFO | 关键业务流程、重要操作 |
| DEBUG | 调试信息 |

### 禁止事项

- 禁止在循环中打日志（使用节流或聚合）
- 禁止打印敏感信息（密码、Token、手机号、身份证）
- 禁止使用 `println!` 输出业务日志

---

## 7. 通用模式

### Newtype 值对象

```rust
#[derive(Debug, Clone, Copy, PartialEq, Eq, Hash)]
pub struct OrderId(pub i64);

#[derive(Debug, Clone, PartialEq)]
pub struct Email(String);

impl Email {
    pub fn new(value: impl Into<String>) -> Result<Self, EmailError> {
        let value = value.into();
        if !value.contains('@') {
            return Err(EmailError::Invalid(value));
        }
        Ok(Self(value))
    }
}
```

### 转换约定

- 领域类型 → DTO：实现 `From<T>` / `TryFrom<T>` 或 `Into<T>`（单向）
- 错误转换：`#[from]` 自动生成 `From`
- DTO → 领域类型：`TryFrom`（可能失败），错误映射到领域错误

---

## 8. 事务与并发

| 场景 | 选择 |
|------|------|
| 单表写操作 | 不需要显式事务（SeaORM 自动） |
| 多表写操作 | 必须事务（`db.begin()` + commit/rollback） |
| 先查后改 | 事务保证一致性 |
| 纯查询 | 不需要事务 |
| 乐观锁 | 实体加 `version` 字段（SeaORM 不内置，手动校验） |
| 冲突概率高 | 使用 `SELECT ... FOR UPDATE`（`Locked` 查询） |

详细规范见 [事务与并发参考](references/transactions.md)

---

## 9. 常量与配置

### 配置管理（配置文件优先，全局约定）

- **全局约定**：系统配置尽量通过配置文件控制和管理，配置文件优先于环境变量
- 推荐 `config` crate 或 `figment`：默认加载 `config/{app}.toml`（或 YAML）为基线配置，支持按环境覆盖
- 环境变量**仅**用于**敏感信息**（密码、Token、密钥）与**部署环境差异**（端口、连接串、日志级别）的注入/覆盖
- 环境变量命名（覆盖场景）：`{APP}_{模块}_{KEY}`，如 `APP_DB_URL`
- 配置结构体使用 `serde::Deserialize` + `#[derive(Clone)]`，通过 `Arc<T>` 共享

```rust
// config/app.toml（基线配置）
#[derive(serde::Deserialize, Clone)]
pub struct AppConfig {
    pub log_level: String,          // 系统配置：走配置文件
    pub max_page_size: u32,         // 系统配置：走配置文件
    pub db: DbConfig,
    pub jwt_secret: String,         // 敏感信息：由环境变量覆盖
}

#[derive(serde::Deserialize, Clone)]
pub struct DbConfig {
    pub url: String,                // 部署差异：由环境变量覆盖
}

// 加载：配置文件为基线，环境变量仅覆盖敏感项与部署差异
// config crate: config_file 优先，set_override 仅用于 secret/port
```

### 常用常量

| 常量 | 建议值 | 用途 |
|------|--------|------|
| `MAX_PAGE_SIZE` | 100 | 分页上限 |
| `DEFAULT_PAGE_SIZE` | 20 | 默认每页条数 |
| 缓存 TTL | 见业务需求 | 热点 1h / 普通 24h |

---

## 10. 需求追溯（需求追溯矩阵）

### 核心决策

| 场景 | 约定 |
|------|------|
| 需求条目编号 | `FR-001` 功能需求、`BR-001` 业务规则、`NFR-001` 非功能需求、`AC-001` 验收标准 |
| 编号生命周期 | 单需求文档内唯一、不复用不改号；删除需求标记「已取消」并记录原因 |
| 下游承载 | 领域模型 §7 需求-领域映射；技术方案 §9 需求覆盖对照 |
| 唯一汇总 | 任务文档「需求追溯矩阵」：需求ID → 任务项 → 里程碑 → 测试/验证 → 状态 |
| 覆盖门禁 | 覆盖率未达 100% 禁止确认方案/进入开发；缺口必须阻塞并询问用户 |

### 各阶段职责

```
需求编号（analyze-req）→ 领域映射（ddd）→ 覆盖对照（analyze-design）
→ 矩阵与任务拆分（task）→ 里程碑覆盖校验（milestone）→ 审查覆盖核查（review）
```

- 需求变更经 /rust-change 维护 ID 与矩阵（新增给新号、修改保留原号、删除标记取消）
- 测试用例标注覆盖的需求 ID（如 `// 覆盖 FR-001`），并回写矩阵「测试/验证」列

完整规则与矩阵示例见 [需求追溯规范](references/traceability.md)
