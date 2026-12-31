---
title: "Clocks (nitori_clock, nitori_clock_tokio)"
linkTitle: Clocks
weight: 10
toc: true
aliases:
  - /docs/nitori/runtime/clocks/
params:
  docsCrates:
    - nitori
---

Time-driven protocol logic—QUIC loss detection and idle timeouts, HTTP/2 ping and graceful-shutdown deadlines, NAT hole-punching retries, and MOQT keepalives—needs monotonic timestamps and async sleep futures without binding protocol state machines to a specific runtime.

---

## 1. `nitori_clock::MonotonicClock` (`#![no_std]`, `core`-only)

`nitori_clock` (`#![forbid(unsafe_code)]`, zero `alloc`, zero `std`) defines one trait, `MonotonicClock: Clone`, providing monotonic instants and an async sleep future ([`nitori_clock/src/lib.rs:23–51`](https://github.com/opengensokyonet/nitori/blob/main/crates/nitori_clock/src/lib.rs#L23-L51)):

| Associated item / method | Role |
| --- | --- |
| `type Instant: Ord + Copy + Add<Duration, Output = Self::Instant> + Sub<Output = Duration> + Debug` | Monotonic point in time; subtracting an earlier instant from a later one yields the elapsed `Duration`. |
| `type Sleep: Future<Output = ()>` | Future that completes once the clock reaches the target instant (need not be resettable). |
| `now(&self) -> Self::Instant` | Current instant. [`nitori_driver`](/docs/0.1-alpha/nitori/drivers/) samples `now()` once per item/loan and exposes it via `&LentClock<C>`. |
| `checked_add(&self, at, by) -> Option<Self::Instant>` | Overflow-safe addition for unbounded timeouts (e.g., peer-negotiated idle timeouts). Returns `None` if past the clock's representable or sleepable limit, guaranteeing every returned instant is valid for `sleep_until`. |
| `sleep_until(&self, at) -> Self::Sleep` | Creates a timer that completes at `at` (deadlines in the past resolve immediately). |
| `timer_granularity(&self) -> Duration` | Precision achieved by `sleep_until` (used by recovery and pacing calculations such as QUIC `kGranularity`). |

> **Example type: Integration excerpt** — writing clock-generic deadline code with a `core`-only `FixedClock`, from [`nitori/crates/nitori_clock/README.md`](https://github.com/opengensokyonet/nitori/blob/main/crates/nitori_clock/README.md) (executed by `cargo test --locked -p nitori_clock --doc`).

```rust
use core::{future::Ready, time::Duration};
use nitori_clock::MonotonicClock;

#[derive(Clone)]
struct FixedClock(Duration);

impl MonotonicClock for FixedClock {
    type Instant = Duration;
    type Sleep = Ready<()>;

    fn now(&self) -> Duration {
        self.0
    }
    fn checked_add(&self, at: Duration, by: Duration) -> Option<Duration> {
        at.checked_add(by)
    }
    fn sleep_until(&self, _at: Duration) -> Self::Sleep {
        core::future::ready(())
    }
    fn timer_granularity(&self) -> Duration {
        Duration::from_millis(1)
    }
}

fn deadline_after<C: MonotonicClock>(clock: &C, timeout: Duration) -> Option<C::Instant> {
    clock.checked_add(clock.now(), timeout)
}

let clock = FixedClock(Duration::from_secs(10));
assert_eq!(deadline_after(&clock, Duration::from_secs(5)), Some(Duration::from_secs(15)));
assert_eq!(deadline_after(&clock, Duration::MAX), None);
```

---

## 2. Production runtime adapter: `nitori_clock_tokio::TokioClock`

`TokioClock` (`#![forbid(unsafe_code)]`, `std`) binds `MonotonicClock` to the active Tokio runtime ([`nitori_clock_tokio/src/lib.rs:27–58`](https://github.com/opengensokyonet/nitori/blob/main/crates/nitori_clock_tokio/src/lib.rs#L27-L58)):

- Uses `std::time::Instant` (converted from `tokio::time::Instant::now().into_std()`) and `tokio::time::Sleep`, reporting `timer_granularity()` as **`Duration::from_millis(1)`**.
- Because Tokio rounds sleep deadlines up to its next millisecond tick (and panics if rounding overflows `Instant`), `TokioClock::checked_add` reserves 1 ms of headroom and returns `None` when adding `by` would enter the final millisecond; direct `sleep_until` calls in that final millisecond clamp to the latest safe deadline.
- `sleep_until` must be called inside a Tokio runtime with its time driver enabled. When calling from threads outside the runtime, use [`nitori_runtime_tokio::TokioHandleClock`](/docs/0.1-alpha/nitori/runtime/tasks/#2-tokio-backend-nitori_runtime_tokio), which enters the captured runtime `Handle` around `now()` and `sleep_until()`.

---

## 3. Why calendar wall-clock time is intentionally separate

`MonotonicClock` never reports calendar UTC time, because system wall clocks can jump backward or forward (NTP adjustments, manual changes) and would break timeout and RTT monotonicity. Conversely, X.509 certificate validity windows and TLS 1.3 session-ticket lifetimes genuinely require calendar UTC time—which `kasen_handshake::clock::Clock` supplies separately via `UtcDateTime` (`SystemClock` under `std`, or a deterministic `ManualClock` for tests and replay).

---

## Next step

To attach a deadline table and root sleep call to a connection driver on top of `MonotonicClock`, see [Driver Timers (`nitori_driver_timer`)](/docs/0.1-alpha/nitori/drivers/timers/).
