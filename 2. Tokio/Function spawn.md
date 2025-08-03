```rust
pub fn spawn<F>(future:F) -> JoinHandle<F::Output>
where
	F:Future + Send + 'static,
	F::Output: Send + 'static,
```

- Spawns a new asynchronous task, returning a [[Struct JoinHandle|JoinHandle]] for it.
- <span style="color:rgb(246, 250, 112)">The provided future will start running in the background</span> immediately when `spawn` is called, <span style="color:rgb(246, 250, 112)">even if you don't await</span> the returned [[Struct JoinHandle|JoinHandle]].
- The spawned task may execute on the current thread, or it may be sent to a different thread to be executed. The specifics depend on the current [[Runtime Configurations|Runtime]] configuration
- `spawn` will not synchronously poss the task being spawned and therefore does not pose the risk of deadlock.
- <span style="color:rgb(223, 73, 103)">But, there is no guarantee that the spawned task will execute to completion. When a runtime is shutdown, all outstanding tasks are dropped, regardless of the lifecycle of that task</span> .

Here's what to do if finishing the task is a must before runtime shuts down for good:
###### 1. `await` at the end of main
```rust
#[tokio::main]

async fn main() {
	let handle = tokio::spawn(greet());
	
	println!("at main before await");
	// more work...
	handle.await.unwrap();
	println!("at main after await");
}

  

async fn greet() {
	// some async stuff
	println!("at async greet");
}
```
O/P:
```txt
at async greet
at main before await
at main after await
```

###### 2. with explicit yielding
```rust
#[tokio::main]

async fn main() {
	let handle = tokio::spawn(greet(String::from("from main")));
	call_greet().await;
	println!("at main before await");
	
	// more work...
	handle.await.unwrap();
	println!("at main after await");
}

  

async fn greet(str: String) {
	// some async stuff
	println!("called greet from : {str}");
}

  

async fn call_greet() {

	println!("at call_greet");
	
	let task = tokio::spawn(greet(String::from("from call_greet")));
	
	// Yield to allow task to start
	tokio::task::yield_now().await;
	println!("at call_greet after yield");
	
	// Explicitly wait for completion
	task.await.expect("Task failed");
}
```

```txt
at call_greet
called greet from : from main
at call_greet after yield
called greet from : from call_greet
at main before await
at main after await
```
###### 3. For multiple task
```rust
let task1 = tokio::spawn(greet(String::from("task 1")));
let task2 = tokio::spawn(greet(String::from("task 2")));

// wait for all tasks
let _ = tokio::join!(task1, task2);
```

