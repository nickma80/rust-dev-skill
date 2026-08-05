# Rust 应用 Dockerfile 模板

> 多阶段构建：builder（编译）+ runtime（运行）。用于 /rust-deploy 生成部署配置。

## 标准模板

```dockerfile
# ===== 阶段一：构建 =====
FROM rust:1.82-slim-bookworm AS builder

WORKDIR /build

# 依赖缓存：先复制清单文件，构建依赖层（源码不变时命中缓存）
COPY Cargo.toml Cargo.lock ./
COPY src ./src
COPY migration ./migration

# 离线构建依赖缓存（可选，加速二次构建）
RUN --mount=type=cache,target=/usr/local/cargo/registry \
    cargo build --release

# ===== 阶段二：运行 =====
FROM debian:bookworm-slim AS runtime

# 时区与运行依赖
RUN apt-get update && apt-get install -y --no-install-recommends \
    ca-certificates tzdata \
    && rm -rf /var/lib/apt/lists/* \
    && cp /usr/share/zoneinfo/Asia/Shanghai /etc/localtime

# 非 root 用户
RUN groupadd -r app && useradd -r -g app app

WORKDIR /app

# 复制编译产物（二进制名 = Cargo.toml 的 package name）
COPY --from=builder /build/target/release/{binary_name} /app/app

USER app

EXPOSE 8080

# 健康检查（应用需提供 /health 端点）
HEALTHCHECK --interval=30s --timeout=5s --retries=3 \
    CMD curl -f http://localhost:8080/health || exit 1

CMD ["/app/app"]
```

## 精简版（distroless，无 shell）

```dockerfile
# ===== 阶段一：构建 =====
FROM rust:1.82-slim-bookworm AS builder
WORKDIR /build
COPY Cargo.toml Cargo.lock ./
COPY src ./src
COPY migration ./migration
RUN --mount=type=cache,target=/usr/local/cargo/registry \
    cargo build --release

# ===== 阶段二：运行（distroless）=====
FROM gcr.io/distroless/cc-debian12:nonroot
COPY --from=builder /build/target/release/{binary_name} /app
EXPOSE 8080
ENTRYPOINT ["/app"]
```

## 带迁移的启动（可选）

```dockerfile
# 运行阶段增加 sea-orm-cli 或使用启动脚本执行迁移
FROM debian:bookworm-slim AS runtime
# ...
COPY --from=builder /build/target/release/{binary_name} /app
COPY docker/scripts/entrypoint.sh /entrypoint.sh
RUN chmod +x /entrypoint.sh
CMD ["/entrypoint.sh"]
```

```bash
# entrypoint.sh：先迁移后启动
#!/bin/sh
set -e
/app/migrate up || true   # 或使用内置迁移器
exec /app/app
```

## 注意事项

1. **缓存优先**：`Cargo.lock` 必须提交，保证依赖锁定
2. **构建缓存**：`--mount=type=cache` 加速 CI 重复构建
3. **二进制名**：与 `Cargo.toml` 的 `[[bin]] name` 或 package name 一致
4. **workspace**：多 crate 项目构建产物路径为 `target/release/{crate_bin}`
5. **静态链接**：如使用 openssl-sys 等，需安装构建依赖（`pkg-config`、`libssl-dev`）
6. **镜像内运行**：禁止保留 `~/.cargo` 或源码（仅产物）
