---
title: "Tasks & Trackers (nitori_runtime, nitori_runtime_tokio)"
linkTitle: Tasks & Trackers
weight: 20
toc: true
aliases:
  - /docs/nitori/runtime/tasks/
params:
  docsCrates:
    - nitori
---

`nitori_runtime` (`#![forbid(unsafe_code)]`, `#![no_std]` with `core` alone when `default-features = false`) abstracts async task spawning, blocking thread-pool offload, and structured task draining, while `nitori_runtime_tokio` binds those traits to an existing Tokio runtime.

---

## 1. Core traits and graceful draining (`nitori_runtime`)

### `Spawn`, `SpawnBlocking`, `Runtime`, and `TaskHandle` (`core`-only)

Defined in [`nitori_runtime/src/lib.rs:36–111`](https://github.com/opengensokyonet/nitori/blob/main/crates/nitori_runtime/src/lib.rs#L36-L111):

- **`Spawn: Clone + Send + Sync + 'static`**: spawns `Future + Send + 'static` tasks and returns an exclusive `Self::TaskHandle<T>`.
- **`#[must_use] TaskHandle<T>: Future<Output = Result<T, TaskJoinError>> + Send + 'static`**:
  - **Dropping** a handle requests cancellation immediately without blocking for cleanup (if a result was already produced, `T` is dropped synchronously, so keep `T::drop` non-blocking).
  - Call **`abort(&mut self)`** and then `.await` the handle to wait for cleanup to finish.
  - Call **`detach(self)`** to give up the result and let the task run independently until exit or runtime shutdown.
- **`TaskJoinError`**: distinguishes `Cancelled` (task aborted or runtime shut down) from `Panicked` (task or blocking closure panicked).
- **`SpawnBlocking: Clone + Send + Sync + 'static`**: submits `FnOnce() -> T + Send + 'static` synchronous work to a blocking pool (e.g., OS certificate verification or blocking syscalls). Dropping `Self::Blocking<T>` stops waiting without blocking the executor and cancels queued work when possible.
- **`Runtime: Spawn`**: pairs task spawning with a thread-safe `MonotonicClock` (`clock(&self) -> Self::Clock`, requiring `Sleep: Send + 'static` and `Instant: Send + Sync + 'static`) in the same time domain. Add `+ SpawnBlocking` when blocking offload is also needed.

### Structured shutdown (`TaskTracker`, requires `std`)

With the default `std` feature enabled, [`nitori_runtime/src/tracker.rs`](https://github.com/opengensokyonet/nitori/blob/main/crates/nitori_runtime/src/tracker.rs) adds **`TaskTracker`**:

- **`spawn(&self, spawner, future)`** / **`spawn_detached(&self, spawner, future)`**: registers a task before submission; returns `Err(TaskTrackerClosedError)` (dropping the future without calling `spawner`) once closed.
- **`token(&self) -> Result<TaskTrackerToken, TaskTrackerClosedError>`**: tracks work managed outside `Spawn` via an RAII `#[must_use]` token held until cleanup finishes.
- **`close(&self)`**: permanently stops new registrations without cancelling already-running tasks.
- **`wait_idle(&self) -> WaitIdle`**: returns an independently cancellable future that completes only once the tracker is closed **and** every active task/token has exited (handling panics, cancellations, and unwinding wakers safely).

---

## 2. Tokio backend (`nitori_runtime_tokio`)

`nitori_runtime_tokio` (`#![forbid(unsafe_code)]`, `std`) adapts an existing Tokio runtime handle without owning or constructing a runtime ([`nitori_runtime_tokio/src/lib.rs`](https://github.com/opengensokyonet/nitori/blob/main/crates/nitori_runtime_tokio/src/lib.rs)):

- **`TokioRuntime::from_handle(Handle)`** / **`TokioRuntime::try_current()`** (`CurrentRuntimeError::{MissingContext, ThreadLocalDestroyed}`): wraps a `tokio::runtime::Handle` and implements `Spawn`, `SpawnBlocking`, and `Runtime`.
- **`TokioTaskHandle<T>`** and **`TokioBlocking<T>`**: abort the underlying `tokio::task::JoinHandle` on `Drop` unless `detach()` was called, and map Tokio `JoinError` into `TaskJoinError::{Cancelled, Panicked}` (safely catching secondary panics when dropping a panic payload).
- **`TokioHandleClock`**: returned by `TokioRuntime::clock()`. Unlike bare [`TokioClock`](/docs/0.1-alpha/nitori/runtime/clocks/#2-production-runtime-adapter-nitori_clock_tokiotokioclock), it enters `self.handle.enter()` around `now()` and `sleep_until()`, making it usable even from threads outside the runtime context (still requiring Tokio's time driver to be enabled).

> **Example type: Integration excerpt** — spawning async and blocking tasks over `TokioRuntime`, from [`nitori/crates/nitori_runtime_tokio/src/lib.rs:8–17`](https://github.com/opengensokyonet/nitori/blob/main/crates/nitori_runtime_tokio/src/lib.rs#L8-L17) (executed by `cargo test --locked -p nitori_runtime_tokio --doc`).

```rust
use nitori_runtime::{Spawn, SpawnBlocking};
use nitori_runtime_tokio::TokioRuntime;

let host = tokio::runtime::Builder::new_current_thread()
    .enable_time()
    .build()
    .unwrap();
let runtime = TokioRuntime::from_handle(host.handle().clone());
let task = runtime.spawn(async { 21 });
let value = host.block_on(task).unwrap();
assert_eq!(host.block_on(runtime.spawn_blocking(move || value * 2)), Ok(42));
```
