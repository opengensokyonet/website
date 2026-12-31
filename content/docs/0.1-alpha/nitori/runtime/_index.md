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

| Concern | Abstract trait crate (`no_std`) | Concrete `std` / Tokio adapter | Why kept separate from protocol cores |
| --- | --- | --- | --- |
| **Monotonic time & sleep** | `nitori_clock` (`core`-only) | `nitori_clock_tokio` (`TokioClock`) | Lets `nitori_driver` and `nitori_driver_timer` run on deterministic manual clocks in tests and replay without waking real OS timers, while keeping calendar UTC wall time separate for X.509/TLS. |
| **Async & blocking tasks** | `nitori_runtime` (`core`-only; `std` adds `TaskTracker`) | `nitori_runtime_tokio` (`TokioRuntime`, `TokioHandleClock`) | Gives endpoints explicit task ownership (`#[must_use] TaskHandle`), non-blocking cancellation, blocking-pool offload (e.g., platform certificate verification), and structured shutdown without binding to one executor. |
| **Shared mutable state** | `nitori_sync` (`no_std` + `alloc`; `std` adds `MutexSynchronization`) | `RefCellSynchronization` (`no_std`) / `MutexSynchronization` (`std`) | Lets a single library compile either as zero-lock single-threaded `Rc<RefCell<T>>` or multi-threaded `Arc<Mutex<T>>`, chosen once by the host. |

In the `nitori` umbrella crate (`0.1.0-alpha.2`), enabling `features = ["tokio"]` enables `std`, `clock`, `runtime`, `nitori_clock_tokio`, and `nitori_runtime_tokio` together ([`nitori/Cargo.toml:44`](https://github.com/opengensokyonet/nitori/blob/main/crates/nitori/Cargo.toml#L44)).
