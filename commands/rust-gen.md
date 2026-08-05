---
description: 代码生成统一入口。生成 SeaORM 实体/枚举、领域模型、仓储、用例、Handler、DTO 等代码骨架。用于方案确认后按任务顺序生成代码。
skill: rust-gen
---

```
/rust-gen entity     - 生成 SeaORM 实体与枚举
/rust-gen model      - 生成领域模型（聚合/实体/值对象/错误）
/rust-gen repo       - 生成仓储 trait 与 SeaORM 实现
/rust-gen service    - 生成用例函数
/rust-gen handler    - 生成 Axum Handler
/rust-gen dto        - 生成请求/响应 DTO
/rust-gen            - 自动模式（读取技术方案文档）
```
前置条件：技术方案已确认，任务清单已拆分。生成的是代码骨架，业务逻辑仍需手动实现。
