```rust
pub trait Future {
	type Output;

	// Required method
	fn poll(self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<Self::Output>;
}
```

- A future represents an asynchronous computation, commonly obtained by use of [`async`](https://doc.rust-lang.org/nightly/std/keyword.async.html).
- A future is a value that might not have finished computing yet. This kind of ==asynchronous value== makes it possible for a thread to continue doing useful work while it waits for the value to become available.

## type <span style="color:rgb(246, 250, 112)">Output</span>
The type of value produces on completion.

## The <span style="color:rgb(246, 250, 112)">poll</span> method
- `poll` is the core method of future
- `poll` attempts to resolve future into a final value
- `poll` does not block if the value is not ready, instead, the current task is scheduled to be woken up when its possible to make further progress by `poll`ing again
- `context` passed to the `poll` method can provide a [[#==`Waker`==|waker]], which is a handle for waking up the current task
## struct ==`Waker`==
read more on [Struct Waker](https://doc.rust-lang.org/nightly/core/task/struct.Waker.html)
```rust
pub struct Waker { /* private fields */ }
```
- A `Waker` is a handle for waking up a task by notifying its executor that it is ready to be run.
- This handle encapsulates a [[RawWaker|`RawWaker`]] instance, which defines the executor-specific wakeup behaviour.