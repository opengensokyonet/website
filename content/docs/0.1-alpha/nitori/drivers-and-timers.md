---
title: "Drivers & Timers (nitori_driver, nitori_driver_timer)"
linkTitle: Drivers & Timers
weight: 30
toc: true
aliases:
  - /docs/nitori/drivers-and-timers/
params:
  docsCrates:
    - nitori
---

Multiplexed connections—QUIC, HTTP/2, HTTP/3, WebTransport, and MOQT—maintain a dynamic hierarchy of state (connection root, handshake/established phases, paths, streams, timers, and negotiated extensions) accessed by multiple concurrent async loops.

`nitori_driver` (`#![forbid(unsafe_code)]`, `#![no_std]` with `alloc`) coordinates that state tree under a single owner built on `nitori_call`'s `LentCall`. Protocol extensions live in separate crates, declare their state, calls, and reactions with `part!`, and assemble statically with `composition!`—eliminating virtual tables and implicit per-component locks inside the connection tree, while an outer host can still wrap `Driver<Q>` in a single-threaded `RefCell` or a `Mutex` paired with `OuterWake` when external handles share access.

## How one driver step executes

![Execution lifecycle of a single nitori_driver step with OuterWake and EndedNodes](/diagrams/driver-lifecycle.svg)

*Figure 1 — One `nitori_driver` step and borrow-free wake/teardown sequencing.*

Step sequence:
1. External host creates an `OuterWake` slot **before** borrowing or locking `Driver<Q>`, then calls `driver.with_deferred_wake(&mut slot).poll(waker)` / `.operate(...)` / `.lend(...)`.
2. Inside `Driver<Q>`, each ready item (bounded by `PollBudget`) pops the highest-priority woken `Call` or `Component`, samples the clock once, lends a compile-time-checked disjoint `View`, and on loan exit runs `Core::after_lend()` to drain deduplicated deferred reactions, queued `NodeRequest`s in submission order, queued `ComponentWake`s, and `Settle` completions.
3. After releasing the lock/borrow on `Driver<Q>`, the host calls `slot.notify()` to dispatch outer wakes and drops any `EndedNodes<Q>` returned by `driver.take_ended()`.

## Core abstractions

### 1. Typed node tree and `KeyAddress`

Protocol code defines tree structure via `NodeKind` types specifying:

- `Children`: a heterogeneous list (`nitori_hetero::List!`) of child stores—`SlotVec<Key, ChildKind>` for keyed collections (streams, paths) and `AtMostOne<ChildKind>` for optional singletons (handshake phase, recovery layer).
- `Start`: initialization data passed when adding a node.
- `Request` and `Handler`: structural request enum and its `HandleRequest` handler (defaulting to `!` and `NoRequests`).

Every `NodeKind` occupies one position in the tree, so `KeyAddress<Root, Target>` uniquely identifies any node by the keys along its path, independently of which parts are compiled in. Node kinds, components, parts, and capability families derive `#[derive(Numbered)]`.

### 2. Declarative disjoint borrows (`Needs`, `#[export_needs]`, `ViewField`)

Every component constructor (`Build::BuildNeeds`), component lifecycle (`Component::Needs` for `wake` and `end`), `CallKind::Needs`, `HandleRequest::Needs`, and `Reaction::Needs` declares its exact borrows with `#[export_needs]`:

| Combinator | Meaning |
| --- | --- |
| `Ref<X>` / `Mut<X>` | Shared (`&X`) or exclusive (`&mut X`) borrow of component `X`, resolved upward along the ancestor chain. |
| `FromPart<P, N>` | Selects the component contributed by part `P`. |
| `Under<Anchor, T>` | Borrows `T` across a subtree under `Anchor` (`SingleView`, `Option`, or `KeyedView`). |
| `At<Target, T>` | Redirects the loan to a node chosen by a `composition!` locator for `Target`. |
| `SequentialNeeds<List![...]>` | Splits overlapping borrows into sequential closure phases; the earlier borrow ends before the next begins. |
| `OwnKey<K>` / `OwnAddress` | Cloned key or full `KeyAddress` of the current node. |
| `Clock<C>` | `&LentClock<C>` exposing the timestamp sampled once for the loan. |
| `Requests<NodeRequest<Root, K>>` | `RequestBox` handle for queueing structural mutations targeting kind `K`. |
| `Wakes<Priority>` / `WakerOf<X>` | `WakeBox` and `ComponentWaker` for scheduling component wakeups. |
| `Fire<Point>` / `Defer<Point>` | Triggers an immediate or step-end deferred reaction point. |

If two needs in one loan could alias an exclusive borrow, `composition!` rejects the build at compile time. External callers interact through `Driver::operate`, `Driver::operate_named` (for `scoped` operations), or generic `Driver::lend` / `lend_public` / `lend_authorized`.

### 3. Static multi-crate composition (`part!` and `composition!`)

Extension crates define independent `part!` blocks contributing `components`, `calls`, `reactions`, and shared capability handlers, and re-export declarations via `#[nitori_driver::reexport_declarations(...)]`. At the connection assembly site, `composition!` checks every borrow plan and compiles all active parts into one concrete `Composition` type.

### 4. Structural requests, reactions, and `settle` semantics

While a loan is active, the node tree shape is fixed so lent references stay valid. To open a stream, add a path, or close the connection, code pushes a typed `NodeRequest<Root, Target>` into its `RequestBox`. Immediately after the loan ends, `Core::after_lend` drains deferred reactions, executes queued requests in global submission order through `HandleRequest::handle` (`Edit<'_, K, P>`), runs `NodeStarted` / `NodeEnding` reactions and bottom-up `Component::end` hooks, and queues component wakes.

{{< callout type="warning" >}}
**Exact contract of `view.settle(priority).await`:** Keep three separate facts distinct:
1. **Submitted:** `requests.push(...)` places a request into the loan's `RequestBox`.
2. **Processed (`settle.await`):** Awaiting the `Settle` future returned by `view.settle(priority)` suspends the call until `Core::after_lend` finishes processing that loan's batch of structural requests and schedules the call again at `priority`.
3. **Target created (not guaranteed by `settle`):** Processing a request does **not** guarantee that the requested node was created. If the target node ended earlier in the batch or never existed, the driver invokes `HandleRequest::undelivered(request, UndeliveredReason)`. Even when delivered, `edit.add_at(...)` can return an error (for example `Occupied` if that key already exists). Check the handler's outcome or observe component state after `settle.await` rather than assuming creation succeeded.
{{< /callout >}}

### 5. Borrow-free waking (`OuterWake`), deferred teardown (`EndedNodes`), and panic isolation

- **`OuterWake`:** When a `Driver<Q>` lives inside a `RefCell` or `Mutex`, invoking an external `Waker::wake()` while the guard is held risks re-entrancy panics or deadlocks. Create an `OuterWake` slot *before* borrowing the driver, pass it to `driver.with_deferred_wake(&mut slot)`, release the guard, and call `slot.notify()`:

  > **Example type: Integration excerpt** — from [`nitori/crates/nitori_driver/src/driver/outer.rs:226–236`](https://github.com/opengensokyonet/nitori/blob/main/crates/nitori_driver/src/driver/outer.rs).

  ```rust
  use nitori_driver::{
      call::Composition,
      driver::{Driver, OuterWake},
  };
  use std::{
      cell::RefCell,
      task::{Context, Poll},
  };

  fn poll<Q: Composition>(cell: &RefCell<Driver<Q>>, cx: &Context<'_>) -> Poll<()> {
      let mut slot = OuterWake::new();
      let waker = cx.waker().clone();
      let result = cell.borrow_mut().with_deferred_wake(&mut slot).poll(waker);
      slot.notify(); // dispatches wakes and drops replaced wakers outside the borrow
      result
  }
  ```

- **`EndedNodes`:** Ending a node detaches it and runs `Component::end`, moving detached calls and components into `EndedNodes<Q>`. Call `driver.take_ended()`, release the lock/borrow, and drop `EndedNodes<Q>` outside the guard.
- **Bounded work & unwind isolation:** `Driver::poll` yields after 128 ready items by default (`ItemLimit`, customizable via `PollBudget`). If a panic unwinds through any driver entry, the driver marks itself panicked, returns `OperateError::Panicked` on future entries, wakes the outer waker, and skips `end` hooks on partially unwound state.

---

## Walkthrough: opening streams, cross-part reactions, priorities, and shutdown

Rather than demonstrating a toy counter, [`nitori/crates/nitori_driver/tests/walkthrough.rs`](https://github.com/opengensokyonet/nitori/blob/main/crates/nitori_driver/tests/walkthrough.rs) exercises a root `Conn` node with `u32`-keyed `Stream` children, two independent parts (`Core` and `Audit`), an `Opener` call, a `ConnHandler`, cross-part lifecycle reactions, `SequentialNeeds`, and bottom-up shutdown.

### Observable execution trace

Running the test produces this exact sequence of events across six phases (`walkthrough.rs:402–552`):

1. **Construction (`Driver::new`):** builds root components across parts (`Hub` from `Core`, `Tally` from `Audit`) and fires `NodeStarted<Conn>` (`asked=0`).
2. **First `poll` (opening streams + `settle`):**
   - `Opener` sets `hub.asked += 2`, queues `ConnAsk::Open(1)` and `ConnAsk::Open(2)`, and awaits `view.settle(Level::High)`.
   - `Core::after_lend` delivers `Open(1)` → builds `Flow(1)` (reading `AuditArgs { limit: 25 }` via `part_args::<Audit, L>`) → fires `Audit`'s `NodeStarted<Stream>` reaction (`tally=1`) → `added stream 1: Ok(())`.
   - Delivers `Open(2)` → builds `Flow(2)` → `NodeStarted<Stream>` (`tally=2`) → `added stream 2: Ok(())`.
   - `Opener` resumes (`call: settled`), lowers its wake priority to `Level::Low`, hands out its waker, and returns `Poll::Pending`.
3. **External `operate`:** wakes `Flow(1)` at `Level::Mid`; querying absent `stream(9)` returns `Ok(None)`.
4. **External `SequentialNeeds` batch (`operate_named().tally`):** phase 1 reads `tally.started == 2`; phase 2 queues `Open(3)` and a duplicate `Open(1)`. After the batch ends, `Open(3)` succeeds (`tally=3`, `Ok(())`), while `Open(1)` is delivered and logs `added stream 1: Err(Occupied { source: OccupiedError })`.
5. **Priority ordering and shutdown (`poll` → `Poll::Ready(())`):**
   - Both `Flow(1)` (queued at `Level::Mid`) and `Opener` (woken externally at `Level::Low`) are ready.
   - `Flow(1)` runs first (`credit` `10 -> 11`), then `Opener` runs, queues `ConnAsk::Close`, and returns.
   - `ConnHandler` calls `edit.end_self(())`: each child stream fires `NodeEnding<Stream>` (`Core` increments `hub.ended`) and runs `Flow::end(..., Above)` before root `Hub::end(..., Reason(()))` runs with `ended=3`.
6. **Post-end:** subsequent `driver.operate(...)` returns `Err(OperateError::Ended)`; dropping the ended driver triggers no additional hooks.

### Key declarations from `walkthrough.rs`

> **Example type: Integration excerpt** — key declarations from [`nitori/crates/nitori_driver/tests/walkthrough.rs:80–129, 242–372`](https://github.com/opengensokyonet/nitori/blob/main/crates/nitori_driver/tests/walkthrough.rs) (see the linked file for `Still`, `Level`, `Hub`, `Tally`, `Flow`, and full test assertions).

```rust
// 1. Node tree: root Conn with u32-keyed Stream children
#[derive(Numbered)]
struct Conn;
impl NodeKind for Conn {
    type Children = List![SlotVec<u32, Stream>];
    type Request = ConnAsk;
    type Handler = ConnHandler;
}

#[derive(Numbered)]
struct Stream;
impl NodeKind for Stream {
    type Children = List![];
    type Start = u32; // initial stream credit
}

// 2. Two independent parts contributing state, calls, and cross-part reactions
#[derive(Numbered)]
struct Core;
part! {
    impl<L> Part<L> for Core {
        type Args = CoreArgs;
        components [Conn: [Hub], Stream: [Flow]];
        calls [Conn: [Opener]];
        reactions [Conn: [NodeStarted<Conn> => ConnStarted, NodeEnding<Stream> => StreamEnding]];
    }
}

#[derive(Numbered)]
struct Audit;
part! {
    impl<L> Part<L> for Audit where L: 'static {
        type Args = AuditArgs;
        components [Conn: [Tally]];
        reactions [Conn: [NodeStarted<Stream> => CountStream]];
    }
}

// 3. Request handler: observes add_at result (Ok(()) or Err(Occupied)) and handles undelivered requests
struct ConnHandler;
#[export_needs]
impl HandleRequest<Conn, Level> for ConnHandler {
    type Needs = List![Ref<Hub>];
    fn handle<P: HandlerFor<Conn, Self, Level>>(mut edit: Edit<'_, Conn, P>, ask: ConnAsk) {
        let asked = edit.lend(|list_pat![hub]| hub.asked);
        match ask {
            ConnAsk::Open(id) => {
                let added = edit.add_at::<Stream, _>(id, 10 * id, Level::Mid);
                note(format!("added stream {id}: {added:?}"));
            }
            ConnAsk::Close => edit.end_self(()),
        }
    }
    fn undelivered<R: NodeKind>(
        NodeRequest { request, .. }: NodeRequest<R, Conn>,
        reason: UndeliveredReason,
    ) {
        note(format!("undelivered {request:?}: {reason:?}"));
    }
}

// 4. Async call: submits Open requests, awaits settle (batch processed), then awaits external wake
#[export_needs]
impl<Q: Composition> CallKind<Q, Conn> for Opener {
    type Needs = List![Mut<Hub>, Requests<NodeRequest<Conn, Conn>>];
    type Plan = nitori_driver::call::Declared<Self>;
    type Op = Self;
    fn start(_: &mut ()) -> Self { Opener::new() }
}

#[call]
async fn opener<W: CallFamily<C = Opener, K = Conn, Q: Composition<Priority = Level>>>(
    host: &mut impl LentAccess<Family = W>,
) {
    let settle = host.with(|mut view| {
        let list_pat![hub, requests] = view.needs();
        hub.asked += 2;
        requests.push(NodeRequest::new(KeyAddress::here(), ConnAsk::Open(1)));
        requests.push(NodeRequest::new(KeyAddress::here(), ConnAsk::Open(2)));
        view.settle(Level::High)
    });
    settle.await; // Batch of requests from the loan above has been processed
    host.with(|mut view| view.set_wake_priority(Level::Low));
    // ... awaits external waker, then queues ConnAsk::Close ...
}

// 5. Static composition verifying every loan across both parts
struct Walk;
composition! {
    impl for Walk: Conn, Still, Level;
    parts [Core, Audit];
    views {
        ConnView for Conn;
        StreamView for Stream under Conn key u32;
    }
    handlers [Conn: ConnHandler];
    locators { [Hub] on [Conn] => |_root, _from| KeyAddress::here(); }
    scoped {
        stream_state [StreamState] on [Stream] needs [List![Mut<Flow>, Ref<Tally>, OwnKey<u32>]];
        tally [ReadTallyBatch] on [Conn]
            needs [SequentialNeeds<List![Ref<Tally>, Requests<NodeRequest<Conn, Conn>>]>];
    }
}
```

---

## Component timers (`nitori_driver_timer`)

`nitori_driver` itself has no built-in timer subsystem. Instead, `nitori_driver_timer` ships an ordinary part (`nitori_driver_timer::Part<Q>`) that attaches a `TimerTable<Clock, Priority>` component and a root timer call (`FireTimers`) to your composition:

- **One deadline per waker (`set`):** Calling `table.set(at, &waker, priority)` registers a one-shot wake for that `ComponentWaker`. Calling `set` again for the same waker **replaces** its previous deadline (a component tracking multiple timers registers whichever is earliest).
- **Cancellation (`clear`):** Calling `table.clear(&waker)` cancels a pending entry; components that set timers should clear their entry in `Component::end`.
- **Priority & earlier-deadline wakeup (`TimerCallPriority`):** Your priority type implements `TimerCallPriority` (`const TIMER_CALL: Self`). When `set` moves the earliest deadline earlier, `TimerTable` wakes the root timer call at `TIMER_CALL` so it resets its sleep on the composition's `MonotonicClock`.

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

---

## How `nitori_driver` powers the protocol stack

| Repository | Driver structure and part composition |
| --- | --- |
| **`sakuya`** (QUIC v1/v2) | Deep typed connection tree (`Handshake`, `Established`, `PathEntry`, `LinkPath`, `Recovery`, `PathValidation`, `Retention`, `LocalAbandon`) with `nitori_driver_timer`. Extensions (`datagram`, `multipath`, `address_discovery`, `reset_stream_at`, `v2`) attach as independent `part!` crates with `ExternalAuthority` capability proofs (whereas `sakuya_connection_keep_alive` is an ordinary future driven alongside the connection driver and requires no extra `Part`). |
| **`yukari`** (NAT traversal) | Attaches `yukari_connection::Part` directly into `sakuya`'s Multipath QUIC `composition!` alongside `nitori_driver_timer`, reacting to path lifecycle and validation events while exposing borrow-safe inspect/subscribe capabilities. |
| **`kosuzu`** (HTTP/2) | Single-root `Http2` `Driver` (`kosuzu_connection`) coordinating multiplexed HTTP/2 streams and flow control with `OuterWake` over `nitori_sync::SharedState`. |
| **`hatate`** (HTTP/3 & WebTransport) | Typed `Connection<T>` tree with `SlotVec` children for `PeerUnidirectional<T>` and `RequestStream<T>` prioritized by `WakePriority` (`Critical` control/QPACK vs. `Ordinary` requests); `datagram`, `extended_connect`, and `web_transport` (which runs its own session tree) attach as separate parts. |
| **`mystia`** (MOQT `draft-23`) | Priority-scheduled `Driver` (`Control > Request > Timer > Data`) with `nitori_driver_timer::TimerTable` and `OuterWake`. |
| **`kasen`**, **`iku`**, **`kyouko`** | Stream-level `nitori_call` + `nitori_io` / `nitori_codec` operations without requiring a multi-node driver tree. |
