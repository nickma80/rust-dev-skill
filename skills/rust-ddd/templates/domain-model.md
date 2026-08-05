# {功能名称}领域模型

**创建时间**：{YYYY-MM-DD}
**功能模块**：{模块名称}
**文档类型**：DDD 业务建模
**文档版本**：v1.0
**关联需求文档**：`docs/req/{YYYYMMDD}_{中文模块名}_需求.md`

## 1. 限界上下文

### 1.1 上下文划分

| 上下文 | 职责 | 依赖的上下文 |
|--------|------|--------------|
| {上下文A} | {核心职责描述} | - |
| {上下文B} | {核心职责描述} | {上下文A} |

### 1.2 上下文映射图

```mermaid
graph LR
    subgraph {上下文A}
        Agg1[聚合1]
    end
    subgraph {上下文B}
        Agg2[聚合2]
    end
    Agg1 -- 领域事件 --> Agg2
```

## 2. 核心领域模型

### 2.1 {聚合A}

**聚合根**：{实体名}
**职责**：{一句话描述}
**一致性边界**：{该聚合保证的不变量}

#### 组成结构

```
{聚合A}
├── {聚合根实体}
├── {从属实体1}
├── {值对象1}
└── {值对象2}
```

#### 实体与值对象

| 类型 | 名称 | 关键字段/约束 | 说明 |
|------|------|---------------|------|
| 实体 | {名称} | {字段列表} | {职责} |
| 值对象 | {名称} | {构造约束} | {职责} |

#### 不变量与业务规则

- {规则1：例如「订单总额 = 所有行项金额之和」}
- {规则2：例如「取消订单仅限待付款状态」}

#### 状态机

```mermaid
stateDiagram-v2
    [*] --> Pending
    Pending --> Paid: pay()
    Pending --> Cancelled: cancel()
    Paid --> Shipped: ship()
    Shipped --> Completed: complete()
    Cancelled --> [*]
    Completed --> [*]
```

#### 命令方法

| 方法 | 入参 | 返回值 | 触发的事件 |
|------|------|--------|-----------|
| `{command}()` | {参数} | `Result<(), {Entity}Error>` | `{Event}` |
| `{command}()` | {参数} | `Result<Self, {Entity}Error>` | - |

## 3. 领域事件

| 事件 | 触发命令 | 携带数据 | 订阅方 |
|------|----------|----------|--------|
| `{EventName}` | `{command}()` | {字段} | {上下文/模块} |

```rust
#[derive(Debug, Clone)]
pub enum {Aggregate}Event {
    {EventName} {
        {aggregate}_id: {Aggregate}Id,
        // ...
    },
}
```

## 4. 仓储抽象

```rust
#[async_trait::async_trait]
pub trait {Aggregate}Repository: Send + Sync {
    async fn find_by_id(&self, id: {Aggregate}Id) -> Result<Option<{Aggregate}>, {Aggregate}Error>;
    async fn save(&self, {aggregate}: &{Aggregate}) -> Result<(), {Aggregate}Error>;
}
```

### 仓储方法清单

| 方法 | 说明 | 事务需求 |
|------|------|----------|
| `find_by_id` | 按 ID 加载聚合 | 无 |
| `save` | 保存聚合（含内部实体） | 是（多表） |

## 5. 领域错误

```rust
#[derive(thiserror::Error, Debug)]
pub enum {Aggregate}Error {
    #[error("...")]
    {Variant} { ... },
}
```

| 错误变体 | 触发场景 |
|----------|----------|
| `{Variant}` | {场景描述} |

## 6. 边界与约定

### 聚合间协作方式

| 场景 | 方式 | 说明 |
|------|------|------|
| {场景A} | 领域事件 | 异步响应，不直接依赖 |
| {场景B} | 应用服务编排 | 跨聚合用例，事务在应用层 |

### 明确不做（Non-Goals）

- {本上下文不负责的业务}

---

## 确认清单

- [ ] 限界上下文划分是否合理？
- [ ] 聚合边界与不变量是否准确？
- [ ] 状态机是否覆盖全部业务流转？
- [ ] 领域事件是否完整（含订阅方）？
- [ ] 仓储方法是否满足全部用例需求？
- [ ] 领域错误是否覆盖所有失败模式？
