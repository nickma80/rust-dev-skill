---
description: 里程碑迭代开发执行器。按照任务文档中的阶段（里程碑）逐个实现功能，每个里程碑完成生成测试（/rust-gen-test）、代码审查（/rust-review），测试与审查通过后提交 Git（一个里程碑一次提交），再进入下一个里程碑。用于任务拆分后开始开发时。
skill: rust-milestone
---

```
/rust-milestone            # 自动定位并执行当前里程碑（完成一个暂停询问）
/rust-milestone next       # 继续下一个里程碑
/rust-milestone all        # 连续执行全部里程碑（每个里程碑仍走完整质量门禁 + 提交）
/rust-milestone status     # 仅汇总各里程碑完成状态
/rust-milestone run 阶段X  # 执行指定里程碑
```

前置条件：全流程任务文档已创建，任务清单已拆分（/rust-task），技术方案已确认。

每个里程碑的执行闭环：
1. **实现里程碑**：阶段一（数据库与基础设施）→ /rust-database；阶段二~四（领域/DTO/用例与接口）→ /rust-gen；阶段五（测试与质量保证）→ /rust-review + /rust-gen-test
2. **质量门禁**：生成测试（/rust-gen-test）→ 代码审查（/rust-review）→ 对照需求追溯矩阵核对本里程碑覆盖需求无缺口 → 修复至 `cargo check` 无错误、`cargo test` 全绿、审查通过
3. **提交 Git**：`git commit -m "feat: {中文模块名} {里程碑名称}"`，**一个里程碑一次提交**
4. **进入下一个里程碑**：测试与审查未通过前禁止提交；提交完成后才进入下一个里程碑
5. **全部完成**：全量核对需求追溯矩阵（未覆盖 = 0），按验收标准（AC）逐项验收并输出覆盖报告
