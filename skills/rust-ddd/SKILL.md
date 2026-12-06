---
name: rust-ddd
description: DDD 业务建模。识别限界上下文、聚合、实体、值对象、领域事件与仓储抽象，输出领域模型文档。用于需求确认后、技术方案设计前，或需求文档中包含复杂业务规则时。
---

# DDD 业务建模

> **前置条件**：需求分析文档已确认（/rust-analyze-req），全流程任务文档已创建
> **目标**：将业务需求转化为领域模型，明确业务规则的归属与聚合边界
> **产出**：领域模型文档（Mermaid 领域图），供技术方案设计与代码生成使用
> **触发时机**：需求涉及复杂业务规则、状态流转、跨实体不变量时；简单 CRUD 可跳过本技能

---

## 执行流程

```
Step 0: 校验任务文档 → Step 1: 划分限界上下文 → Step 2: 识别聚合/实体/值对象
→ Step 3: 建模业务规则（命令方法 + 不变量）→ Step 4: 设计领域事件 → Step 5: 定义仓储抽象
→ Step 6: 输出领域模型文档 → Step 7: 用户确认
```

---

## Step 0: 校验任务文档

- 确认全流程任务文档存在
- 将“业务建模”阶段标记为进行中
- 若需求为简单 CRUD（无状态流转、无不变量），可跳过本技能直接进入技术方案设计

---

## Step 1: 划分限界上下文

从需求文档中识别业务域的高层划分：

| 问题 | 答案 |
|------|------|
| 业务分为哪几个独立域？ | 如：订单域、库存域、支付域、用户域 |
| 哪些概念在不同域中含义不同？ | 如「订单」在订单域与物流域含义不同 |
| 域之间如何协作？ | 领域事件 / 应用服务编排 |

**输出**：限界上下文列表 + 上下文映射图（Mermaid）。

```mermaid
graph LR
    subgraph 订单上下文
        OrderAgg[订单聚合]
    end
    subgraph 库存上下文
        StockAgg[库存聚合]
    end
    subgraph 支付上下文
        PayAgg[支付聚合]
    end
    OrderAgg -- 领域事件:OrderPlaced --> StockAgg
    OrderAgg -- 领域事件:OrderPlaced --> PayAgg
```

**规模建议**：
- 单体小项目：1-2 个上下文即可，禁止过度拆分
- 大项目：按团队/业务域拆分，一个上下文一个 crate

---

## Step 2: 识别聚合、实体、值对象

### 识别方法

| 问题 | 识别结果 |
|------|----------|
| 有唯一标识、可独立变化、有生命周期 | 实体（Entity） |
| 无唯一标识、靠值相等、不可变 | 值对象（Value Object） |
| 实体与其从属实体组成一致性边界 | 聚合（Aggregate） |
| 只有一个实体的简单聚合 | 聚合根就是该实体 |

### 判断规则

1. **聚合边界 = 事务边界**：聚合内的修改在一个事务中完成
2. **外部只能引用聚合根**：禁止外部直接修改聚合内部实体
3. **值对象必须不可变**：构造时校验，禁止公开可变字段
4. **不要过度建模**：简单增删改查用普通实体，不需要聚合

### 输出

```
订单聚合（OrderAggregate）
├── 订单（聚合根，实体）Order
├── 订单行项（实体）OrderItem
├── 金额（值对象）Money { amount, currency }
├── 数量（值对象）Quantity(u32)
├── 订单号（值对象）OrderNo(String)
└── 状态（枚举）OrderStatus
```

---

## Step 3: 建模业务规则（命令方法 + 不变量）

**核心原则：所有权即封装。** 聚合字段私有，业务规则以命令方法实现，`&mut self` 保证单写者，不变量由编译器强制。

### 建模步骤

1. 从需求中提取**业务规则**（如：只能取消待付款的订单；库存不足不能下单）
2. 将规则转化为聚合的**命令方法**（如：`place()`、`cancel()`、`pay()`）
3. 命令方法签名：入参为所需数据，返回 `Result<(), 模块Error>`
4. 状态流转用枚举 + 命令方法，非法流转返回错误

```rust
pub struct Order {
    id: OrderId,
    customer_id: CustomerId,
    status: OrderStatus,
    items: Vec<OrderItem>,
    total: Money,
}

impl Order {
    /// 下单：校验商品与金额后创建订单
    pub fn place(customer_id: CustomerId, items: Vec<OrderItem>) -> Result<Self, OrderError> {
        if items.is_empty() {
            return Err(OrderError::EmptyItems);
        }
        let total = Self::calculate_total(&items)?;
        Ok(Self {
            id: OrderId::new(),
            customer_id,
            status: OrderStatus::Pending,
            items,
            total,
        })
    }

    /// 取消：仅待付款可取消
    pub fn cancel(&mut self) -> Result<(), OrderError> {
        match self.status {
            OrderStatus::Pending => {
                self.status = OrderStatus::Cancelled;
                Ok(())
            }
            ref s => Err(OrderError::InvalidTransition { from: s.clone(), to: OrderStatus::Cancelled }),
        }
    }
}
```

### 业务规则检查清单

- [ ] 每个不变量是否归属正确的聚合？
- [ ] 是否有跨聚合的不变量需要领域服务协调？
- [ ] 状态流转是否用枚举 + 命令方法表达？
- [ ] 业务规则是否返回领域错误而非 panic？

> **追溯要求**：业务规则必须继承需求文档的 `BR-xxx` 编号；发现未编号规则时，先回填需求文档（第 3/6.4 章 + 第 11 章索引）再建模，详见 [需求追溯规范](../rust-common/references/traceability.md)。

---

## Step 4: 设计领域事件

**何时需要领域事件**：一个聚合的操作，其他聚合/外部系统需要响应时。

```rust
#[derive(Debug, Clone)]
pub enum OrderEvent {
    OrderPlaced {
        order_id: OrderId,
        customer_id: CustomerId,
        items: Vec<OrderItem>,
    },
    OrderCancelled {
        order_id: OrderId,
        reason: String,
    },
    OrderPaid {
        order_id: OrderId,
        amount: Money,
    },
}
```

### 事件收集模式

```rust
impl Order {
    events: Vec<OrderEvent>,

    pub fn place(...) -> Result<Self, OrderError> {
        let mut order = Self { ... };
        order.events.push(OrderEvent::OrderPlaced { ... });
        Ok(order)
    }

    /// 用例处理器在保存后调用
    pub fn take_events(&mut self) -> Vec<OrderEvent> {
        std::mem::take(&mut self.events)
    }
}
```

### 设计要点

- 事件名用**过去时**（`OrderPlaced`、`OrderPaid`）
- 事件携带聚合根 ID 与必要数据，不携带整个聚合
- 聚合不感知事件总线，只收集事件

---

## Step 5: 定义仓储抽象

领域层定义仓储 trait，基础设施层实现。领域代码不依赖 SeaORM。

```rust
// 领域层（domain 模块）
#[async_trait::async_trait]
pub trait OrderRepository: Send + Sync {
    async fn find_by_id(&self, id: OrderId) -> Result<Option<Order>, OrderError>;
    async fn save(&self, order: &Order) -> Result<(), OrderError>;
}

// 基础设施层（infrastructure 模块）
pub struct SeaOrderRepository {
    db: DatabaseConnection,
}

#[async_trait::async_trait]
impl OrderRepository for SeaOrderRepository {
    async fn find_by_id(&self, id: OrderId) -> Result<Option<Order>, OrderError> {
        // 查询 DB 行 → reconstitute 领域对象
        // 见 rust-database 技能
    }
    async fn save(&self, order: &Order) -> Result<(), OrderError> {
        // 领域对象 → DB 行 → 持久化
    }
}
```

### 仓储规范

- 仓储接口按**聚合**划分（一个聚合一个仓储）
- 仓储方法用领域语言命名（`find_by_id`、`save`）
- `reconstitute()` 从 DB 行重建领域对象（信任已持久化数据，不重复校验、不产生事件）

---

## Step 6: 输出领域模型文档

使用模板输出领域模型文档：[领域模型模板](templates/domain-model.md)

**保存位置**：`docs/domain/{YYYYMMDD}_{中文模块名}_领域模型.md`

**必须包含**：
- 限界上下文与上下文映射图
- 聚合/实体/值对象清单（含职责说明）
- 聚合内的不变量与业务规则
- 命令方法签名与状态机（Mermaid stateDiagram）
- 领域事件清单
- 仓储抽象接口
- **需求-领域映射（FR/BR → 聚合/命令方法/领域事件/仓储）**

**追溯校验（确认前必须通过）**：
- 需求文档第 11 章中的全部 `BR` 均已映射归属，无无归属规则
- 相关 `FR` 均已映射到领域承载点
- 未映射规则必须回需求文档回填编号或补充建模，**未完成不得请求确认**

**同步更新任务文档**：
- 产物清单记录领域模型文档路径
- 上下文快照记录关键领域约束
- 更新下一步指令为“技术方案设计”

---

## Step 7: 用户确认

### 确认话术

```
以上是领域模型设计，请确认：
1. 限界上下文划分是否合理？
2. 聚合边界与业务规则归属是否正确？
3. 是否有遗漏的业务规则或状态流转？
4. 需求-领域映射是否覆盖全部 BR 与相关 FR（无无归属规则）？

确认后我将进入技术方案设计（/rust-analyze-design）。
```

### 用户反馈处理

| 反馈 | 处理 |
|------|------|
| 确认 | 进入技术方案设计 |
| 需要调整 | 更新领域模型文档，再次确认 |

---

## 深度参考

| 文件 | 使用时机 |
|------|----------|
| [references/building-blocks.md](references/building-blocks.md) | 聚合/实体/值对象/领域事件/仓储的完整代码示例与要点 |
| [references/anti-patterns.md](references/anti-patterns.md) | 审查领域模型：贫血模型、上帝服务、泄漏 DB 类型 |

## 跨引用

| 场景 | 引用 |
|------|------|
| 需求文档 | rust-analyze-req |
| 需求追溯规范（ID/矩阵/门禁） | rust-common → references/traceability.md |
| 领域类型与错误设计 | rust-common → references/errors.md |
| 仓储实现（SeaORM） | rust-database |
| 项目结构（VSA、crate 划分） | rust-analyze-design |
| 测试策略 | rust-gen-test |
