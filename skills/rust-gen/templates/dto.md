# DTO 模板

> 用于 /rust-gen dto 生成请求/响应 DTO。DTO 是接口边界对象，使用 serde 序列化与 validator 校验。

## 模板

```rust
// src/features/{module}/dto.rs
use serde::{Deserialize, Serialize};
use validator::Validate;

/// 创建{中文实体}请求
#[derive(Debug, Deserialize, Validate)]
pub struct {Entity}CreateRequest {
    #[validate(required, length(min = 1, max = 64, message = "字段不能为空"))]
    pub {field}: Option<String>,
    // ...
}

/// 更新{中文实体}请求
#[derive(Debug, Deserialize, Validate)]
pub struct {Entity}UpdateRequest {
    #[validate(required)]
    pub id: i64,
    // ...
}

/// 分页查询请求
#[derive(Debug, Deserialize, Validate)]
pub struct {Entity}QueryRequest {
    #[serde(default = "default_page_no")]
    pub page_no: u64,
    #[serde(default = "default_page_size")]
    pub page_size: u64,
    // 过滤字段
    pub status: Option<String>,
}

fn default_page_no() -> u64 { 1 }
fn default_page_size() -> u64 { 20 }

/// {中文实体}响应
#[derive(Debug, Serialize)]
pub struct {Entity}Response {
    pub id: i64,
    pub {field}: String,
    pub status: String,
    pub created_at: String,
}

/// 领域对象 → 响应 DTO
impl From<{Entity}> for {Entity}Response {
    fn from(entity: {Entity}) -> Self {
        Self {
            id: entity.id().0,
            // ...
        }
    }
}
```

## 校验注解参考（validator）

| 注解 | 用途 | 示例 |
|------|------|------|
| `#[validate(required)]` | 必填 | `Option<T>` + required |
| `#[validate(length(min=1, max=64))]` | 长度 | 字符串 |
| `#[validate(email)]` | 邮箱 | |
| `#[validate(range(min=1))]` | 数值范围 | |
| `#[validate(custom = "...")]` | 自定义 | |

## 命名规范

| 类型 | 格式 | 示例 |
|------|------|------|
| 创建请求 | `{Entity}CreateRequest` | `OrderCreateRequest` |
| 更新请求 | `{Entity}UpdateRequest` | `OrderUpdateRequest` |
| 查询请求 | `{Entity}QueryRequest` | `OrderQueryRequest` |
| 响应 | `{Entity}Response` | `OrderResponse` |

## 转换规范

- **领域对象 → Response**：实现 `From<{Entity}>`（单向）
- **Request → 领域对象**：在用例中手动映射，或实现 `TryFrom<Request>`
- 时间字段统一格式：`%Y-%m-%d %H:%M:%S`（UTC 转本地显示）

## 注意事项

1. 每个字段有中文注释
2. 分页字段提供默认值（page_no=1, page_size=20）
3. page_size 上限 100（校验 range）
4. 响应 DTO 不暴露内部字段（如密码、内部标记）
5. 创建与更新请求分离，更新请求可部分字段可选
