---
title: "Connection Drivers (nitori_driver)"
linkTitle: Connection Drivers
weight: 70
toc: true
sidebar:
  open: false
aliases:
  - /docs/nitori/drivers/
  - /docs/nitori/drivers-and-timers/
  - /docs/0.1-alpha/nitori/drivers-and-timers/
params:
  docsCrates:
    - nitori
---

Multiplexed connections—QUIC, HTTP/2, HTTP/3, WebTransport, and MOQT—maintain a dynamic hierarchy of state (connection root, handshake/established phases, paths, streams, timers, and negotiated extensions) accessed by multiple concurrent async loops.

`nitori_driver` `0.1.0-alpha.3` schedules work on a typed state tree. A composition built with `part!` and `composition!` fixes which components each operation can borrow. The application chooses how to store the tree using [`nitori_sync`](/docs/0.1-alpha/nitori/runtime/sync/).

{{< cards >}}
  {{< card link="timers" title="Driver Timers (nitori_driver_timer)" subtitle="Attaching TimerTable and the root FireTimers call as an ordinary Part<Q>, TimerCallPriority, and a runnable ManualClock walkthrough." >}}
{{< /cards >}}

---

## Hosting a state tree

Use `nitori_driver::host::DriverHost<Q, P>` to keep a `Driver<Q>` and its protocol lifecycle state `P: DriverLifecycle<Q>` under one borrow. HTTP/2, HTTP/3 and MOQT use this pattern.

1. Create the host with `DriverHost::new(tree, lifecycle)`. Choose `Exclusive` for an owned host or a shared state container for concurrent handles.
2. `DriverHost::claim` grants a single `DriverClaim` through `MutState`. A second claim, or a claim after termination, fails. Keep polling the claim. Dropping a live claim terminates the host.
3. `DriverHost::transact` groups changes under one borrow. It releases `host::Deferred` after the borrow ends. Callbacks run first, followed by ended nodes, detached drivers, outer notifications and waiter actions. Changes are not rolled back.
4. If an outer lock protects the claim, prepare `Deferred::new()` and clone the task waker before locking. Use `poll_deferred` or `transact_deferred` and call `release()` after unlocking. Use `stop_deferred` to stop a live claim under the guard.

### Time and access rights

The sealed `clock::ClockSlot` accepts a `MonotonicClock` or `clock::NoClock`. Choose `NoClock` for a composition without time requests. Its budget receives `()`. A `Clock<C>` need or the timer part requires a real clock.

`need::WakerOf<T>` copies a component’s wake identity without borrowing its data. It can accompany `Mut<T>` or `Ref<T>`, including under `Under`. For an authorized loan, `driver::AuthorizedProof<N>` ties the proof to the exact need. `AuthorizedProof::new` takes `N::Proof`, while `AuthorizedProof::public()` is available for a `PublicNeed`.

## How one driver step executes

![Execution lifecycle of a single nitori_driver step with OuterWake and EndedNodes](/diagrams/driver-lifecycle.svg)

*Figure 1 — One `nitori_driver` step and borrow-free wake/teardown sequencing.*

When driving the tree directly, the host handles outer notifications and teardown itself.
1. External host creates an `OuterWake` slot **before** borrowing or locking `Driver<Q>`, then calls `driver.with_deferred_wake(&mut slot).poll(waker)` / `.operate(...)` / `.lend(...)`.
2. Inside `Driver<Q>`, each ready item (bounded by `PollBudget`) pops the highest-priority woken `Call` or `Component`, samples the clock once if present, lends a compile-time-checked disjoint `View`, and on loan exit runs `Core::after_lend()` to drain deduplicated deferred reactions, queued `NodeRequest`s in submission order, queued component wakes, and `Settle` completions.
3. After releasing the lock/borrow on `Driver<Q>`, the host calls `slot.notify()` to dispatch outer wakes and drops any `EndedNodes<Q>` returned by `driver.take_ended()`.

---

## Core abstractions

### 1. Typed node tree and `KeyAddress`

Protocol code defines tree structure via `NodeKind` types specifying:

- `Children`: a heterogeneous list ([`nitori_hetero::List!`](/docs/0.1-alpha/nitori/hetero/)) of child stores—`SlotVec<Key, ChildKind>` for keyed collections (streams, paths) and `AtMostOne<ChildKind>` for optional singletons (handshake phase, recovery layer).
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

All heterogeneous part lists, argument lists (`ArgsOf<L>`), child store lists, and lent view tuples (`list_pat![...]`) are backed by `nitori_hetero`'s 7-element segmented lists and sums—see [Heterogeneous Lists & Sums (`nitori_hetero`)](/docs/0.1-alpha/nitori/hetero/) for the underlying layout and `Sculpt` / `PartsError` mechanics.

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

> **Example type: Integration excerpt** — key declarations from [`nitori/crates/nitori_driver/tests/walkthrough.rs:80–129, 242–372`](https://github.com/opengensokyonet/nitori/blob/main/crates/nitori_driver/tests/walkthrough.rs) (see the linked file for `Level`, `Hub`, `Tally`, `Flow`, and full test assertions).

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
    impl for Walk: Conn, NoClock, Level;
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

## How `nitori_driver` powers the protocol stack

- [QUIC](/docs/0.1-alpha/guides/quic/) composes handshake, established connection, path and recovery state. [NAT traversal](/docs/0.1-alpha/guides/nat-traversal/) adds `yukari_connection::Part` to Multipath QUIC.
- [HTTP/2](/docs/0.1-alpha/guides/http/http2/) stores multiplexed stream state in `Connection`. [HTTP/3](/docs/0.1-alpha/guides/http/http3/) stores the connection tree in `ConnectionCore`. Both grant a single `ConnectionDriver`.
- [WebTransport](/docs/0.1-alpha/guides/webtransport/) and [MOQT](/docs/0.1-alpha/guides/media-over-quic/) each require a session driver alongside the lower layers.
- TLS record streams, shared HTTP semantics and HTTP/1.1 can operate without a multi-node tree.

## Subsection

- [Driver Timers (`nitori_driver_timer`)](/docs/0.1-alpha/nitori/drivers/timers/) — Attaching `TimerTable`, `FireTimers`, and `TimerCallPriority` to a driver composition on top of `MonotonicClock`.
