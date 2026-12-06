---
name: rust-gen-test
description: 生成单元测试和集成测试代码。为领域模型生成单元测试、为用例生成 mock 测试、为完整流程生成集成测试。用于提高测试覆盖率。
---

# 生成测试代码（Rust）

## 适用场景

- 为领域模型（聚合/值对象）生成单元测试
- 为用例（service）生成 mock 测试
- 为完整接口流程生成集成测试
- 提高测试覆盖率

---

## 测试类型选择

| 类型 | 场景 | 特点 |
|------|------|------|
| 单元测试 | 领域模型规则、值对象校验、状态机 | 快速、无依赖 |
| 服务测试 | 用例编排（mock 仓储） | mockall 模拟外部依赖 |
| 集成测试 | 完整接口 + 真实数据库 | 慢、覆盖全链路 |

**建议**：核心业务逻辑用单元测试（重点），关键流程用集成测试。

---

## 测试框架

| 框架 | 用途 | Cargo.toml |
|------|------|------------|
| 内置 `#[test]` | 单元测试 | 内置 |
| `#[tokio::test]` | 异步测试 | `tokio = { features = ["macros", "rt-multi-thread"] }` |
| `mockall` | Mock 仓储/外部依赖 | `[dev-dependencies] mockall = "0.13"` |
| `assert_cmd` | CLI 测试 | `[dev-dependencies] assert_cmd = "2"` |
| `tower::ServiceExt` | Handler 测试 | `tower = { features = ["util"] }` |
| `insta` | 快照测试 | `[dev-dependencies] insta = "1"` |

---

## 前置检查

生成测试前，先确认任务文档：
- 全流程任务文档存在
- “代码审查”已完成
- 读取「需求追溯矩阵」，提取本次测试范围的需求 ID（FR/BR/AC）
- 将“生成测试”状态标记为进行中

---

## 测试模板

- [领域模型测试模板](templates/model-test.md)
- [服务测试模板](templates/service-test.md)
- [集成测试模板](templates/integration-test.md)

---

## 测试命名规范

```
方法名_场景_预期结果

示例：
- place_Success
- cancel_PendingStatus_Success
- cancel_PaidStatus_ReturnsError
- quantity_new_Zero_ReturnsError
```

---

## 需求追溯

- 按需求追溯矩阵提取本次范围的需求 ID，每个 `FR`/`BR` 至少一个测试用例
- 用例注释标注覆盖的需求 ID：`// 覆盖 FR-001、BR-002`
- 测试通过后将用例名回写矩阵「测试/验证」列，状态更新为「已验证」
- 无法覆盖的需求列入缺口，反馈 /rust-milestone 与 /rust-review，禁止静默忽略

---

## 测试原则

1. **单一职责** - 每个测试只测一个场景
2. **独立性** - 测试之间互不依赖
3. **可重复** - 多次运行结果一致
4. **自验证** - 测试自动判断通过/失败
5. **及时性** - 与代码同步编写

---

## 测试覆盖要求

| 层级 | 覆盖要求 |
|------|----------|
| 领域模型（规则/状态机/值对象校验） | 100% 核心规则 |
| 用例（service） | 主要成功/失败路径 |
| Handler | 主要接口 80% |
| Utils/工具 | 100% |

### 必测场景

- **边界条件**：空集合、零值、最大值、可选字段 None
- **错误路径**：非法状态流转、校验失败、仓储错误
- **状态机**：每个合法流转 + 非法流转
- **事务**：中途失败是否回滚（集成测试）

---

## 运行测试

```bash
# 全部测试
cargo test

# 指定模块测试
cargo test --features order

# 带输出
cargo test -- --nocapture

# 覆盖率（可选）
cargo install cargo-tarpaulin
cargo tarpaulin --out html
```

---

## 同步任务文档

- 产物清单记录测试代码路径或测试报告路径
- 更新需求追溯矩阵的「测试/验证」与状态列
- 流程状态总览标记“生成测试”为已完成
- 更新下一步指令为“运行测试并记录结果”

---

## 注意事项

1. **Mock 外部依赖** - 数据库、外部 API（mockall）
2. **测试边界条件** - None、空集合、边界值
3. **测试异常场景** - 领域错误、系统错误
4. **保持测试简洁** - 避免测试代码过于复杂
5. **异步测试** - 必须使用 `#[tokio::test]`，禁止在同步测试中 `.await`
6. **需求可追溯** - 测试用例标注需求 ID，并回写需求追溯矩阵

---

## 相关模板

- 单元测试模板：见 [领域模型测试模板](templates/model-test.md) / [服务测试模板](templates/service-test.md)
- [集成测试模板](templates/integration-test.md)
