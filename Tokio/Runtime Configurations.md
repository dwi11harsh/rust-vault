- Tokio provides multiple task scheduling strategies, suitable for different applications.
- The runtime builder or `#[tokio::main]` attribute may be used to select which scheduler to use.

## Multi-Thread Scheduler
- executes futures on a _thread pool_, using a [work-stealing](https://en.wikipedia.org/wiki/Work_stealing) strategy.
- By default, it will start a worker thread for each CPU core available on the system.
- This tends to be the ideal configuration for most applications.
- The multi-thread scheduler requires the `rt-multi-thread` feature flag, and is selected by default:
```rust
use tokio::runtime;
let threaded_rt = runtime::Runtime::new()?;
```
- Most applications should use the multi-thread scheduler, except in some niche use-cases, such as when running only a single thread is required.

## Current-Thread Scheduler
- provides a _single-threaded_ future executor
- all tasks will be created and executed on current thread
- requires the `rt` feature flag
```rust
use tokio::runtime;

let rt = runtime::Builder::new_current_thread().build?;
```

## Resource Drivers
- When configuring a runtime by hand, no resource drivers are enabled by default.
- In this case, attempting to use networking types or time types will fail.
- In order to enable these types, the resource drivers must be enabled.
- This is done with [`Builder::enable_io`](https://docs.rs/tokio/latest/tokio/runtime/struct.Builder.html#method.enable_io "method tokio::runtime::Builder::enable_io") and [`Builder::enable_time`](https://docs.rs/tokio/latest/tokio/runtime/struct.Builder.html#method.enable_time "method tokio::runtime::Builder::enable_time").
- As a shorthand, [`Builder::enable_all`](https://docs.rs/tokio/latest/tokio/runtime/struct.Builder.html#method.enable_all "method tokio::runtime::Builder::enable_all") enables both resource drivers.