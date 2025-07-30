<span style="color:rgb(223, 73, 103)"><u>Green thread</u> refers to a lightweight concurrency primitive managed by a runtime environment (like Tokio) rather than the operating system kernel.
</span> 
## Characteristics of Green Threads
#### 1. User-space Management
- Managed entirely by the runtime/library (Tokio), not the OS kernel
- Created/destroyed without expensive kernel syscalls
- Context switching happens in user space (cheaper than OS thread switches)
#### 2. Lightweight
- Small stack size (often starting at ~2KB vs. OS threads' ~2MB)
- Low memory overhead (enables thousands/millions of concurrent tasks)
- Fast creation time (microseconds vs. milliseconds for OS threads)
#### 3. M:N Threading Model
- M green threads multiplexed across N OS threads (where N = CPU cores)
- Tokio's runtime automatically schedules tasks across worker threads
#### 4. Cooperative Scheduling
- Tasks yield control explicitly at `.await` points
- No preemption (unlike OS threads which can be interrupted anytime)
- Enables efficient task switching without kernel involvement

## How Tokio Implements Green Threads
```rust
#[tokio::main]
async fn main() {
	// Spawn green threads (tasks)
	let task1 = tokio::spawn(async {/* ... */});
	let task1 = tokio::spawn(async {/* ... */});

	// Tasks run concurrently on same OS thread
	tokio::join!(task1, task2);
}
```