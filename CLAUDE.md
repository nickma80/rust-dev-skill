# Rust 应用开发标准流程技能集

> 面向 Rust 生态的端到端应用开发流程技能集，综合项目开发流程体系与 Rust 生态最佳实践（async、errors、ownership、DDD 等）。

## 核心流程

```
rust-analyze-req（需求分析）→ rust-ddd（DDD 业务建模，仅复杂域）→ rust-analyze-design（技术方案设计）
→ rust-task（开发计划/任务拆分）→ rust-milestone（里程碑迭代开发）→ rust-deploy（容器部署）
```

> 说明：简单 CRUD（无状态流转、无跨实体不变量、单上下文）可跳过 rust-ddd，需求确认后直接进入 rust-analyze-design。
> rust-milestone 是代码开发执行器：内部按里程碑（数据库与基础设施 → 领域与数据访问层 → DTO → 用例与接口 → 测试与质量保证）逐个迭代，调用 rust-database / rust-gen 完成实现；每个里程碑完成经「需求覆盖核对 + /rust-gen-test 生成测试 + /rust-review 代码审查 + cargo test 全绿」质量门禁后提交 Git（一个里程碑一次提交），再进入下一个。

全程支撑：rust-common（公共规范）、rust-fix（Bug修复）、rust-change（需求变更）、rust-refactor（代码重构）、rust-optimize（持续优化）、rust-sync-doc（文档同步）、rust-resume（恢复开发）。

## 全局约定

### 配置管理：配置文件优先于环境变量

- **系统配置尽量通过配置文件来控制和管理**，配置文件优先于环境变量
- 推荐 `config` / `figment` crate：默认加载 `config/{app}.toml`（或 YAML）为基线配置，支持按环境覆盖
- 环境变量**仅**用于两类场景：
  1. **敏感信息**：密码、Token、密钥（如 `APP_DB_PASSWORD`、`JWT_SECRET`）
  2. **部署环境差异**：端口、数据库连接串、日志级别等由部署环境注入的差异项
- 配置结构体统一 `serde::Deserialize` + `Clone`，经 `Arc<T>` 共享（见 rust-common）
- 容器部署时业务配置通过 volume 挂载配置文件，环境变量只做敏感信息与端口注入（见 rust-deploy）

### 需求追溯（需求追溯矩阵）

- 需求文档为每条需求分配稳定 ID：`FR-xxx` 功能需求、`BR-xxx` 业务规则、`NFR-xxx` 非功能需求、`AC-xxx` 验收标准，并输出第 11 章需求条目索引
- 领域模型输出第 7 章需求-领域映射；技术方案输出第 9 章需求覆盖对照
- 任务文档维护「需求追溯矩阵」（需求ID → 任务项 → 里程碑 → 测试/验证 → 状态），覆盖未达 100% 阻塞进入开发，缺口必须询问用户
- 里程碑与代码审查按矩阵校验覆盖；需求变更经 /rust-change 维护 ID 与矩阵
- 详细规范：`skills/rust-common/references/traceability.md`

## 命令索引

### 主线流程

| 命令 | 阶段 | 用途 |
|------|------|------|
| [/rust-analyze-req](commands/rust-analyze-req.md) | 阶段一 | 需求分析与确认：理解需求、澄清细节、输出需求文档 |
| [/rust-ddd](commands/rust-ddd.md) | 阶段二（复杂域） | DDD 业务建模：领域模型、聚合、限界上下文 |
| [/rust-analyze-design](commands/rust-analyze-design.md) | 阶段三 | 技术方案设计：架构选型、数据库、接口、代码结构 |
| [/rust-task](commands/rust-task.md) | 阶段四 | 开发计划：初始化任务文档、拆分任务清单、状态维护 |
| [/rust-milestone](commands/rust-milestone.md) | 阶段五 | 里程碑迭代开发：一个迭代一个里程碑，每个里程碑完成「生成测试 + 代码审查 + 通过后提交 Git」再进入下一个 |
| [/rust-deploy](commands/rust-deploy.md) | 阶段六 | 容器部署：Dockerfile、docker-compose、Nginx |

### 里程碑内开发工具（由 /rust-milestone 按里程碑调用）

| 命令 | 里程碑 | 用途 |
|------|--------|------|
| [/rust-database](commands/rust-database.md) · [/rust-migrate](commands/rust-migrate.md) | 里程碑一 | SeaORM 建模与迁移：实体、关系、连接池、事务 + 迁移文件、执行、回滚 |
| [/rust-gen](commands/rust-gen.md) | 里程碑二~四 | 代码生成：Entity/Domain/Repository/Handler/DTO |
| [/rust-gen-test](commands/rust-gen-test.md) · [/rust-review](commands/rust-review.md) | 每个里程碑（质量门禁） | 生成测试 + 代码审查；通过（cargo test 全绿、审查通过）后才可提交 Git |

### 支撑命令

| 命令 | 阶段 | 用途 |
|------|------|------|
| [/rust-common](commands/rust-common.md) | 支撑 | Rust 公共规范：错误处理、异步、所有权、响应格式、命名 |
| [/rust-fix](commands/rust-fix.md) | 支撑 | Bug 定位与修复 |
| [/rust-change](commands/rust-change.md) | 支撑 | 需求变更管理 |
| [/rust-refactor](commands/rust-refactor.md) | 支撑 | 代码重构 |
| [/rust-optimize](commands/rust-optimize.md) | 支撑 | 持续优化与自我进化 |
| [/rust-sync-doc](commands/rust-sync-doc.md) | 支撑 | 基于 Git 提交同步文档与补测试 |
| [/rust-resume](commands/rust-resume.md) | 支撑 | 中断后恢复开发 |

## 技能索引

| 技能 | 使用时机 |
|------|----------|
| [rust-common](skills/rust-common/SKILL.md) | 错误处理（thiserror/anyhow）、异步（tokio）、所有权、统一响应、命名规范 |
| [rust-ddd](skills/rust-ddd/SKILL.md) | 领域建模：聚合、实体、值对象、领域事件、仓储抽象 |
| [rust-analyze-req](skills/rust-analyze-req/SKILL.md) | 需求开始阶段，理解业务、澄清细节、输出需求文档 |
| [rust-analyze-design](skills/rust-analyze-design/SKILL.md) | 方案设计阶段，架构选型、数据库/接口/结构设计 |
| [rust-task](skills/rust-task/SKILL.md) | 全流程任务文档：初始化、拆分、状态维护、恢复 |
| [rust-milestone](skills/rust-milestone/SKILL.md) | 里程碑迭代开发：一个迭代实现一个阶段，每个里程碑完成「生成测试 + 代码审查 + 提交 Git」质量门禁 |
| [rust-database](skills/rust-database/SKILL.md) · [rust-migrate](skills/rust-migrate/SKILL.md) | SeaORM 建模与迁移：实体建模、关系映射、连接池、事务、sea-orm-cli 迁移 |
| [rust-gen](skills/rust-gen/SKILL.md) | 按方案生成代码骨架：Entity/Model/Repository/Service/Handler/DTO |
| [rust-gen-test](skills/rust-gen-test/SKILL.md) | 生成单元测试与集成测试 |
| [rust-review](skills/rust-review/SKILL.md) | 提交前自检、PR 审查、质量检查 |
| [rust-deploy](skills/rust-deploy/SKILL.md) | Docker 多阶段构建、docker-compose、Nginx 反向代理 |
| [rust-fix](skills/rust-fix/SKILL.md) | Bug 定位修复（含 Rust 常见编译/运行时问题） |
| [rust-change](skills/rust-change/SKILL.md) | 开发中的需求变更评估与执行 |
| [rust-refactor](skills/rust-refactor/SKILL.md) | Rust 代码重构与坏味道消除 |
| [rust-optimize](skills/rust-optimize/SKILL.md) | 记录优化点、批量优化、自我进化 |
| [rust-sync-doc](skills/rust-sync-doc/SKILL.md) | 基于 Git 提交同步需求/技术文档并补测试 |
| [rust-resume](skills/rust-resume/SKILL.md) | 中断后读取任务文档恢复进度 |

## Rust 生态知识库（引用）

以下技能集提供 Rust 语言的深度知识，当技能实现需要更深入的语言细节时按需引用（仅读取对应 SKILL.md 的快速决策表，除非用户需要更深细节）：

| 知识技能 | 位置 | 使用时机 |
|----------|------|----------|
| rust-ownership | `D:\ws\ai\rust-skills\skills\rust-ownership` | 借用、生命周期、智能指针、所有权设计 |
| rust-errors | `D:\ws\ai\rust-skills\skills\rust-errors` | thiserror/anyhow、panic vs Result |
| rust-async | `D:\ws\ai\rust-skills\skills\rust-async` | tokio、channel、spawn、Send/Sync |
| rust-ddd | `D:\ws\ai\rust-skills\skills\rust-ddd` | 聚合、仓储、领域事件 |
| rust-architecture | `D:\ws\ai\rust-skills\skills\rust-architecture` | 纵向切片、Axum 中间件、跨切片通信 |
| rust-database | `D:\ws\ai\rust-skills\skills\rust-database` | sqlx 知识（SeaORM 底层基于 sqlx） |
| rust-tests | `D:\ws\ai\rust-skills\skills\rust-tests` | 测试策略、隔离、test builder |
| rust-tracing | `D:\ws\ai\rust-skills\skills\rust-tracing` | tracing 结构化日志、OpenTelemetry |
| rust-ci-deploy | `D:\ws\ai\rust-skills\skills\rust-ci-deploy` | CI、Docker、发布自动化 |

## 跨引用规则

技能之间互相引用时，只读取被引用技能的**快速决策表**；除非用户问题明确需要，不加载其完整参考文件。

## 文档驱动约定

- 所有流程以 `docs/task/` 下的任务文档为唯一事实来源
- 需求文档：`docs/req/{YYYYMMDD}_{中文模块名}_需求.md`
- 技术方案：`docs/design/{YYYYMMDD}_{中文模块名}_技术.md`
- 数据库迁移：`migration/`（sea-orm-cli 标准目录）
- 领域模型：`docs/domain/{YYYYMMDD}_{中文模块名}_领域模型.md`（DDD 建模产物）

## 支持的应用类型

本技能集支持以下应用类型，在技术方案设计阶段按类型选择架构：

| 应用类型 | 推荐技术栈 | 架构模式 |
|----------|------------|----------|
| Web API | Axum / Actix-web + SeaORM + tokio | 纵向切片（VSA）+ DDD（复杂领域） |
| 终端应用（TUI） | Ratatui | 组件化 + 纵向切片（含数据层时） |
| CLI 工具 | clap + anyhow + tokio（可选） | 扁平或按功能模块 |
| 库（Library） | cargo crate | 按功能模块组织 |
| 消息/任务消费者 | tokio + SeaORM | 用例驱动 + 仓储 |

## 语言要求

- 所有命令、技能、模板、文档输出均使用**中文**
- 代码中的注释、文档字符串使用中文（标识符遵循 Rust 命名规范）
