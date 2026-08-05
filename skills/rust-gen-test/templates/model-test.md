# 领域模型单元测试模板

> 用于 /rust-gen-test 生成领域模型（聚合/值对象/状态机）的单元测试。这是最高价值的测试层。

## 模板

```rust
// src/features/{module}/model.rs 底部 或 tests.rs
#[cfg(test)]
mod tests {
    use super::*;

    // === 值对象校验 ===

    #[test]
    fn {value_object}_new_Valid_ReturnsOk() {
        let result = {ValueObject}::new({valid_value});
        assert!(result.is_ok());
    }

    #[test]
    fn {value_object}_new_Invalid_ReturnsError() {
        let result = {ValueObject}::new({invalid_value});
        assert!(matches!(result, Err({Entity}Error::{ErrorVariant})));
    }

    // === 状态机流转 ===

    #[test]
    fn {command}_ValidStatus_Transitions() {
        let mut entity = {Entity}::new({args}).unwrap();
        assert_eq!(entity.status(), {Entity}Status::{Initial});

        entity.{command}().unwrap();
        assert_eq!(entity.status(), {Entity}Status::{Target});
    }

    #[test]
    fn {command}_InvalidStatus_ReturnsError() {
        let mut entity = {Entity}::new({args}).unwrap();
        // 先流转到非法状态
        entity.{other_command}().unwrap();

        let result = entity.{command}();
        assert!(matches!(result, Err({Entity}Error::{ErrorVariant})));
    }

    // === 不变量 ===

    #[test]
    fn {invariant}_Holds() {
        // 验证聚合不变量
    }

    // === 领域事件 ===

    #[test]
    fn {command}_GeneratesEvent() {
        let mut entity = {Entity}::new({args}).unwrap();
        entity.{command}().unwrap();

        let events = entity.take_events();
        assert!(matches!(events[0], {Entity}Event::{EventName} { .. }));
    }
}
```

## 示例（完整）

```rust
// src/features/order/model.rs
#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn quantity_new_Zero_ReturnsError() {
        let result = Quantity::new(0);
        assert!(matches!(result, Err(OrderError::InvalidQuantity)));
    }

    #[test]
    fn quantity_new_positive_ReturnsOk() {
        assert!(Quantity::new(1).is_ok());
    }

    #[test]
    fn order_place_CreatesPendingOrder() {
        let order = Order::place(OrderId::new(1), 100).unwrap();
        assert_eq!(order.status(), OrderStatus::Pending);
    }

    #[test]
    fn order_cancel_PendingStatus_Succeeds() {
        let mut order = Order::place(OrderId::new(1), 100).unwrap();
        order.cancel().unwrap();
        assert_eq!(order.status(), OrderStatus::Cancelled);
    }

    #[test]
    fn order_cancel_NonPending_ReturnsError() {
        let mut order = Order::place(OrderId::new(1), 100).unwrap();
        // 模拟已支付状态（通过其他命令流转，或直接 reconstitute）
        let mut order = Order::reconstitute(OrderId::new(1), 100, OrderStatus::Paid);

        let result = order.cancel();
        assert!(matches!(result, Err(OrderError::InvalidStatus)));
    }

    #[test]
    fn order_place_CollectsEvent() {
        let mut order = Order::place(OrderId::new(1), 100).unwrap();
        let events = order.take_events();
        assert!(matches!(events[0], OrderEvent::OrderPlaced { .. }));
    }

    #[test]
    fn order_cancel_CollectsEvent() {
        let mut order = Order::place(OrderId::new(1), 100).unwrap();
        order.take_events(); // 清空构造事件
        order.cancel().unwrap();
        let events = order.take_events();
        assert!(matches!(events[0], OrderEvent::OrderCancelled { .. }));
    }
}
```

## 覆盖要求

- [ ] 每个值对象构造器：合法 + 非法值
- [ ] 每个命令方法：成功路径 + 失败路径
- [ ] 每个状态流转：合法 + 非法
- [ ] 领域事件：每个触发命令产生正确事件
- [ ] 边界条件：空集合、0 值、最大值

## 注意事项

1. 测试与模型同文件（`#[cfg(test)] mod tests`）或独立 `tests.rs`
2. 状态机测试优先用命令方法流转，`reconstitute()` 用于模拟任意状态
3. 断言使用 `matches!` 匹配错误变体，不匹配消息文本
