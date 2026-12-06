# Rust 应用开发标准流程技能集

一套面向 **Rust 生态**的端到端应用开发流程技能集（Skill Set），综合了项目开发流程体系（命令 + 技能 + 模板 + 文档驱动）与 Rust 生态最佳实践（async、errors、ownership、DDD、SeaORM）。全部命令、技能与产出文档均使用中文。

## 核心流程

```
rust-analyze-req（需求分析）→ rust-ddd（DDD 业务建模，仅复杂域）→ rust-analyze-design（技术方案设计）
→ rust-task（开发计划/任务拆分）→ rust-milestone（里程碑迭代开发）→ rust-deploy（容器部署）
```

- 简单 CRUD 可跳过 rust-ddd，需求确认后直接进入技术方案设计
- rust-milestone 是代码开发执行器：按里程碑（数据库与基础设施 → 领域与数据访问层 → DTO → 用例与接口 → 测试与质量保证）逐个迭代；每个里程碑完成经「需求覆盖核对 + /rust-gen-test 生成测试 + /rust-review 代码审查 + cargo test 全绿」质量门禁后提交 Git（一个里程碑一次提交），再进入下一个

## 命令一览

### 主线流程

| 命令 | 阶段 | 用途 |
|------|------|------|
| /rust-analyze-req | 阶段一 | 需求分析与确认（支持「已有 PRD」快速入口） |
| /rust-ddd | 阶段二（复杂域） | DDD 业务建模：限界上下文、聚合、事件、仓储抽象 |
| /rust-analyze-design | 阶段三 | 技术方案设计：架构选型、SeaORM 表设计、接口、代码结构 |
| /rust-task | 阶段四 | 开发计划：任务文档初始化、拆分、状态维护、恢复 |
| /rust-milestone | 阶段五 | 里程碑迭代开发：一个迭代一个里程碑，通过质量门禁（生成测试 + 代码审查）并提交 Git 后进入下一个 |
| /rust-deploy | 阶段六 | 容器部署：Dockerfile、docker-compose、Nginx |

### 里程碑内开发工具（由 /rust-milestone 调用）

| 命令 | 里程碑 | 用途 |
|------|--------|------|
| /rust-database · /rust-migrate | 里程碑一 | SeaORM 建模与迁移（统一入口） |
| /rust-gen | 里程碑二~四 | 代码生成：Entity/Domain/Repository/Service/Handler/DTO |
| /rust-gen-test · /rust-review | 每个里程碑（质量门禁） | 生成测试 + 代码审查；通过后才可提交 Git |

### 支撑命令

| 命令 | 用途 |
|------|------|
| /rust-common | Rust 公共规范：错误处理、异步、所有权、统一响应、命名 |
| /rust-fix | Bug 定位与修复（含 Rust 编译/运行时/异步错误表） |
| /rust-change | 需求变更评估与执行 |
| /rust-refactor | 代码重构与坏味道消除 |
| /rust-optimize | 持续优化与自我进化 |
| /rust-sync-doc | 基于 Git 提交同步文档并补测试 |
| /rust-resume | 中断后恢复开发 |

## 目录结构

```
rust-dev-skills/
├── CLAUDE.md            # 总索引：流程、命令/技能索引、全局约定、知识库引用
├── README.md            # 本文档
├── settings.json        # 技能启用配置
├── commands/            # 命令定义（17 个）
└── skills/              # 技能实现（18 个）
    ├── rust-common/     #   公共规范 + 6 个深度参考（错误/异步/所有权/响应/事务/追溯）
    ├── rust-ddd/        #   DDD 建模 + 领域模型模板 + 构造块/反模式参考
    ├── rust-analyze-req/ #  需求分析 + 需求文档模板（含领域概念初识）
    ├── rust-analyze-design/ # 技术方案 + 方案文档模板
    ├── rust-task/       #   任务管理 + 任务文档模板
    ├── rust-milestone/  #   里程碑迭代开发执行器
    ├── rust-database/   #   SeaORM 建模与迁移（统一入口）
    ├── rust-migrate/    #   数据库迁移深度规范
    ├── rust-gen/        #   代码生成 + 8 个代码模板
    ├── rust-gen-test/   #   测试生成 + 3 个测试模板
    ├── rust-review/     #   代码审查 + 审查报告模板
    ├── rust-deploy/     #   容器部署 + Docker/Compose 模板
    └── rust-{fix,change,refactor,optimize,sync-doc,resume}/  # 维护类技能
```

## 核心特性

- **需求追溯矩阵**：需求文档按 FR/BR/NFR/AC 编号并输出第 11 章索引，领域模型/技术方案给出覆盖对照，任务文档汇总追溯矩阵；覆盖率未达 100% 阻塞进入开发，里程碑与审查按矩阵校验，防止需求在阶段推进中丢失
- **DDD 贯穿**：需求文档含领域概念初识（统一语言/候选实体/状态机/规则归属），是 rust-ddd 的直接输入；领域层零框架依赖，`reconstitute()` 明确重建语义
- **SeaORM 一体化**：状态列强制 `DeriveActiveEnum`；数据库建模与迁移合并为统一入口（rust-database），表结构变更必须新增迁移文件
- **Rust 规范内嵌**：`Result`/`Option`/panic 决策表、跨 `.await` Send 规则、所有权即封装、tracing 结构化日志、配置文件优先于环境变量
- **里程碑迭代开发**：一个迭代实现一个里程碑；每个里程碑完成「生成测试 + 代码审查 + cargo test 全绿」质量门禁后提交 Git（一个里程碑一次提交），再进入下一个，支持中断恢复
- **支持多种应用类型**：Web API（Axum）、终端 TUI（Ratatui）、CLI（clap）、库（Library）、消息/任务消费者

## 使用方式

1. **需求开始**：`/rust-analyze-req` 创建任务文档并澄清需求（已有 PRD 时自动走快速入口）
2. **建模与方案**：复杂域先 `/rust-ddd`，再 `/rust-analyze-design`
3. **拆分任务**：`/rust-task` 生成任务清单
4. **迭代开发**：`/rust-milestone` 逐个实现里程碑（每个里程碑完成生成测试、代码审查、通过后提交 Git）
5. **部署上线**：`/rust-deploy` 生成容器部署配置

## 全局约定

- **配置文件优先于环境变量**：系统配置通过 `config/*.toml` 管理；环境变量仅用于敏感信息（密码/Token/密钥）与部署差异（端口/连接串）
- **文档驱动**：`docs/task/` 任务文档为唯一事实来源；需求、领域模型、技术方案均按日期命名归档
- **中文输出**：所有命令、技能、模板、文档均使用中文；代码注释中文，标识符遵循 Rust 命名规范

## 引用知识库

语言级深度知识按需引用 `D:\ws\ai\rust-skills`（rust-ownership、rust-errors、rust-async、rust-ddd、rust-architecture、rust-database、rust-tests、rust-tracing、rust-ci-deploy）。

## 许可

本项目为开发流程规范与技能定义，供个人与团队按需使用。
