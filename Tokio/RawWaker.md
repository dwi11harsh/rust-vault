```rust
pub struct RawWaker { /* private fields */ }
```
- A `RawWaker` allows the implementor of a task executor to create a [[Trait Future#struct ==`Waker`==|Waker]] or a [`LocalWaker`](https://doc.rust-lang.org/nightly/core/task/struct.LocalWaker.html "struct core::task::LocalWaker") which provides customised wakeup behaviour.
- It consists of a data pointer and a [virtual function pointer table (vtable)](https://en.wikipedia.org/wiki/Virtual_method_table) that customises the behaviour of `RawWaker`.
- RawWaker are unsafe to use. Implementing the [`Wake`]() trait is a safe alternative that requires memory allocation 