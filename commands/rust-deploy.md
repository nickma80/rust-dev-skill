---
description: 容器化部署配置。生成 Dockerfile（多阶段构建）、docker-compose、Nginx 等部署配置。用于项目初始化部署配置、新增服务部署。
skill: rust-deploy
---

生成部署配置：多阶段构建 Dockerfile → docker-compose 编排 → Nginx 反向代理 → 部署与回滚。
包含环境变量模板与部署验证清单。
