# 所有权与借用详细规范

> 本参考文件是 [rust-common](../SKILL.md) 的深度参考，用于处理所有权、借用、生命周期、智能指针的详细指导。

## 1. 核心问题

**谁拥有这份数据？作用域边界在哪里？**

编译器报 moved value / dangling reference 时，不要急着 clone，先思考**所有权设计**是否正确。

## 2. 所有权决策

| 场景 | 选择 | 示例 |
|------|------|------|
| 数据只属于一处 | 直接转移所有权 | `fn process(order: Order)` |
| 数据被移动到闭包/任务 | `move` | `tokio::spawn(async move { ... })` |
| 只读访问不转移 | `&T` | `fn calculate_total(items: &[Item])` |
| 需要修改不转移 | `&mut T` | `fn add_item(&mut self, item: Item)` |
| 需要多处持有 | `Rc<T>`（单线程）/ `Arc<T>`（多线程） | `Arc<AppState>` |
| 需要可变共享 | `RefCell`（单线程）/ `Mutex`（多线程） | `Arc<Mutex<Cache>>` |
| 递归/间接结构 | `Box<T>` | `enum Node { Leaf, Branch(Box<Node>) }` |
| 有向无环图共享 | `Rc<RefCell<T>>` / `Arc<Mutex<T>>` | 非必需避免 |

## 3. 借用规则速查

- 同时只能有一个 `&mut T`，或者多个 `&T`
- `&mut T` 与 `&T` 不能同时存在
- 借用不能超过所有者的生命周期

### 常见借用错误

```rust
// ✗ 错误：借用被移动
let x = String::from("hello");
let y = x;          // x 被移动
println!("{}", x);  // 编译错误：x 已移动

// ✓ 正确：借用
let x = String::from("hello");
let y = &x;
println!("{}", x);

// ✗ 错误：多个可变借用
let mut v = vec![1, 2, 3];
let a = &mut v[0];
let b = &mut v[1];  // 编译错误

// ✓ 正确：分片
let (a, b) = v.split_at_mut(1);
```

## 4. 生命周期设计

### 何时需要显式生命周期

- 函数返回引用时（需要标注 `'a`）
- 结构体持有引用时（需要标注 `'a`）
- 多个引用参数存在关联时

### 避免生命周期问题

```rust
// ✗ 结构体持有借用 → 生命周期蔓延
struct OrderView<'a> {
    order: &'a Order,
}

// ✓ 结构体持有所有权
struct OrderView {
    order: Order,
}
```

**原则**：结构体尽量持有所有权（`String`、`Vec`、`Arc`），避免 `&'a str` / `&'a [T]`。函数参数用借用，返回值用所有权或借用自参数。

## 5. 智能指针选择

| 指针 | 用途 | 代价 |
|------|------|------|
| `Box<T>` | 堆分配单一所有权、递归类型 | 一次间接跳转 |
| `Rc<T>` | 单线程共享所有权 | 引用计数，非线程安全 |
| `Arc<T>` | 多线程共享所有权 | 原子引用计数，有开销 |
| `Rc<RefCell<T>>` | 单线程内部可变性 | 运行时借用检查，可能 panic |
| `Arc<Mutex<T>>` | 多线程内部可变性 | 锁开销，可能死锁 |
| `Cow<'a, str>` | 借用或所有权的惰性选择 | 运行时分支 |

### 热路径注意

- 优先用原子类型（`AtomicU64`）替代 `Mutex<u64>`
- 读多写少用 `RwLock` 而非 `Mutex`
- 避免在热路径上 `clone()` 大结构

## 6. clone 决策

**什么时候 clone 是合理的？**

| 场景 | 是否 clone |
|------|-----------|
| 测试断言 | 合理 |
| 边界传参（跨线程、跨 await） | 合理 |
| 数据结构需要独立副本 | 合理 |
| 性能敏感热路径 | 不合理，应重构所有权 |
| 仅为绕过借用检查 | 不合理，重新设计 |

```rust
// ✗ 不必要的 clone
fn process(items: &[Item]) {
    let owned: Vec<Item> = items.to_vec();  // 仅在需要拥有时才用
}

// ✓ 合理 clone
let config = Arc::clone(&app_state.config);  // Arc clone 是廉价的
```

## 7. 内部可变性

```rust
use std::cell::RefCell;

// 单线程：构建阶段使用，运行时只读
struct Builder {
    items: RefCell<Vec<Item>>,
}

impl Builder {
    fn add(&self, item: Item) {
        self.items.borrow_mut().push(item);
    }
}
```

### 禁止事项

- 禁止在 `async` 代码中跨 `.await` 持有 `std::sync::MutexGuard`（非 Send）
- 禁止用 `RefCell` 在多个线程间共享（编译错误）
- 禁止 `Arc<RefCell<T>>`（组合不合法，应 `Rc<RefCell<T>>`）

## 8. 常见陷阱

| 陷阱 | 正确做法 |
|------|----------|
| moved value 就 clone | 重新设计所有权 |
| 结构体到处 `&'a` | 持有所有权（String/Vec/Arc） |
| `&String` 参数 | 用 `&str` |
| `&Vec<T>` 参数 | 用 `&[T]` |
| 热路径 `clone()` | 用引用、`Cow` 或原子类型 |
| `Mutex` 包裹只读数据 | 用 `Arc<T>` 即可 |
