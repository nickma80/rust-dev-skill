# {功能名称}技术方案

**创建时间**：{YYYY-MM-DD}
**功能模块**：{模块名称}
**应用类型**：{Web API / TUI / CLI / 库}
**文档类型**：技术方案设计
**文档版本**：v1.0
**关联需求文档**：`docs/req/{YYYYMMDD}_{中文模块名}_需求.md`
**关联领域模型**：`docs/domain/{YYYYMMDD}_{中文模块名}_领域模型.md`（如有）

## 1. 架构设计

### 1.1 应用类型与技术栈

| 项 | 选择 | 说明 |
|----|------|------|
| 应用类型 | {Web API / TUI / CLI / 库} | |
| Web 框架 | {axum} | |
| ORM | {sea-orm} | 基于 sqlx |
| 异步运行时 | {tokio} | |
| 错误处理 | {thiserror + anyhow} | 领域层 thiserror，应用层 anyhow |
| 日志 | {tracing} | |
| 配置 | {config / figment / dotenvy} | |

### 1.2 架构模式

{纵向切片 VSA / 组件化 / 扁平结构} + {DDD（复杂域）}

```mermaid
graph TD
    Router[router.rs] --> Handler[handler.rs]
    Handler --> Service[service.rs 用例]
    Service --> Domain[model.rs 领域模型]
    Service --> Repo[repository.rs 仓储 trait]
    Repo --> Infra[基础设施层: SeaORM 实现]
    Infra --> DB[(数据库)]
```

### 1.3 项目结构

```
{完整的目标代码结构，参照 rust-analyze-design 约定}
```

### 1.4 Cargo 配置

- 项目形式：{单 crate / workspace}
- 关键依赖及版本：{crate 名称 + 版本要求}

## 2. 数据库设计（SeaORM）

### 2.1 表结构

#### 2.1.1 表：{表名}

| 字段名 | 类型 | 允许空 | 默认值 | 说明 |
|--------|------|--------|--------|------|
| id | BIGINT UNSIGNED | 否 | AUTO_INCREMENT | 主键 |
| {字段} | {类型} | {是/否} | {默认} | {说明} |
| created_at | DATETIME | 否 | CURRENT_TIMESTAMP | 创建时间 |
| updated_at | DATETIME | 否 | ON UPDATE | 更新时间 |

**索引**：
- `idx_{表}_{字段}`：{字段}（{用途}）

#### 2.1.2 表：{表名}
{同上格式}

### 2.2 枚举设计

```rust
#[derive(Debug, Clone, PartialEq, Eq, EnumIter, DeriveActiveEnum)]
#[sea_orm(rs_type = "String", db_type = "String(Some(16))")]
pub enum {Entity}{Status} {
    #[sea_orm(string_value = "{value}")]
    {Variant},
}
```

### 2.3 关系设计

| 关系 | 表A | 表B | 关联字段 | 类型 |
|------|-----|-----|----------|------|
| 一对多 | orders | order_items | order_id | HasMany |

### 2.4 数据库版本迁移计划

- 使用 sea-orm-cli 迁移：`sea-orm-cli migrate init`、`migrate generate`、`migrate up`
- 迁移文件列表：
  - `m20250101_000001_create_{table}.rs`

## 3. 接口设计（Web API）

### 3.1 接口清单

| 方法 | 路径 | 功能 | 请求体 | 响应 |
|------|------|------|--------|------|
| GET | /api/v1/{module} | 列表查询 | Query | PageResult |
| GET | /api/v1/{module}/{id} | 详情 | - | 详情 DTO |
| POST | /api/v1/{module} | 创建 | 创建 DTO | 详情 DTO |
| PUT | /api/v1/{module}/{id} | 更新 | 更新 DTO | 详情 DTO |
| DELETE | /api/v1/{module}/{id} | 删除 | - | 无 |

### 3.2 接口详情示例

#### 创建{实体}

**请求**

```json
{
  "field1": "value1",
  "field2": 100
}
```

**成功响应**

```json
{
  "code": 0,
  "message": "成功",
  "data": {
    "id": 1,
    "field1": "value1"
  }
}
```

**失败响应**

| 错误码 | 场景 | 消息 |
|--------|------|------|
| 20001 | 重复创建 | {实体}已存在 |

## 4. 领域模型映射（DDD）

### 4.1 领域对象 ↔ 数据库行映射

| 领域对象 | 数据库表 | 映射方式 |
|----------|----------|----------|
| {Order} | orders | 仓储层 reconstitute() |

### 4.2 事务边界

| 用例 | 涉及表 | 事务 |
|------|--------|------|
| {创建订单} | orders, order_items, inventory | 是 |

## 5. 错误处理与响应

- 领域错误：{Entity}Error（thiserror），见领域模型文档
- 应用错误：AppError（anyhow 包装）→ IntoResponse
- 统一响应：ApiResponse{code, message, data}
- 错误码分配：
  - {模块}业务错误码段：{起始}-{结束}，如 30000-30999

## 6. 测试计划

| 类型 | 覆盖内容 | 工具 |
|------|----------|------|
| 单元测试 | 领域模型规则、错误路径 | cargo test |
| 服务测试 | 用例编排（mock 仓储） | mockall |
| 集成测试 | 完整接口 + 真实数据库 | axum::test + sea-orm |

## 7. 部署方案（如有）

- 部署方式：{Docker / 裸机}
- 关键环境变量：
  - `APP_DB_URL`：数据库连接串
  - `APP_LOG_LEVEL`：日志级别
- 健康检查：{GET /health}

## 8. 风险与依赖

| 风险/依赖 | 影响 | 应对 |
|-----------|------|------|
| {依赖的库或服务} | {影响} | {应对措施} |

## 9. 需求覆盖对照（追溯）

> 本节将需求文档第 11 章全部需求条目（FR/BR/NFR/AC）映射到技术承载点；覆盖未达 100% 或存在无来源设计时禁止确认方案。

| 需求ID | 摘要 | 承载设计（表/接口/领域对象/模块） | 覆盖说明 |
|--------|------|-----------------------------------|----------|
| FR-001 | {功能点摘要} | {表/接口/模块} | {说明} |
| BR-001 | {规则摘要} | {领域方法/校验位置} | {说明} |
| NFR-001 | {需求摘要} | {索引/配置/中间件} | {说明} |
| AC-001 | {验收摘要} | {测试计划/验证方式} | {说明} |

**覆盖统计**：需求总数 {n}（FR {a} / BR {b} / NFR {c} / AC {d}）；已覆盖 {x}；未覆盖 {y}

---

## 变更记录

| 日期 | 变更内容 | 原因 |
|------|----------|------|
| {YYYY-MM-DD} | {变更内容} | {原因} |

---

## 确认清单

- [ ] 需求覆盖对照是否 100%（无遗漏需求、无无源设计）？
- [ ] 应用类型与架构选择合理？
- [ ] 表结构与字段完整？
- [ ] 枚举与状态设计正确？
- [ ] 接口清单完整？
- [ ] 事务边界清晰？
- [ ] 错误码分配合理？
- [ ] 迁移计划可行？
- [ ] 测试计划覆盖核心逻辑？
