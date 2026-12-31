---
title: "Driver Timers (nitori_driver_timer)"
linkTitle: Driver Timers
weight: 10
toc: true
aliases:
  - /docs/nitori/timers/
  - /docs/nitori/drivers/timers/
params:
  docsCrates:
    - nitori
---

[`nitori_driver`](/docs/0.1-alpha/nitori/drivers/) itself has no built-in timer subsystem—it depends on [`nitori_clock::MonotonicClock`](/docs/0.1-alpha/nitori/runtime/clocks/) only for sampling timestamps into `&LentClock<C>`. Instead, `nitori_driver_timer` (`#![no_std]` with `alloc`; default `std` feature forwards `nitori_driver/std` so compositions stay `Send`) ships an ordinary driver part—**`nitori_driver_timer::Part<Q>`**—that attaches a **`TimerTable<Clock, Priority>`** component and a root timer call (**`FireTimers`**) to your composition.

For `MonotonicClock`, `TokioClock` granularity/overflow guarantees, and why TLS calendar wall-clock time is kept separate, see [Clocks (`nitori_clock`, `nitori_clock_tokio`)](/docs/0.1-alpha/nitori/runtime/clocks/).

---

## 1. Scheduling, cancellation, and priority contracts

- **One deadline per waker (`set`):** Calling `table.set(at, &waker, priority)` registers a one-shot wake for that `ComponentWaker`. Calling `set` again for the same waker **replaces** its previous deadline (a component tracking multiple timeouts registers whichever expires earliest).
- **Cancellation (`clear`):** Calling `table.clear(&waker)` cancels a pending entry; components that set timers should clear their entry in `Component::end`.
- **Priority & earlier-deadline wakeup (`TimerCallPriority`):** Your priority type implements `TimerCallPriority` (`const TIMER_CALL: Self`). Whenever `set` moves the earliest deadline earlier, `TimerTable` wakes the root `FireTimers` call at `TIMER_CALL` so it re-arms its `MonotonicClock::sleep_until` to the new earliest instant. When due, `FireTimers` wakes every expired component at the priority supplied to `set`.
- **Composition-independent numbering:** `nitori_driver_timer::Part<Q>` carries the same type-level number in every composition; `Q` itself does not need `#[derive(Numbered)]`.

---

## 2. Runnable example: scheduling, re-arming, firing, and clearing timers

> **Example type: Runnable example** — adapted from [`nitori/crates/nitori_driver_timer/tests/timer.rs:45–110`](https://github.com/opengensokyonet/nitori/blob/main/crates/nitori_driver_timer/tests/timer.rs) and [`tests/common/mod.rs`](https://github.com/opengensokyonet/nitori/blob/main/crates/nitori_driver_timer/tests/common/mod.rs).
>
> **Dependencies:** `nitori_clock = "0.1.0-alpha.2"`, `nitori_driver = "0.1.0-alpha.2"`, `nitori_driver_timer = "0.1.0-alpha.2"` (direct dependencies required for `part!` / `composition!`). Run with `cargo run` on `nightly-2026-12-22`; exits with status `0` after asserting that (1) a 30 s deadline does not fire early, (2) resetting the same waker to 5 s re-arms the clock, (3) advancing the clock to 5 s wakes `Idle`, and (4) clearing a subsequent 20 s deadline prevents firing at 25 s.

```rust
#![feature(impl_trait_in_assoc_type)]

use std::{
    future::Future,
    pin::Pin,
    sync::{
        Arc, Mutex,
        atomic::{AtomicUsize, Ordering},
    },
    task::{Context, Poll, Waker},
    time::Duration,
};
use nitori_driver::{
    component::{ArgsOf, Build, Component, Part, PartList},
    composition,
    driver::{Driver, ViewField},
    export_needs,
    id::Numbered,
    need::{Pos, Ref, View},
    nitori_hetero::{List, list, list::List0, list_pat},
    part,
    structure::{KeyAddress, NodeKind},
};
use nitori_driver_timer::{TimerCallPriority, TimerTable};

// Deterministic teaching clock only: each `Pending` poll appends to `waiting`
// without deduplicating or removing cancelled sleeps. Production clocks (such as
// `nitori_clock_tokio::TokioClock`) must handle re-registration and drop cleanup.
#[derive(Clone, Default)]
struct ManualClock(Arc<Mutex<ClockState>>);

#[derive(Default)]
struct ClockState {
    now: Duration,
    scheduled: Vec<Duration>,
    waiting: Vec<(Duration, Waker)>,
}

impl ManualClock {
    fn advance(&self, to: Duration) {
        let due: Vec<Waker> = {
            let mut state = self.0.lock().unwrap();
            state.now = to;
            let (due, rest): (Vec<_>, Vec<_>) =
                std::mem::take(&mut state.waiting).into_iter().partition(|(at, _)| *at <= to);
            state.waiting = rest;
            due.into_iter().map(|(_, waker)| waker).collect()
        };
        for waker in due {
            waker.wake();
        }
    }

    fn take_scheduled(&self) -> Vec<Duration> {
        std::mem::take(&mut self.0.lock().unwrap().scheduled)
    }
}

struct ManualSleep {
    clock: ManualClock,
    at: Duration,
}

impl Future for ManualSleep {
    type Output = ();
    fn poll(self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<()> {
        let mut state = self.clock.0.lock().unwrap();
        if state.now >= self.at {
            return Poll::Ready(());
        }
        state.waiting.push((self.at, cx.waker().clone()));
        Poll::Pending
    }
}

impl nitori_clock::MonotonicClock for ManualClock {
    type Instant = Duration;
    type Sleep = ManualSleep;
    fn now(&self) -> Duration {
        self.0.lock().unwrap().now
    }
    fn checked_add(&self, at: Duration, by: Duration) -> Option<Duration> {
        at.checked_add(by)
    }
    fn sleep_until(&self, at: Duration) -> ManualSleep {
        self.0.lock().unwrap().scheduled.push(at);
        ManualSleep {
            clock: self.clone(),
            at,
        }
    }
    fn timer_granularity(&self) -> Duration {
        Duration::ZERO
    }
}

#[derive(Clone, Copy, PartialEq, Eq, PartialOrd, Ord)]
struct Level(u8);
impl TimerCallPriority for Level {
    const TIMER_CALL: Self = Level(2);
}

#[derive(Numbered)]
struct Conn;
impl NodeKind for Conn {
    type Children = List0;
}

#[derive(Numbered)]
struct Idle(Arc<AtomicUsize>);
#[export_needs]
impl<L: PartList<L>> Build<Base, L, Conn> for Idle {
    fn build<P: Pos>(
        _: &mut (),
        own: &Arc<AtomicUsize>,
        _: &ArgsOf<L>,
        _: View<'_, List0, P>,
    ) -> Self {
        Idle(Arc::clone(own))
    }
}
#[export_needs]
impl<L: PartList<L>> Component<Base, L, Conn> for Idle {
    type Needs = List![Ref<Self>];
    fn wake<P: Pos>(view: View<'_, Self::Needs, P>) {
        let list_pat![me] = view;
        me.0.fetch_add(1, Ordering::Relaxed);
    }
}

#[derive(Numbered)]
struct Base;
part! {
    impl<L> Part<L> for Base {
        type Args = Arc<AtomicUsize>;
        components [Conn: [Idle]];
    }
}

type Table = TimerTable<ManualClock, Level>;

struct Q;
composition! {
    impl for Q: Conn, ManualClock, Level;
    parts [Base, nitori_driver_timer::Part<Q>];
    views { ConnView for Conn; }
}

fn poll_once(driver: &mut Driver<Q>) {
    let _ = Pin::new(driver).poll(&mut Context::from_waker(Waker::noop()));
}

fn main() {
    let clock = ManualClock::default();
    let wakes = Arc::new(AtomicUsize::new(0));
    let mut driver = Driver::<Q>::new(clock.clone(), (), list![wakes.clone(), ()], Level(0));

    // 1. Register a 30s deadline; polling before it expires does not wake `Idle`.
    driver
        .operate(&KeyAddress::here(), |mut view| {
            let at = view.clock.checked_add(view.clock.now(), Duration::from_secs(30)).unwrap();
            let waker = ViewField::<Idle>::waker(&view);
            ViewField::<Table>::field_mut(&mut view).set(at, &waker, Level(1));
        })
        .unwrap()
        .unwrap();
    poll_once(&mut driver);
    assert_eq!(clock.take_scheduled(), [Duration::from_secs(30)]);
    assert_eq!(wakes.load(Ordering::Relaxed), 0);

    clock.advance(Duration::from_secs(4));
    poll_once(&mut driver);
    assert_eq!(wakes.load(Ordering::Relaxed), 0);

    // 2. Replacing the same waker with an earlier 5s deadline re-arms the clock sleep.
    driver
        .operate(&KeyAddress::here(), |mut view| {
            let waker = ViewField::<Idle>::waker(&view);
            ViewField::<Table>::field_mut(&mut view).set(Duration::from_secs(5), &waker, Level(1));
        })
        .unwrap()
        .unwrap();
    poll_once(&mut driver);
    assert_eq!(clock.take_scheduled(), [Duration::from_secs(5)]);
    assert_eq!(wakes.load(Ordering::Relaxed), 0);

    // 3. Advancing the clock to 5s wakes the timer call, which wakes `Idle`.
    clock.advance(Duration::from_secs(5));
    poll_once(&mut driver);
    assert_eq!(wakes.load(Ordering::Relaxed), 1);

    // 4. Clearing a pending 20s deadline suppresses any wake when time passes 20s.
    driver
        .operate(&KeyAddress::here(), |mut view| {
            let waker = ViewField::<Idle>::waker(&view);
            ViewField::<Table>::field_mut(&mut view).set(Duration::from_secs(20), &waker, Level(1));
        })
        .unwrap()
        .unwrap();
    poll_once(&mut driver);
    assert_eq!(clock.take_scheduled(), [Duration::from_secs(20)]);

    driver
        .operate(&KeyAddress::here(), |mut view| {
            let waker = ViewField::<Idle>::waker(&view);
            ViewField::<Table>::field_mut(&mut view).clear(&waker);
        })
        .unwrap()
        .unwrap();
    clock.advance(Duration::from_secs(25));
    poll_once(&mut driver);
    assert_eq!(wakes.load(Ordering::Relaxed), 1);
}
```
