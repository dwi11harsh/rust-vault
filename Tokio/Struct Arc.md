read more on [Struct Arc](https://doc.rust-lang.org/nightly/alloc/sync/struct.Arc.html)

A thread-safe reference-counting pointer.
- This may not be supported by all platforms.
- this may be detected using `#[cfg(target_has_atomic = "ptr")]`.
```rust
pub struct Arc<T: ?Sized, A: Allocator = Global> { /* private fields */ }
```

```rust
// Sidequest: A simple example of usage of Arc
use std::sync::Arc;

// Arc’ stands for ‘Atomically Reference Counted’
let mut data = Arc::new(vec![1,2,3]);

// This will clone the vector only if there are other references to it
Arc::make_mut(&mut data).push(4);
```

## Cloning references
Creating a new reference from an existing reference-counted pointer is done using `Clone` trait implemented for `Arc<T>` and `Weak<T>`
```rust
use std::sync::Arc;
let foo = Arc::new(vec![1.0, 2.0, 3.0]);
// The two syntaxes below are equivalent
let a = foo.clone();
let b = Arc::clone(&foo);
// a, b, and foo are all Arcs that point to the same memory location
```
