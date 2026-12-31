---
title: "Synchronization (nitori_sync)"
linkTitle: Synchronization
weight: 30
toc: true
aliases:
  - /docs/nitori/runtime/sync/
params:
  docsCrates:
    - nitori
---

When multiple handles share a connection driver or protocol endpoint—for example an HTTP/2 connection in `kosuzu` or a shared stream table—hardcoding `Arc<std::sync::Mutex<T>>` penalizes single-threaded and `#![no_std]` hosts, whereas hardcoding `Rc<RefCell<T>>` prevents multi-threaded executors from sending handles across threads.

`nitori_sync` (`#![no_std]` with `alloc`, `#![forbid(unsafe_code)]`; default `std` feature adds `MutexSynchronization`) lets protocol libraries stay generic over a single host-chosen synchronization strategy ([`nitori_sync/src/lib.rs`](https://github.com/opengensokyonet/nitori/blob/main/crates/nitori_sync/src/lib.rs), [`src/share.rs`](https://github.com/opengensokyonet/nitori/blob/main/crates/nitori_sync/src/share.rs)).

---

## 1. `SharedState` and host-chosen `Synchronization`

### `SharedState`

`SharedState` models state whose holders borrow `&mut Self::State` for one short, synchronous, non-reentrant closure:

- **`with(&self, op: impl FnOnce(&mut Self::State) -> R) -> R`**: acquires the borrow/lock for the duration of `op`.
- **`with_mut(&mut self, op)`**: bypasses runtime borrow/lock checks when the wrapper already has exclusive `&mut` access (`RefCell::get_mut`, `Mutex::get_mut`).
- **Built-in implementations:** `RefCell<T>` (panics on re-entrant borrow), `std::sync::Mutex<T>` (with `std`; recovers poisoned locks via `PoisonError::into_inner` so driver-level panic isolation handles errors cleanly), plus forwarding impls for `&S`, `&mut S`, `Rc<S>`, and `Arc<S>`.

### `Synchronization`

A library parameterizes its types over `S: Synchronization`, calls `S::share(state)` once, and clones `S::SharedState<T>` across handles:

| Strategy | `SharedState<T>` | `DefaultShare` | Thread safety & target profile |
| --- | --- | --- | --- |
| **`RefCellSynchronization`** | `Rc<RefCell<T>>` | `LocalShare` | Single-threaded, `!Send`, `!Sync`, zero atomic overhead; works in `#![no_std]` + `alloc`. |
| **`MutexSynchronization`** (`std`) | `Arc<std::sync::Mutex<T>>` | `SyncShare` | Multi-threaded; handles are `Send + Sync` whenever `T: Send`. |

### Why protocol cores do not hardcode `tokio::sync::Mutex`

Protocol state transitions inside [`nitori_driver`](/docs/0.1-alpha/nitori/drivers/) are **synchronous, bounded steps**—they never `.await` while holding the state lock. Pairing `SharedState` with [`OuterWake`](/docs/0.1-alpha/nitori/drivers/#5-borrow-free-waking-outerwake-deferred-teardown-endednodes-and-panic-isolation) guarantees that external `Waker::wake()` calls and dropped `EndedNodes` execute *after* the `with(...)` closure releases the `RefCell` borrow or `std::sync::Mutex` guard, avoiding both async-mutex overhead and re-entrant deadlocks.

---

## 2. Share requirements (`LocalShare`, `SendShare`, `SyncShare`) and `IntoShared`

When an exclusive handle converts into a cloneable shared handle, `nitori_sync` lets the caller specify the exact thread-sharing requirement via three sealed marker types ([`nitori_sync/src/share.rs:1–156`](https://github.com/opengensokyonet/nitori/blob/main/crates/nitori_sync/src/share.rs#L1-L156)):

- **`LocalShare`**: `Clone` (clones remain on one thread; can use `Rc`).
- **`SendShare`**: `Clone + Send` (clones can move across threads; uses `Arc`).
- **`SyncShare`**: `Clone + Send + Sync` (clones can move and be referenced concurrently across threads).
- **`SatisfiesShare<R>`**: sealed trait automatically implemented for every type meeting `R`; prevents external crates from fabricating custom share tiers.
- **`IntoShared<R>`**: turns an exclusive handle into `Self::Shared: SatisfiesShare<R>`. Supporting `SendShare` does *not* force `LocalShare` callers to pay for atomic refcounts—a type can implement both with `Rc` and `Arc` respectively.
- **`IsExclusive`**: checks whether no other holder can currently operate the shared resource (`is_exclusive(&self) -> bool`).

> **Example type: Integration excerpt** — choosing `Rc` for `LocalShare` vs. `Arc` for `SendShare`, from [`nitori/crates/nitori_sync/src/share.rs:84–112`](https://github.com/opengensokyonet/nitori/blob/main/crates/nitori_sync/src/share.rs#L84-L112) (executed by `cargo test --locked -p nitori_sync --doc`).

```rust
use std::{rc::Rc, sync::Arc};
use nitori_sync::{IntoShared, LocalShare, SendShare};

struct Ticket(u64);

impl IntoShared<LocalShare> for Ticket {
    type Shared = Rc<Ticket>;
    fn into_shared(self) -> Rc<Ticket> {
        Rc::new(self)
    }
}

impl IntoShared<SendShare> for Ticket {
    type Shared = Arc<Ticket>;
    fn into_shared(self) -> Arc<Ticket> {
        Arc::new(self)
    }
}

fn split<R, H: IntoShared<R>>(handle: H) -> [H::Shared; 2] {
    let shared = handle.into_shared();
    [shared.clone(), shared]
}

let [kept, given] = split::<LocalShare, _>(Ticket(7));
assert_eq!(kept.0, given.0);
```
