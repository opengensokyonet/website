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

`nitori_sync` (`#![no_std]` with `alloc`; default `std` feature adds `MutexSynchronization`) lets protocol libraries stay generic over a single host-chosen synchronization strategy ([`nitori_sync/src/lib.rs`](https://github.com/opengensokyonet/nitori/blob/main/crates/nitori_sync/src/lib.rs), [`src/share.rs`](https://github.com/opengensokyonet/nitori/blob/main/crates/nitori_sync/src/share.rs)).

---

## 1. `SharedState` and host-chosen `Synchronization`

### Mutable and shared access

`MutState::with_mut` borrows state through a mutable handle. `Exclusive<T>` stores `T` inline. Use `Exclusive::new(value)` to start with owned state and `into_inner()` to recover it. `SharedState: MutState` adds `with` through a shared reference. Neither trait requires `Clone`. The same driver can therefore accept exclusive ownership, a borrowed cell or a shared handle.

### `SharedState`

`SharedState` models state whose holders borrow `&mut Self::State` for one short, synchronous, non-reentrant closure:

- **`with(&self, op: impl FnOnce(&mut Self::State) -> R) -> R`**: acquires the borrow/lock for the duration of `op`.
- **`with_mut(&mut self, op)`**: bypasses runtime borrow/lock checks when the wrapper already has exclusive `&mut` access (`RefCell::get_mut`, `Mutex::get_mut`).
- **Built-in implementations:** `RefCell<T>` (panics on re-entrant borrow), `std::sync::Mutex<T>` (with `std`; recovers poisoned locks via `PoisonError::into_inner` so driver-level panic isolation handles errors cleanly), plus forwarding impls for `&S`, `&mut S`, `Rc<S>`, and `Arc<S>`.

### `Synchronization`

A library parameterizes its types over `S: Synchronization`, calls `S::share(state)` once, and clones `S::SharedState<T>` across handles:

- **`RefCellSynchronization`** creates `Rc<RefCell<T>>` with `LocalShare` as its default share requirement. Single-threaded, `!Send`, `!Sync`, zero atomic overhead; works in `#![no_std]` + `alloc`.
- **`MutexSynchronization`** (`std`) creates `Arc<std::sync::Mutex<T>>` with `SyncShare` as its default share requirement. Multi-threaded; handles are `Send + Sync` whenever `T: Send`.

### Deferred callbacks and wakes

`nitori_sync::transact` gives its closure the state, a `Later` callback list and a `Wakes` buffer. Clone the task waker before entry. Queue callbacks with `later.defer`, notifications with `wakes.wake` and obsolete wakers with `wakes.discard`. After the borrow ends, callbacks run in registration order, then waker actions run in queue order. For nested borrows, keep a `HeldWakes` outside the outermost guard.

With `std` and unwinding enabled, a panic in one wake does not starve the remaining waiters. The first panic resumes after delivery. Without `std`, panics propagate directly.

### Intrusive waiters and writer turns

- `WaitQueue` selects the oldest waiter or wakes all waiters in FIFO order. `Wait::poll_if` checks a condition and registers the wait under one borrow.
- `TurnQueue` serializes message writers. Pin a `Turn`, await `acquire()` and call `finish()` on the grant when the message is complete. Cancellation passes the grant on, even if the selected writer has not run yet.
- Nodes live in pinned operations. Keep the same queue reachable through the projection. Drop operations outside the state borrow and close the queue to wake sleepers before teardown.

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

## 3. Tracking independent owners

`Holder` tracks ownership of an operation separately from references to its state. Start with `holder::Sole::new(data)`. Use `IntoShared` when clones are needed. Have every owner consume its token through `into_last()` to recover the data on the final release, or `let_go()` for a boolean. Dropping a token silently forfeits its opportunity to observe that event.
