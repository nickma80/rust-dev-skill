# 异步编程详细规范

> 本参考文件是 [rust-common](../SKILL.md) 的深度参考，用于 tokio 异步编程时的详细指导。

## 1. 运行时与入口

```rust
#[tokio::main]
async fn main() -> anyhow::Result<()> {
    let db = init_db().await?;
    let app = build_router(db);
    let listener = tokio::net::TcpListener::bind("0.0.0.0:8080").await?;
    axum::serve(listener, app).await?;
    Ok(())
}
```

### 运行时选择

| 运行时 | 适用 |
|--------|------|
| `#[tokio::main]`（多线程） | 默认，Web 服务 |
| `#[tokio::main(flavor = "current_thread")]` | 轻量 CLI、单线程应用 |
| 手动 `Runtime::new()` | 需要运行时隔离的库代码 |

## 2. 并发模式

### spawn 轻量任务

```rust
let handle = tokio::spawn(async move {
    process(order).await
});

// 等待结果
let result = handle.await??;
```

### 任务通信

```rust
// 多生产者单消费者
let (tx, mut rx) = tokio::sync::mpsc::channel(100);

for producer in producers {
    let tx = tx.clone();
    tokio::spawn(async move {
        tx.send(item).await.unwrap();
    });
}

while let Some(item) = rx.recv().await {
    handle(item).await?;
}

// 一对一应答
let (tx, rx) = tokio::sync::oneshot::channel();
tokio::spawn(async move {
    tx.send(compute().await).unwrap();
});
let result = rx.await?;
```

### 共享状态

```rust
// 只读共享
let config: Arc<Config> = Arc::new(config);

// 读写共享（推荐 RwLock）
let cache: Arc<tokio::sync::RwLock<HashMap<String, CacheEntry>>> =
    Arc::new(tokio::sync::RwLock::new(HashMap::new()));

// 互斥（写多或简单状态）
let counter: Arc<std::sync::Mutex<u64>> = Arc::new(std::sync::Mutex::new(0));
```

## 3. 关键规则

### 规则 1：保持 Send

跨 `.await` 边界存活的数据必须 `Send`。常见问题：
- 在 `async fn` 中持有没有 `Send` 的守卫（`std::sync::MutexGuard`）
- 在闭包中捕获非 `Send` 引用

**解决**：缩小锁作用域、提前 drop 守卫、使用 `tokio::sync` 下的锁。

### 规则 2：禁止阻塞运行时

```rust
// ✗ 阻塞运行时线程
std::thread::sleep(Duration::from_secs(1));

// ✓ 异步等待
tokio::time::sleep(Duration::from_secs(1)).await;
```

### 规则 3：CPU 密集任务交给专用线程池

```rust
// 同步 CPU 密集计算
let result = tokio::task::spawn_blocking(move || {
    heavy_computation(data)
}).await??;

// 多线程并行（rayon）
use rayon::prelude::*;
let sum: u64 = items.par_iter().map(compute).sum();
```

### 规则 4：有界缓冲与背压

- `mpsc::channel(n)` 必须指定容量
- 消费端 `recv()` 天然提供背压
- 需要丢弃旧值时使用 `mpsc::channel` + `try_send`

## 4. 超时与取消

```rust
// 超时保护
let result = tokio::time::timeout(
    Duration::from_secs(5),
    payment_gateway.charge(&order),
).await??;

// 定时任务
let mut interval = tokio::time::interval(Duration::from_secs(60));
loop {
    interval.tick().await;
    sync_data().await?;
}
```

## 5. 与数据库（SeaORM）配合

```rust
// 连接池（基于 sqlx 连接池）
let pool = sea_orm::Database::connect(&database_url).await?;

// 并发查询：不要 await 在循环里串行
let futures: Vec<_> = order_ids.iter().map(|id| {
    async move { repository.find_by_id(*id).await }
}).collect();
let results: Vec<_> = futures::future::join_all(futures).await;
```

## 6. 常见陷阱

| 陷阱 | 正确做法 |
|------|----------|
| 阻塞调用阻塞整个运行时 | 用 `tokio::time`、`spawn_blocking` |
| channel 无界增长 | 指定容量，消费端处理 |
| 死锁（嵌套锁） | 避免跨 `.await` 持锁，用 tokio 锁 |
| 任务取消不清理 | 用 `CancellationToken`（tokio-util） |
| `join_all` 无上限 | 用 `buffer_unordered(n)` 限流 |
