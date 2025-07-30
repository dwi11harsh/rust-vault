```rust
pub trait Wake {
    // Required method
    fn wake(self: Arc<Self>);

    // Provided method
    fn wake_by_ref(self: &Arc<Self>) { ... }
}
```
- This trait can be used to create a [[Trait Future#struct ==`Waker`==|Waker]].
- An executor can define an implementation of this trait, and use that to construct a  [[Trait Future#struct ==`Waker`==|Waker]] to pass to the tasks that are executed on that executor.
- It supports common executor design in which the data used to wake up a task is stored in an [[Struct Arc|arc]].
- [[RawWaker]] exists for systems (embedded systems) as they cannot use [[Struct Arc|Arc API]].

Example:
```rust
use std::future::Future;
use std::sync::{
    atomic::{AtomicBool, Ordering},
    Arc,
};
use std::task::{Context, Poll, Wake};
use std::thread::{self, Thread};

/// Waker that tracks wakeup state and thread to unpark
struct ThreadWaker {
    thread: Thread,
    woken: AtomicBool, // Tracks if wake() was called
}

impl ThreadWaker {
    fn new() -> Arc<Self> {
        Arc::new(Self {
            thread: thread::current(),
            woken: AtomicBool::new(false),
        })
    }
}

impl Wake for ThreadWaker {
    fn wake(self: Arc<Self>) {
        self.wake_by_ref()
    }

    fn wake_by_ref(self: &Arc<Self>) {
        // Set wakeup flag first
        self.woken.store(true, Ordering::Release);
        // Then unpark thread
        self.thread.unpark();
    }
}

/// Run future to completion on current thread
fn block_on<F: Future>(mut fut: F) -> F::Output {
    // Pin the future for safe polling
    let mut fut = unsafe { std::pin::Pin::new_unchecked(&mut fut) };
    
    // Create waker with wakeup tracking
    let waker = ThreadWaker::new();
    let mut cx = Context::from_waker(&waker.clone().into());

    loop {
        match fut.as_mut().poll(&mut cx) {
            Poll::Ready(result) => return result,
            Poll::Pending => {
                // Check if woken before parking
                while !waker.woken.swap(false, Ordering::Acquire) {
                    thread::park();
                }
            }
        }
    }
}

// Example usage
fn main() {
    block_on(async {
        println!("Start");
        tokio::time::sleep(tokio::time::Duration::from_secs(1)).await;
        println!("End after 1 second");
    });
}
```

#### Code Explanation
###### 1. Atomic Wakeup Tracking
```rust
struct ThreadWaker {
    thread: Thread,
    woken: AtomicBool, // Tracks wake state
}
```
###### 2. Safe Wake Handling
```rust
fn wake_by_ref(self: &Arc<Self>) {
    self.woken.store(true, Ordering::Release);
    self.thread.unpark();
}
```
- set wake flag before unparking to prevent race condition

###### 3. Optimised Parking Loop
```rust
while !waker.woken.swap(false, Ordering::Acquire) {
    thread::park();
}
```
- check wake flag before parking
- reset flag when exiting wait
###### 4. Wakeup Race Prevention
The order of operations
1. Poll future
2. Check wake flag
3. park only if no pending wakeup

###### 5. Memory Ordering
1. `Release` on wake to ensure all previous writes are visible
2. `Acquire` on check to synchronise with wakeup writes