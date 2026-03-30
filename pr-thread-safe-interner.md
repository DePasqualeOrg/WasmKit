# PR: Make Interner thread-safe for concurrent multi-Store execution

## Summary

`Engine.funcTypeInterner` is shared across all `Store` instances that reference the same `Engine`. When multiple stores execute on different threads (each with its own store, as documented), `intern()` and `resolve()` race on the interner's internal dictionary and array, causing crashes.

This adds `os_unfair_lock` synchronization to `Interner` so that concurrent multi-store execution is safe.

## Problem

The `Engine` documentation says "Typically, you will need a single engine instance per application." The natural usage pattern is one shared engine with a separate store per execution context, potentially on different threads:

```swift
let engine = Engine()

// Thread 1
let store1 = Store(engine: engine)
let instance1 = try module.instantiate(store: store1, imports: imports1)

// Thread 2
let store2 = Store(engine: engine)
let instance2 = try module.instantiate(store: store2, imports: imports2)
```

During instantiation and lazy compilation, both threads call `engine.funcTypeInterner.intern()` and `engine.funcTypeInterner.resolve()` concurrently. Since `Interner` has no synchronization, this is a data race on `itemByIntern` (array) and `internByItem` (dictionary).

The crash manifests as an uncaught `NSException` in `libdispatch` (`_dispatch_worker_thread2`), with no Swift-level error.

## Fix

Add `os_unfair_lock` to `Interner.intern()` and `Interner.resolve()`. The lock is lightweight (32 bytes, no syscall on the uncontended path) and the critical sections are small (dictionary lookup + optional array append).

## Testing

Verified with a test harness that runs 3 concurrent module instantiations sharing one engine. Before this fix, the test crashes intermittently. After the fix, it passes reliably.
