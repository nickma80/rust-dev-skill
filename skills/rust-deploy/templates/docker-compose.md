# Rust 应用 docker-compose 模板

> 用于 /rust-deploy 生成多服务编排配置。

## 标准模板

```yaml
version: "3.8"

services:
  app-api:
    build:
      context: ..
      dockerfile: docker/app/Dockerfile
    container_name: ${PROJECT_NAME}-api
    restart: unless-stopped
    ports:
      - "${APP_PORT}:8080"
    environment:
      - DATABASE_URL=${DATABASE_URL}
      - RUST_LOG=${RUST_LOG:-info}
      - APP_LOG_LEVEL=${APP_LOG_LEVEL:-info}
      - JWT_SECRET=${JWT_SECRET}
      - TZ=${TZ:-Asia/Shanghai}
    depends_on:
      mysql:
        condition: service_healthy
    networks:
      - app-network

  mysql:
    image: mysql:8.0
    container_name: ${PROJECT_NAME}-mysql
    restart: unless-stopped
    environment:
      - MYSQL_ROOT_PASSWORD=${MYSQL_ROOT_PASSWORD}
      - MYSQL_DATABASE=${MYSQL_DATABASE}
      - MYSQL_USER=${MYSQL_USER}
      - MYSQL_PASSWORD=${MYSQL_PASSWORD}
      - TZ=${TZ:-Asia/Shanghai}
    ports:
      - "3306:3306"
    volumes:
      - mysql-data:/var/lib/mysql
    healthcheck:
      test: ["CMD", "mysqladmin", "ping", "-h", "localhost", "-u", "root", "-p${MYSQL_ROOT_PASSWORD}"]
      interval: 10s
      timeout: 5s
      retries: 5
    networks:
      - app-network

  redis:
    image: redis:7-alpine
    container_name: ${PROJECT_NAME}-redis
    restart: unless-stopped
    ports:
      - "6379:6379"
    volumes:
      - redis-data:/data
    networks:
      - app-network

networks:
  app-network:
    driver: bridge

volumes:
  mysql-data:
  redis-data:
```

## 生产加固（可选）

```yaml
services:
  app-api:
    # 健康检查
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8080/health"]
      interval: 30s
      timeout: 5s
      retries: 3
    # 资源限制
    deploy:
      resources:
        limits:
          cpus: "1.0"
          memory: 512M
    # 日志轮转
    logging:
      driver: json-file
      options:
        max-size: "50m"
        max-file: "5"
```

## 常用命令

```bash
# 启动全部
docker-compose up -d

# 仅启动应用（数据库已运行）
docker-compose up -d app-api

# 重建
docker-compose up -d --build

# 查看状态
docker-compose ps

# 日志
docker-compose logs -f app-api

# 停止并清理
docker-compose down
```

## 注意事项

1. **`.env` 不提交 Git**，使用 `.env.template` 提供模板
2. **启动顺序**：数据库健康检查通过后应用才启动（`depends_on: condition`）
3. **数据卷**：MySQL/Redis 数据必须持久化
4. **网络**：服务通过容器名互通，应用内 `DATABASE_URL` 使用服务名（`mysql:3306`）
5. **端口冲突**：本机已占用 3306/6379 时修改映射端口
