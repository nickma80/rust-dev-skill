---
name: rust-analyze-design
description: 技术方案设计与确认（阶段三）。基于已确认的需求与领域模型，确定应用类型与架构、设计 SeaORM 数据库模型、接口与代码结构，生成技术方案文档。
---

# 技术方案设计（阶段三）

> **前置条件**：需求文档已确认；复杂域的领域模型文档（/rust-ddd）已确认；全流程任务文档已创建
> **目标**：设计技术实现方案，明确架构、数据库、接口、代码结构
> **产出**：技术方案文档（用户确认后进入开发阶段）

---

## 执行流程

```
Step 0: 校验任务文档 → Step 1: 探索现有代码 → Step 2: 确定应用类型与架构 → Step 3: 设计数据库模型（SeaORM） → Step 4: 设计接口 → Step 5: 设计代码结构 → Step 6: 输出方案文档与需求覆盖对照 → Step 7: 需求覆盖校验与用户确认 → Step 8: 生成任务
```

---

## Step 0: 校验任务文档

- 确认全流程任务文档存在
- 确认需求文档已确认（/rust-analyze-req 的产物）
- 确认需求文档第 11 章需求条目索引完整（缺失则回 /rust-analyze-req 补齐）
- 若需求为复杂域，确认领域模型文档已确认（/rust-ddd 的产物）
- 若缺失，先补齐前置流程

---

## Step 1: 探索现有代码

在设计方案前，先了解项目现状：

| 探索内容 | 目的 |
|----------|------|
| 相关模块代码 | 了解现有实现方式 |
| 类似功能实现 | 参考已有模式 |
| 公共模块（shared/） | 复用现有组件 |
| 数据库表结构 | 了解关联关系 |
| Cargo.toml 依赖 | 了解技术栈现状 |

---

## Step 2: 确定应用类型与架构

### 2.1 应用类型选择

| 应用类型 | 推荐技术栈 | 架构模式 |
|----------|------------|----------|
| Web API | Axum + SeaORM + tokio | 纵向切片（VSA） |
| 后台管理（含前端） | Axum API + Vue3/Ant Design Vue | VSA + 前后端分离 |
| 终端应用（TUI） | Ratatui | 组件化（+VSA 含数据层时） |
| CLI 工具 | clap + anyhow | 扁平或按功能模块 |
| 库（Library） | cargo crate | 按功能模块组织 |
| 消息/任务消费者 | tokio + SeaORM | 用例驱动 + 仓储 |

### 2.2 领域复杂度判断

| 复杂度 | 架构选择 |
|--------|----------|
| 简单 CRUD（无状态流转、无不变量） | 标准 VSA 切片（handler + service + model + repository） |
| 中等（有状态流转） | VSA + 枚举状态 + 命令方法 |
| 复杂（多聚合、跨实体不变量、事件） | VSA + DDD 构造块（参照 rust-ddd 领域模型文档） |

### 2.3 项目结构约定（Web API 默认）

```
src/
├── main.rs               # 入口：初始化日志、数据库、路由
├── router.rs             # 路由注册
├── shared/               # 共享基础设施（无业务逻辑）
│   ├── app_state.rs      # AppState（数据库连接池、配置）
│   ├── error.rs          # AppError + IntoResponse
│   ├── response.rs       # ApiResponse / PageResult
│   └── config.rs         # 配置加载
└── features/             # 纵向切片：一个功能一个目录
    └── order/
        ├── mod.rs
        ├── router.rs
        ├── handler.rs    # Axum handler（薄）
        ├── service.rs    # 用例编排（文件即用例）
        ├── model.rs      # 领域模型（聚合/实体/值对象，零框架依赖）
        ├── dto.rs        # 请求/响应 DTO
        ├── repository.rs # 仓储 trait（领域层）
        ├── error.rs      # 领域错误（thiserror）
        └── tests.rs      # 切片测试
```

### 2.4 Cargo 项目形式

- 单 crate（< 15 个功能）：默认选择
- workspace（> 15 个功能或多人协作）：每功能一个 crate + shared crate
- 依赖继承：workspace 根 `Cargo.toml` 统一依赖与 lint

---

## Step 3: 设计数据库模型（SeaORM）

### 3.1 表命名规范

| 项 | 规范 | 示例 |
|----|------|------|
| 表名 | 小写下划线，**复数**（英文惯例） | `orders`、`order_items` |
| 字段名 | 小写下划线 | `order_id`、`created_at` |
| 主键 | 自增 `id` 或业务主键 | `id BIGINT UNSIGNED AUTO_INCREMENT` |
| 外键 | `{关联表单数}_id` | `order_id` |
| 索引 | `idx_{表}_{字段}` | `idx_orders_status` |
| 枚举 | `VARCHAR` + CHECK 或 `ENUM` 类型 | `status ENUM('pending','paid')` |

### 3.2 通用字段（每张业务表必须包含）

```sql
id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
updated_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '更新时间',
```

> 说明：Rust 项目默认**不做软删除**（`del_flag`），删除用硬删除。如需审计保留，按业务单独设计。

### 3.3 实体映射规范（SeaORM）

- 数据库表 → `#[derive(DeriveEntityModel)]` 实体
- 数据库枚举列 → `#[derive(sea_orm::Enum)]` + `DeriveActiveEnum`（**不要用 String 表达状态**）
- 时间字段 → `DateTimeUtc`（统一 UTC 存储）
- 领域类型 → DB 类型映射在仓储层完成（领域模型与实体分离）

```rust
#[derive(Clone, Debug, PartialEq, DeriveEntityModel, Eq)]
#[sea_orm(table_name = "orders")]
pub struct Model {
    #[sea_orm(primary_key)]
    pub id: i64,
    pub order_no: String,
    pub status: OrderStatus,
    pub total_amount: i64,
    pub created_at: DateTimeUtc,
    pub updated_at: DateTimeUtc,
}

#[derive(Debug, Clone, PartialEq, Eq, EnumIter, DeriveActiveEnum)]
#[sea_orm(rs_type = "String", db_type = "String(Some(16))")]
pub enum OrderStatus {
    #[sea_orm(string_value = "pending")]
    Pending,
    #[sea_orm(string_value = "paid")]
    Paid,
}
```

### 3.4 关系建模

| 关系 | SeaORM 方式 |
|------|-------------|
| 一对多（订单 → 行项） | `HasMany` / `BelongsTo` + 外键 |
| 多对多 | 关联表 + 两个一对多 |
| 需要时懒加载/预加载 | `find_related` / `Entity::find().with_related()` |

详细规范见 [rust-database](../rust-database/SKILL.md)

---

## Step 4: 设计接口（Web API）

### 4.1 RESTful 路径规范

| 操作 | HTTP方法 | 路径 | 示例 |
|------|----------|------|------|
| 列表查询 | GET | `/{module}` | `GET /api/v1/orders` |
| 详情查询 | GET | `/{module}/{id}` | `GET /api/v1/orders/123` |
| 创建 | POST | `/{module}` | `POST /api/v1/orders` |
| 更新 | PUT | `/{module}/{id}` | `PUT /api/v1/orders/123` |
| 删除 | DELETE | `/{module}/{id}` | `DELETE /api/v1/orders/123` |
| 状态操作 | POST | `/{module}/{id}/{action}` | `POST /api/v1/orders/123/cancel` |

### 4.2 接口文档要求

- **完整参数**：所有请求参数的类型、是否必填、示例值
- **响应格式**：完整 JSON 响应示例（统一 ApiResponse 包装）
- **错误码**：列出所有可能的错误码和说明（参照 rust-common 错误码规范）
- **业务场景**：说明接口的使用场景和业务含义

### 4.3 分页查询规范

- 入参：`page_no`、`page_size`（上限 100）、可选过滤字段
- 返回：`PageResult { records, total, page_no, page_size, pages }`
- 过滤条件使用显式参数，禁止拼 SQL（SeaORM 条件构造）

---

## Step 5: 设计代码结构

### 5.1 领域层（如采用 DDD）

```
features/order/
├── model.rs        # 聚合/实体/值对象（纯 Rust，零框架依赖）
├── events.rs       # 领域事件枚举（可选）
├── error.rs        # 领域错误（thiserror）
└── repository.rs   # 仓储 trait
```

### 5.2 基础设施层

```
src/
└── infrastructure/
    └── persistence/
        └── order_repo.rs   # 实现仓储 trait（映射 DB 行 ↔ 领域对象）
```

### 5.3 技术架构澄清（按需）

| 场景 | 澄清问题 |
|------|----------|
| 消息/通知功能 | 推送服务 vs 轮询？是否需要 mqtt/websocket？ |
| 实时数据展示 | 缓存 vs 直接查库？SSE/WebSocket？ |
| 历史数据管理 | 永久保存 vs 定期清理？ |
| 权限控制 | 需要 RBAC？JWT？中间件方案？ |
| 并发场景 | 是否需要分布式锁？乐观锁？ |

---

## Step 6: 输出方案文档

使用模板输出技术方案文档：[技术方案模板](templates/design-doc.md)

**保存位置**：`docs/design/{YYYYMMDD}_{中文模块名}_技术.md`

**注意**：技术方案设计时如发现需求遗漏或变更，需同步更新需求文档。

### 6.1 需求覆盖对照（强制）

使用模板第 9 章输出需求覆盖对照：需求文档第 11 章全部 ID（FR/BR/NFR/AC）→ 承载设计（表/接口/领域对象/模块）。

覆盖校验（用户确认前必须通过）：

- 每条需求至少 1 个承载设计；存在未覆盖 → 暂停，回到 /rust-analyze-req 澄清或补充设计，**禁止请求确认**
- 每个设计元素可回溯到至少一条需求；无法回溯的标记为过度设计，删除或补充需求
- 覆盖统计必须为「未覆盖 0」，否则不得进入 Step 7

**同步更新任务文档**：
- 将“技术方案”状态标记为进行中/已完成
- 在产物清单中记录技术方案文档路径
- 更新上下文快照与下一步指令

---

## Step 7: 用户确认

### 7.1 确认话术

```
以上是技术实现方案，请确认：
1. 架构与应用类型选择是否合适？
2. 数据库表结构和字段是否符合预期？
3. 接口设计是否满足需求？
4. 代码结构是否需要调整？
5. 需求覆盖对照是否 100%（无遗漏需求、无无源设计）？

确认后我将开始拆分任务并开发。
```

### 7.2 用户反馈处理

| 用户反馈 | 处理方式 |
|----------|----------|
| "确认"/"没问题"/"可以" | 调用 /rust-task 拆分任务，开始开发 |
| "表结构需要调整xxx" | 修改表结构设计，再次确认 |
| "接口需要增加xxx" | 补充接口设计，再次确认 |
| "有需求没覆盖/有设计无来源" | 补齐设计或回 /rust-analyze-req 澄清，重新执行覆盖校验后再次确认 |
| "取消"/"不做了" | 结束流程 |

---

## Step 8: 生成任务（用户确认后）

用户确认技术方案后：

1. **保存方案文档**（中等/复杂需求）：`docs/design/{YYYYMMDD}_{中文模块名}_技术.md`
2. **生成任务清单**：确认需求覆盖校验已通过（未覆盖 0）后，调用 /rust-task 创建任务（携带需求条目索引与覆盖对照）
3. **开始开发**：调用 /rust-milestone 按里程碑逐个迭代（迁移 → 实体 → 领域模型 → 仓储 → 用例 → Handler）
4. **开发完成**：调用 /rust-review 自检（由 /rust-milestone 里程碑五驱动）

**同步更新任务文档**：
- 标记“方案确认”状态为已完成
- 更新“下一步指令”为进入任务拆分

---

## 注意事项

1. **前置检查** - 确保阶段一需求已确认，复杂域领域模型已确认
2. **参考现有** - 设计前先看项目已有实现，保持风格一致
3. **命名规范** - 严格遵循 [rust-common](../rust-common/SKILL.md) 命名规范
4. **不要过度设计** - 简单 CRUD 不要引入 DDD 聚合/事件
5. **覆盖门禁** - 需求覆盖未达 100% 时禁止确认方案与拆分任务，缺口必须由用户决策
6. **确认再开发** - 方案确认前禁止创建/修改任何代码文件
