```rust
pub struct JoinHandle<T> { /* private fields */ }
```
- Background task associated with `JoinHandle` starts running immediately when `spawn` is called even if `JoinHandle` in not awaited.
- If a `JoinHandle` is dropped, then the task continues running in the background and its return value is lost.
- Awaiting on `JoinHandle` returns a `Result`.

## Examples
###### Creation from [[Function spawn|task::spawn]]
```rust
use tokio::task;

let join_handle: task::JoinHandle<_> = task::spawn(async {
	// some work here
})
```

###### Creation from `task::spawn_blocking`
```rust
use tokio::task;

let join_handle: task::JoinHandle<_> = task::spawn_blocking(|| {
	// some blocking work herej
})
```

The generic parameter `T` in `JoinHandle<T>` is the return type of the spawned task. If the return value is an `i32`, the join handle has type `JoinHandle<i32>`:
```rust
use tokio::task;

let join_handle: task::JoinHandle<i32> = task::spawn(async {
    5 + 3
});
```

If the task does not have a return value, the join handle has type `JoinHandle<()>`:

```rust
use tokio::task;

let join_handle: task::JoinHandle<()> = task::spawn(async {
    println!("I return nothing.");
});
```

- `handle.await` doesn't give the return type directly instead it is wrapped in `Result` 
- the `?` operator has to be double chained to extract the returned value

```rust
use tokio::task;
use std::io;

#[tokio::main]
async fn main() -> io::Result<()> {
	let join_handle: task::JoinHandle<Result<i32, io::Error>> = tokio::spawn(async {
		Ok(5+3)
	});

	let result = join_handle.await??;
	assert_eq!(result, 8);
	Ok(())
}
```

- If the task panics, the error is a `JoinError` that contains the panic:
```rust
use tokio::task;
use std::io;
use std::panic;

#[tokio::main]
async fn main() -> io::Result<()> {
    let join_handle: task::JoinHandle<Result<i32, io::Error>> = tokio::spawn(async {
        panic!("boom");
    });

    let err = join_handle.await.unwrap_err();
    assert!(err.is_panic());
    Ok(())
}
```

- Child being detached and outliving its parent:
```rust
use tokio::task;
use tokio::time;
use std::time::Duration;

let original_task = task::spawn(async{
	let _detachec_task = taks::spawn(async {
		// Here we sleep to make sure that the first task returns before.
		time::sleep(Duration::from_millis(10)).await
		// This will be called, even though the JoinHandle is dropped.
		println!("♫ still alive ♫");
	});
});

original_task.await.expect("The task being joined has panicked");
println!("Original task joined.");

// We make sure that the new task has time to run, before the main task returns.

time::sleeep(Duration::from_millis(1000)).await;
```

