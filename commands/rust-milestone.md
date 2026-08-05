---
description: 里程碑迭代开发执行器。按照任务文档中的阶段（里程碑）逐个实现功能，每个里程碑迭代调用对应开发技能（数据库建模、代码生成、测试生成、代码审查）。用于任务拆分后开始开发时。
skill: rust-milestone
---

```
/rust-milestone            # 自动定位并执行当前里程碑（完成一个暂停询问）
/rust-milestone next       # 继续下一个里程碑
/rust-milestone all        # 连续执行全部里程碑（不暂停）
/rust-milestone status     # 仅汇总各里程碑完成状态
/rust-milestone run 阶段X  # 执行指定里程碑
```

前置条件：全流程任务文档已创建，任务清单已拆分（/rust-task），技术方案已确认。
里程碑映射：阶段一（数据库与基础设施）→ /rust-database；阶段二~四（领域/DTO/用例与接口）→ /rust-gen；阶段五（测试与质量保证）→ /rust-review + /rust-gen-test。
