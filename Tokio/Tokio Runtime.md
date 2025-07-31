Unlike other Rust programs, asynchronous applications require runtime support. In particular, the following runtime services are necessary:

### 1. An **I/O event loop**
called the <span style="color:rgb(223, 73, 103)">driver</span>, which drives I/O resources and dispatches I/O events to tasks that depend on them.

### 2. [A **scheduler**](obsidian://open?vault=Rust&file=Tokio%2FRuntime%20Configurations)
to execute [tasks](https://docs.rs/tokio/1.47.0/tokio/task/index.html "mod tokio::task") that use these I/O resources.

### 3. A **timer**
for scheduling work to run after a set period of time.


Tokio’s [[Runtime Configurations|Runtime]] bundles all of these services as a single type, allowing them to be started, shut down, and configured together. However, often it is not required to configure a [[Runtime Configurations|Runtime]] manually, and a user may just use the [`tokio::main`](https://docs.rs/tokio/1.47.0/tokio/attr.main.html) attribute macro, which creates a [[Runtime Configurations|Runtime]] under the hood.

_read more on Runtimes [here](https://docs.rs/tokio/latest/tokio/runtime/struct.Runtime.html)_