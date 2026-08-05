---
name: rust-deploy
description: 容器化部署配置。生成 Dockerfile（多阶段构建）、docker-compose、Nginx 等部署配置。用于项目初始化部署配置、新增服务部署。
---

# 容器化部署（Rust）

## 任务文档同步

- 确认全流程任务文档存在（如有）
- 将部署相关文件路径记录到“扩展产物”
- 上下文快照记录部署环境与关键约束
- 更新下一步指令为“部署验证/回归测试”

---

## 部署架构

```
                    ┌─────────────┐
                    │   Nginx     │ :80/:443
                    └──────┬──────┘
                     ┌─────┴─────┐
                     │  app-api   │
                     │   :8080    │
                     └─────┬─────┘
              ┌────────────┼────────────┐
        ┌─────▼─────┐ ┌────▼────┐
        │  MySQL    │ │  Redis  │
        │  :3306    │ │  :6379  │
        └───────────┘ └─────────┘
```

---

## 目录结构

```
docker/
├── docker-compose.yml
├── .env
├── .env.template
├── app/
│   └── Dockerfile
├── nginx/
│   └── conf.d/
│       └── default.conf
└── scripts/
    ├── deploy.sh
    └── rollback.sh
```

---

## Dockerfile（多阶段构建）

**使用 rust-analyze-design 时参考模板**：[Dockerfile 模板](templates/dockerfile.md)

核心要点：
1. **多阶段构建**：builder（rust:1-slim）+ runtime（debian:bookworm-slim / distroless）
2. **依赖缓存**：先复制 `Cargo.toml` + `Cargo.lock` 构建依赖层，再复制源码
3. **最终镜像瘦身**：仅包含二进制与配置，`--release` 产物
4. **健康检查**：`HEALTHCHECK` 探测 `/health` 端点
5. **非 root 运行**：创建专用用户

---

## docker-compose

**使用模板**：[docker-compose 模板](templates/docker-compose.md)

### 关键配置项

| 项 | 说明 |
|----|------|
| 服务名 | `app-api`、`mysql`、`redis` |
| 端口映射 | 外部端口 → 容器内部端口 |
| 环境变量 | 从 `.env` 注入 |
| 数据卷 | MySQL 数据持久化 |
| 网络 | 服务间通过服务名互通 |
| 启动顺序 | MySQL/Redis 先于应用 |

---

## Nginx 配置

```nginx
upstream api-server {
    server app-api:8080;
}

server {
    listen 80;
    server_name localhost;

    location /api/ {
        proxy_pass http://api-server;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }

    # 前端静态资源（如有）
    location / {
        root /usr/share/nginx/html;
        index index.html;
        try_files $uri $uri/ /index.html;
    }
}
```

---

## 环境变量模板（.env.template）

> **约定（配置文件优先，全局约定）**：系统业务配置（日志级别、分页上限、功能开关等）放配置文件并通过 volume 挂载（`config/app.toml`）；`.env` 环境变量**仅**用于敏感信息（密码、Token、密钥）与部署差异（端口、连接串、镜像版本）。

```bash
# 项目
PROJECT_NAME=myapp
COMPOSE_PROJECT_NAME=myapp

# 应用
APP_PORT=8080
APP_LOG_LEVEL=info
RUST_LOG=info

# 数据库
DATABASE_URL=mysql://app_user:change_me@mysql:3306/myapp
MYSQL_ROOT_PASSWORD=change_me
MYSQL_DATABASE=myapp
MYSQL_USER=app_user
MYSQL_PASSWORD=change_me

# Redis（如有）
REDIS_URL=redis://redis:6379

# 鉴权
JWT_SECRET=change_me_at_least_32_chars

TZ=Asia/Shanghai
```

---

## 部署流程

### 首次部署

```bash
# 1. 准备环境
cp .env.template .env
# 编辑 .env 填入真实配置

# 2. 构建并启动
docker-compose up -d --build

# 3. 执行数据库迁移（如应用未自动迁移）
docker-compose exec app-api sea-orm-cli migrate up

# 4. 验证
curl http://localhost/api/v1/health
```

### 更新部署

```bash
# 更新代码后重新构建启动
docker-compose up -d --build app-api
```

### 回滚

```bash
# 使用部署脚本回滚到上一版本
./docker/scripts/rollback.sh
```

---

## 常用命令

```bash
# 启动
docker-compose up -d

# 停止
docker-compose down

# 查看日志
docker-compose logs -f app-api

# 重启
docker-compose restart app-api

# 重新构建
docker-compose up -d --build

# 进入容器
docker-compose exec app-api sh
```

---

## 部署验证清单

- [ ] 容器全部启动成功
- [ ] 健康检查通过（`/health` 返回 200）
- [ ] 数据库迁移已执行
- [ ] 接口访问正常（`/api/v1/...`）
- [ ] 日志无 ERROR
- [ ] 数据卷持久化验证（重启后数据保留）

---

## 注意事项

1. **敏感信息** - `.env` 文件不要提交到 Git（加入 .gitignore）
2. **端口冲突** - 确保端口未被占用
3. **数据持久化** - 使用 volume 持久化数据
4. **健康检查** - 配置合理的健康检查
5. **迁移时机** - 迁移在部署时执行（部署脚本或启动钩子）
6. **二进制瘦身** - 使用 `--release` + 多阶段构建，避免 debug 镜像
7. **任务文档同步** - 记录部署产物路径与验证状态

---

## 跨引用

| 场景 | 引用 |
|------|------|
| 健康检查端点实现 | rust-analyze-design |
| 数据库迁移执行 | rust-migrate |
| CI 集成（自动构建发布） | rust-ci-deploy 知识库 |
