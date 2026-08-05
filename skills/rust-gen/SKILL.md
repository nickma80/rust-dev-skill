---
name: rust-gen
description: 代码生成统一入口。生成 SeaORM 实体/枚举、领域模型、仓储、用例、Handler、DTO 等代码骨架。用于方案确认后按任务顺序生成代码。
---

# 代码生成（Rust）

> 统一入口，根据技术方案生成不同类型的代码骨架。业务逻辑仍需手动实现。

## 使用方式

```
/rust-gen entity     - 生成 SeaORM 实体与枚举
/rust-gen model      - 生成领域模型（聚合/实体/值对象/错误）
/rust-gen repo       - 生成仓储 trait 与 SeaORM 实现
/rust-gen service    - 生成用例函数
/rust-gen handler    - 生成 Axum Handler
/rust-gen dto        - 生成请求/响应 DTO
/rust-gen            - 自动模式（读取技术方案文档）
```

---

## 前置检查

- 全流程任务文档已创建并可追溯
- 技术方案已确认且路径已记录在产物清单
- 任务清单已拆分并确认
- 数据库迁移已完成（涉及数据库时）

**未满足前置条件时**：先补文档/确认流程，禁止生成代码。

---

## 自动模式

当存在技术方案文档时，直接执行 `/rust-gen`，自动：
1. 从任务文档的产物清单读取技术方案路径
2. 提取表结构、实体、接口等信息
3. 按顺序生成：Entity/枚举 → 领域模型 → 仓储 → 用例 → Handler → DTO

同步更新任务文档：
- 流程状态总览标记“代码开发”为进行中/已完成
- 产物清单记录生成代码清单或路径
- 更新下一步指令为“业务开发”

**注意**：自动模式生成的是代码骨架，业务逻辑仍需手动实现。

---

## 1. 生成实体与枚举 (`/rust-gen entity`)

### 输入参数

| 参数 | 必填 | 说明 | 示例 |
|------|------|------|------|
| 表名 | 是 | 小写下划线（复数） | `orders` |
| 实体名 | 是 | UpperCamelCase 单数 | `Order` |
| 模块名 | 是 | 小写下划线 | `order` |
| 字段列表 | 是 | 字段名+类型+约束 | 见模板 |
| 枚举字段 | 否 | 状态/类型枚举列 | `status` |

### 生成文件清单

```
src/features/{module}/
├── entity.rs        # SeaORM 实体（或 infrastructure 层）
└── enums.rs         # 枚举（DeriveActiveEnum）
```

### 代码模板

- [Entity 模板](templates/entity.md)
- [枚举模板](templates/enum.md)

---

## 2. 生成领域模型 (`/rust-gen model`)

### 输入参数

| 参数 | 必填 | 说明 | 示例 |
|------|------|------|------|
| 实体名 | 是 | 领域聚合/实体名 | `Order` |
| 值对象 | 否 | 列表 | `OrderId, Money, Quantity` |
| 领域错误 | 是 | 错误变体列表 | 见领域模型文档 |

### 生成文件清单

```
src/features/{module}/
├── model.rs        # 聚合/实体/值对象（零框架依赖）
└── error.rs        # 领域错误（thiserror）
```

### 代码模板

- [领域模型模板](templates/model.md)
- [错误类型模板](templates/error.md)

---

## 3. 生成仓储 (`/rust-gen repo`)

### 输入参数

| 参数 | 必填 | 说明 | 示例 |
|------|------|------|------|
| 实体名 | 是 | | `Order` |
| 表名 | 是 | | `orders` |
| 仓储方法 | 是 | 方法列表 | `find_by_id, save` |

### 生成文件清单

```
src/features/{module}/repository.rs                 # 仓储 trait
src/infrastructure/persistence/{module}_repo.rs     # SeaORM 实现
```

### 代码模板

- [仓储模板](templates/repository.md)

---

## 4. 生成用例 (`/rust-gen service`)

### 输入参数

| 参数 | 必填 | 说明 | 示例 |
|------|------|------|------|
| 用例名 | 是 | `{动作}_{实体}` | `create_order` |
| 实体名 | 是 | | `Order` |

### 代码模板

- [用例模板](templates/service.md)

---

## 5. 生成 Handler (`/rust-gen handler`)

### 输入参数

| 参数 | 必填 | 说明 | 示例 |
|------|------|------|------|
| 模块名 | 是 | | `order` |
| 接口列表 | 是 | 方法+路径+功能 | 见技术方案 |

### 代码模板

- [Handler 模板](templates/handler.md)

---

## 6. 生成 DTO (`/rust-gen dto`)

### 输入参数

| 参数 | 必填 | 说明 | 示例 |
|------|------|------|------|
| 实体名 | 是 | | `Order` |
| 请求类型 | 否 | Create/Update/Query | |
| 响应类型 | 是 | | `OrderResponse` |

### 代码模板

- [DTO 模板](templates/dto.md)

---

## 自检清单

- [ ] 命名符合 rust-common 命名规范
- [ ] 实体与迁移文件表结构一致
- [ ] 枚举列使用 DeriveActiveEnum（非 String）
- [ ] 领域模型零框架依赖
- [ ] 仓储 trait 与实现分离
- [ ] DTO 有 validator 校验
- [ ] 错误类型完整（thiserror + 统一响应）
- [ ] 通用字段完整（created_at/updated_at）

---

## 详细模板文件

| 模板 | 文件 | 说明 |
|------|------|------|
| SeaORM 实体 | [entity.md](templates/entity.md) | 实体、字段、关系 |
| 枚举 | [enum.md](templates/enum.md) | DeriveActiveEnum |
| 领域模型 | [model.md](templates/model.md) | 聚合/实体/值对象 |
| 领域错误 | [error.md](templates/error.md) | thiserror 枚举 |
| 仓储 | [repository.md](templates/repository.md) | trait + 实现 |
| 用例 | [service.md](templates/service.md) | 文件即用例 |
| Handler | [handler.md](templates/handler.md) | Axum 接口层 |
| DTO | [dto.md](templates/dto.md) | 请求/响应对象 |

---

## 命名规范详细说明

| 类型 | 规则 | 示例 |
|------|------|------|
| 模块/目录 | 小写下划线 | `features/order/` |
| 结构体/枚举 | UpperCamelCase | `Order`、`OrderStatus` |
| 函数/方法 | snake_case | `create_order` |
| 常量 | 大写下划线 | `MAX_PAGE_SIZE` |
| 表名 | 小写下划线复数 | `orders` |
| 字段 | 小写下划线 | `order_no` |
| 仓储 trait | `{Entity}Repository` | `OrderRepository` |
| 用例函数 | `{动作}_{实体}` | `create_order` |
