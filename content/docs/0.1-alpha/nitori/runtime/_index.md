---
title: "Host & Runtime Traits (nitori_clock, nitori_runtime, nitori_sync)"
linkTitle: Host & Runtime
weight: 60
toc: true
sidebar:
  open: false
aliases:
  - /docs/nitori/runtime/
  - /docs/crates/runtime-and-errors/
params:
  docsCrates:
    - nitori
---

Protocol cores across Open Gensokyo Network (`kasen`, `sakuya`, `kosuzu`, `hatate`, `yukari`, `mystia`) never hardcode Tokio, OS threads, or `std::sync::Mutex`. Instead, Nitori isolates host-environment dependencies behind **three minimal trait layers**—pushing every concrete runtime choice to the application boundary so protocol state machines run identically in production multi-threaded Tokio servers, single-threaded `!Send` executors, deterministic in-memory simulations, and `#![no_std]` targets.

Understanding these three host abstractions comes directly before [Connection Drivers (`nitori_driver`)](/docs/0.1-alpha/nitori/drivers/), because every driver composition is parameterized by a `MonotonicClock` and hosted externally behind a `Synchronization` strategy.

{{< cards >}}
  {{< card link="clocks" title="1. Clocks (nitori_clock, nitori_clock_tokio)" subtitle="MonotonicClock (core-only) vs. TLS calendar wall clock, overflow-safe checked_add, and TokioClock millisecond granularity." >}}
  {{< card link="tasks" title="2. Tasks & Trackers (nitori_runtime, nitori_runtime_tokio)" subtitle="Spawn, SpawnBlocking, Runtime, #[must_use] TaskHandle, TaskTracker graceful drain, and TokioRuntime." >}}
  {{< card link="sync" title="3. Synchronization (nitori_sync)" subtitle="SharedState, host-chosen RefCellSynchronization vs. MutexSynchronization, LocalShare/SendShare/SyncShare, and IntoShared." >}}
{{< /cards >}}

---

## Why three separate host traits?

- `nitori_clock` provides monotonic time for deadlines. Substitute a manual clock in tests or use `nitori_clock_tokio::TokioClock` in a Tokio runtime.
- `nitori_runtime` defines task ownership and cancellation. Its `std` feature adds `TaskTracker`, and `nitori_runtime_tokio` supplies `TokioRuntime`.
- `nitori_sync` separates mutable access from the choice of shared storage. Use `Exclusive` for owned state, `RefCellSynchronization` for local sharing or `MutexSynchronization` with `std` for threaded hosts.

In the `nitori` umbrella crate (`0.1.0-alpha.3`), enabling `features = ["tokio"]` enables `std`, `clock`, `runtime`, `nitori_clock_tokio`, and `nitori_runtime_tokio` together ([`nitori/Cargo.toml:44`](https://github.com/opengensokyonet/nitori/blob/main/crates/nitori/Cargo.toml#L44)).
