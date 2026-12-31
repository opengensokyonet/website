---
title: "Calls & I/O (nitori_call, nitori_io)"
linkTitle: Calls & I/O
weight: 10
toc: true
aliases:
  - /docs/nitori/calls-and-io/
params:
  docsCrates:
    - nitori
    - nitori_snafu
---

`nitori_call` and `nitori_io` form the borrowing and I/O layer shared across the stack. Together they let one async parser or writer run unchanged over a stack byte slice, a mutex-guarded stream, a Tokio socket adapter, or a single-owner connection driver.

## Resource-lending calls (`nitori_call`)

### Why separate progress from resource ownership?

In standard async Rust, `Future::poll` receives only `Context<'_>`. A future must therefore retain whatever handle reaches its target resource across `.await` points:

- **Direct ownership or `&mut T`** avoids locking, but ties the resource to one future until completion, preventing sibling tasks from sharing it and complicating connection structs that hold both buffers and in-progress futures.
- **Shared lock handles (`Arc<Mutex<T>>`)** allow sharing, though leaf operations that acquire and release the lock independently can multiply lock acquisitions when composed (for instance reading a frame type, a length, and payload chunks within one ready poll).
- **Sans-IO parsers** let the caller control borrowing by taking `&mut [u8]` or `&mut BytesMut` synchronously, at the cost of manually encoding suspension state in struct fields.

`nitori_call` offers an alternative: operations are written as `async fn` bodies annotated with `#[call]`, taking an access handle (`&mut A` where `A: ReceiverAccess<Family = F>` or `A: LentAccess<Family = F>`). The resource is described by a `ReceiverFamily` whose `ReceiverView<'view>` is lent for one poll and returned before the poll ends. Between polls, `Call<F, Op>` keeps only its own state machine and a branded slot—not a reference to the resource.

### Execution semantics and trade-offs

- **On-demand view acquisition (`Drive`):** Lock-based executors poll the operation with no view first. Polls awaiting unrelated futures acquire nothing. When an access requests a view (`CallPoll::NeedsView`), the executor acquires the resource once and lends it to all nested accesses in that poll until the poll returns `Pending`, yields an item, or reaches an explicit release point.
- **Locking caveats (important):**
  - With the `std` feature, `&std::sync::Mutex<T>` is an executor when `T: Receiver + Unpin`. It **blocks the polling thread** while another thread holds the lock, **panics on a poisoned lock**, and **deadlocks on re-entrant locking** (such as holding a guard on the same mutex while polling a call over it).
  - Non-blocking async mutex executors are opt-in via Cargo features: `tokio-sync` adds `&tokio::sync::Mutex<T>` (requires nightly for its lock future) and `futures-lock` adds `&futures::lock::Mutex<T>`.
- **Cooperative release points:** Calling `io.release_view().await` ends the poll with `CallPoll::Releasable` when the view was lent as `Lend::Releasable`, allowing an executor to drop its lock before CPU-heavy work and resume immediately without a view.
- **Always-lent access (`LentCall` & `LentAccess`):** Inside a single-owner driver that owns the resource and lends a view on every poll, `LentCall<R, Op>` returns a plain `Poll` and exposes synchronous `LentAccess::with(|view| ...)`.
- **Unified `Future`, `Stream`, and `sync_*` execution:**
  - Annotating a function with `#[call(yields = Item)]` enables `yield` expressions. Every execution implements both `Future<Output = Final>` (discarding yielded items) and **`Stream<Item = ControlFlow<Final, Item>>`**, where `ControlFlow::Continue(item)` delivers each intermediate item and `ControlFlow::Break(final_output)` delivers the final result before ending the stream.
  - Adding `sync` (`#[call(sync)]` or `#[call(sync, yields = ...)]`) generates `sync_*` host methods for executors that never wait. **`sync_*` requires all accessed capabilities to complete immediately without returning `Pending`, and the operation itself must not await external timers or futures.**
- **`Send` tracks the operation, its futures, and its outputs—not the lent resource:** With the `std` feature, the internal call slot is `Send` (checking thread affinity on poll). `Call<R, Op>` is `Send` if and only if four bounds hold ([`nitori_call/src/call.rs:449–456`](https://github.com/opengensokyonet/nitori/blob/main/crates/nitori_call/src/call.rs#L449-L456)): (1) `Op: Send` (every argument captured by the operation, even when the body has no `.await`), (2) for every branded lifetime `'s`, the started future `<Op as Start<'s, R::Slots<'s>>>::Fut: Send`, (3) `Output<R, Op>: Send`, and (4) `Yield<R, Op>: Send`—even when the lent resource `R` itself is `!Send`.

---

### Streaming frame parsing without reading ahead

> **Example type: Runnable example** — from [`nitori/examples/data-frame-codec/src/current_codec.rs`](https://github.com/opengensokyonet/nitori/blob/main/examples/data-frame-codec/src/current_codec.rs) and [`src/current_codec/tests.rs`](https://github.com/opengensokyonet/nitori/blob/main/examples/data-frame-codec/src/current_codec/tests.rs).
>
> **Dependencies:** `nitori_call = "0.1.0-alpha.2"`, `nitori_io = "0.1.0-alpha.2"`, `snafu = { package = "nitori_snafu", version = "0.1.0-alpha.2", default-features = false, features = ["rust_1_81"] }`, `futures-core = "0.3"`. Because `#[call]` expands to `::nitori_call`, depend on `nitori_call` directly.

This parser reads a QUIC-style variable-length integer frame type and length, rejects non-DATA frame types, and yields payload chunks up to `chunk_size` bytes without buffering the full payload or consuming the next frame:

```rust
#![feature(impl_trait_in_assoc_type, yield_expr)]

use futures_core::Stream;
use nitori_call::{ReceiverAccess, call};
use nitori_io::{
    calls::{ReadArrayError, ReadChunksExactError},
    prelude::*,
};
use snafu::{ResultExt, Snafu};
use std::{
    fmt,
    num::NonZeroUsize,
    ops::ControlFlow,
    pin::{Pin, pin},
    task::{Context, Poll, Waker},
};

#[derive(Clone, Copy, Debug, PartialEq, Eq)]
pub struct NonDataFrameType(u64);

impl NonDataFrameType {
    fn new(frame_type: u64) -> Option<Self> {
        (frame_type != 0).then_some(Self(frame_type))
    }

    pub fn get(self) -> u64 {
        self.0
    }
}

impl fmt::Display for NonDataFrameType {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        self.0.fmt(f)
    }
}

#[derive(Debug, Snafu)]
pub enum ReadVarintError<E> {
    #[snafu(display("could not read the first byte"))]
    FirstByte { source: ReadArrayError<E> },
    #[snafu(display("could not read the remaining bytes"))]
    RemainingBytes { source: ReadArrayError<E> },
}

#[derive(Debug, Snafu)]
pub enum CodecError<E> {
    #[snafu(display("could not read the frame type"))]
    FrameType { source: ReadVarintError<E> },
    #[snafu(display("expected DATA frame, got type {actual}"))]
    WrongType { actual: NonDataFrameType },
    #[snafu(display("could not read the frame length"))]
    FrameLength { source: ReadVarintError<E> },
    #[snafu(display("frame length does not fit in memory size"))]
    LengthTooLarge { source: std::num::TryFromIntError },
    #[snafu(display("could not read the frame payload"))]
    Payload { source: ReadChunksExactError<E> },
}

fn extend(value: u64, bytes: &[u8]) -> u64 {
    bytes
        .iter()
        .fold(value, |acc, byte| (acc << 8) | u64::from(*byte))
}

#[call]
pub async fn read_varint<F: Read<Metadata = ()>, A: ReceiverAccess<Family = F>>(
    io: &mut A,
) -> Result<u64, ReadVarintError<F::Error>> {
    let [first] = io.read_array::<1>().await.context(FirstByteSnafu)?.value;
    let value = u64::from(first & 0x3f);
    Ok(match first >> 6 {
        0 => value,
        1 => extend(value, &io.read_array::<1>().await.context(RemainingBytesSnafu)?.value),
        2 => extend(value, &io.read_array::<3>().await.context(RemainingBytesSnafu)?.value),
        _ => extend(value, &io.read_array::<7>().await.context(RemainingBytesSnafu)?.value),
    })
}

#[call(sync, yields = F::Chunk)]
pub async fn read_data_frame<F: ReadChunk<Metadata = ()>, A: ReceiverAccess<Family = F>>(
    io: &mut A,
    chunk_size: NonZeroUsize,
) -> Result<usize, CodecError<F::Error>> {
    let frame_type = io.read_varint().await.context(FrameTypeSnafu)?;
    if let Some(actual) = NonDataFrameType::new(frame_type) {
        return WrongTypeSnafu { actual }.fail();
    }
    let length = usize::try_from(io.read_varint().await.context(FrameLengthSnafu)?)
        .context(LengthTooLargeSnafu)?;
    let mut chunks = pin!(io.read_chunks_exact(length, chunk_size));
    loop {
        match chunks.as_mut().step().await {
            ControlFlow::Continue(chunk) => yield chunk.chunk,
            ControlFlow::Break(result) => break result.context(PayloadSnafu)?,
        }
    }
    Ok(length)
}

fn next_ready<S: Stream + ?Sized>(stream: Pin<&mut S>) -> Option<S::Item> {
    match stream.poll_next(&mut Context::from_waker(Waker::noop())) {
        Poll::Ready(event) => event,
        Poll::Pending => panic!("memory input does not wait"),
    }
}

fn main() {
    // 1. Stream chunks from a byte slice; next frame (`\0\0`) stays untouched.
    let mut input = b"\0\x05hello\0\0".as_slice();
    {
        let mut frame = pin!(input.read_data_frame_unpin(NonZeroUsize::new(2).unwrap()));
        for expected in [b"he".as_slice(), b"ll", b"o"] {
            assert!(
                matches!(next_ready(frame.as_mut()), Some(ControlFlow::Continue(chunk)) if chunk == expected)
            );
        }
        assert!(matches!(
            next_ready(frame.as_mut()),
            Some(ControlFlow::Break(Ok(5)))
        ));
        assert!(next_ready(frame.as_mut()).is_none());
    }
    assert_eq!(input, b"\0\0");

    // 2. Synchronous host entry point on a non-DATA frame reports the typed error.
    let mut wrong = b"\x01\0".as_slice();
    let Err(CodecError::WrongType { actual }) =
        wrong.sync_read_data_frame_unpin(NonZeroUsize::new(2).unwrap())
    else {
        panic!("expected a wrong frame type");
    };
    assert_eq!(actual.get(), 1);
}
```

In the full test suite ([`current_codec/tests.rs`](https://github.com/opengensokyonet/nitori/blob/main/examples/data-frame-codec/src/current_codec/tests.rs)), two additional tests verify the real streaming invariants:

- **`data_frame_yields_without_reading_ahead_and_keeps_next_frame`** (`tests.rs:138–166`): wraps `read_data_frame` inside a parent `#[call(yields = Bytes)]` over a custom `Source` counting every `poll_read_chunk` call, verifying that each yielded chunk triggers exactly one underlying read and never reads past the frame boundary.
- **`named_write_preserves_partial_progress_across_pending`** (`tests.rs:201–228`): drives `nitori_io::calls::WriteAll` across a sink that returns `Pending` before every 2-byte segment, proving partial progress is preserved across polls without retaining a borrow of the sink while waiting.

---

### Compile-time borrowing and `Send` boundaries

The UI tests under [`nitori/examples/data-frame-codec/tests/ui/`](https://github.com/opengensokyonet/nitori/tree/main/examples/data-frame-codec/tests/ui) verify directly against `rustc` that lent views and projected wrapper state cannot escape a poll or alias.

#### 1. Views and `ViewLoan` cannot escape a poll or closure

> **Example type: Compile-fail example** — from [`view_loan_escape.rs`](https://github.com/opengensokyonet/nitori/blob/main/examples/data-frame-codec/tests/ui/view_loan_escape.rs) and [`view_loan_visit_escape.rs`](https://github.com/opengensokyonet/nitori/blob/main/examples/data-frame-codec/tests/ui/view_loan_visit_escape.rs).

```rust
// Rejected by rustc: lifetime may not live long enough
use nitori_call::{Direct, DirectView, ViewLoan};
use std::pin::Pin;

fn escape<'s, 'p: 's>(
    view: Pin<&'s mut DirectView<'p, usize>>,
) -> ViewLoan<'static, Direct<usize>> {
    ViewLoan::new(view)
}
```

```rust
// Rejected by rustc: lifetime may not live long enough
use nitori_call::{Direct, ViewLoan};

fn escape<'s>(loan: &'s mut ViewLoan<'_, Direct<usize>>) -> &'s mut usize {
    loan.with(|access| access.into_pin().get_mut().0.as_mut().get_mut())
}
```

#### 2. Adapted accesses cannot outlive or alias wrapper state

Wrappers such as `ReadLimit` compose a parent access with local state using `ProvideAccess`, `ViewProjection`, and `project_access`. Returning a future that captures local state fails with `E0515`, and mutating the state while the wrapper borrows it fails with `E0506`.

> **Example type: Compile-fail example** — from [`composition_state_escape.rs`](https://github.com/opengensokyonet/nitori/blob/main/examples/data-frame-codec/tests/ui/composition_state_escape.rs) and [`composition_state_exclusive.rs`](https://github.com/opengensokyonet/nitori/blob/main/examples/data-frame-codec/tests/ui/composition_state_exclusive.rs).

```rust
#![feature(impl_trait_in_assoc_type)]
use nitori_call::{
    AccessPlan, Direct, DirectView, Lent, ProvideAccess, ReceiverAccess, ViewLoan,
    ViewProjection, project_access,
};
use std::{
    future::{Future, poll_fn},
    pin::Pin,
    task::Poll,
};

struct StateView;
impl ViewProjection<Lent<Direct<()>>> for StateView {
    type State = usize;
    type Family = Direct<usize>;
    fn project<'v>(_: ViewLoan<'v, Direct<()>>, state: &'v mut usize) -> DirectView<'v, usize>
    where
        Lent<Direct<()>>: 'v,
        Self::Family: 'v,
    {
        DirectView(Pin::new(state))
    }
}

struct Projected<'a, A> {
    io: &'a mut A,
    state: &'a mut usize,
}
impl<A: ReceiverAccess<Family = Direct<()>>> ProvideAccess for Projected<'_, A> {
    type AccessFamily = Direct<usize>;
    type Lentness = A::Lentness;
    fn access_plan<'a>(
        &'a mut self,
    ) -> impl AccessPlan<'a, Family = Self::AccessFamily, Lentness = Self::Lentness> {
        project_access::<_, StateView>(&mut self.io, self.state)
    }
}

// Rejected (E0515): `state` does not live long enough to escape in the returned Future.
fn rejected_escape<'a, A: ReceiverAccess<Family = Direct<()>>>(
    io: &'a mut A,
) -> impl Future<Output = usize> + 'a {
    let mut state = 1;
    let mut composed = Projected { io, state: &mut state };
    async move {
        poll_fn(|cx| composed.poll_access(cx, |a, _| Poll::Ready(*a.into_pin().get_mut().0))).await
    }
}

// Rejected (E0506): cannot assign to `state` while `composed` borrows it mutably.
async fn rejected_alias<A: ReceiverAccess<Family = Direct<()>>>(io: &mut A) -> usize {
    let mut state = 1;
    let mut composed = Projected { io, state: &mut state };
    state = 2;
    poll_fn(|cx| composed.poll_access(cx, |a, _| Poll::Ready(*a.into_pin().get_mut().0))).await
}
```

#### 3. `Send` follows captured state, not the lent resource

> **Example type: Compile-fail & Runnable comparison** — from [`non_send_capture.rs`](https://github.com/opengensokyonet/nitori/blob/main/examples/data-frame-codec/tests/ui/non_send_capture.rs) and [`non_send_resource.rs`](https://github.com/opengensokyonet/nitori/blob/main/examples/data-frame-codec/tests/ui/non_send_resource.rs).

```rust
// Compile-fail: `Rc<usize>` is captured inside the call state machine.
#![feature(impl_trait_in_assoc_type)]
use nitori_call::{Call, Direct, ReceiverAccess, call};
use std::rc::Rc;

#[call]
async fn captured(_io: &mut impl ReceiverAccess<Family: Sized>, value: Rc<usize>) -> usize {
    *value
}

fn send<T: Send>(_: T) {}

fn main() {
    // Rejected: `Rc<usize>` cannot be sent between threads safely
    send(Call::<Direct<usize>, _>::new(Captured::new(Rc::new(3))));
}
```

```rust
// Compiles: the lent resource is `Direct<Rc<u8>>` (!Send), but the call never stores it.
#![feature(impl_trait_in_assoc_type)]
use nitori_call::{Call, Direct, ReceiverAccess, ReceiverFamily, call};
use std::{future::poll_fn, pin::Pin, rc::Rc, task::Poll};

trait Byte: ReceiverFamily {
    fn value<'v>(view: Pin<&mut Self::ReceiverView<'v>>) -> u8
    where
        Self: 'v;
}

impl Byte for Direct<Rc<u8>> {
    fn value<'v>(view: Pin<&mut Self::ReceiverView<'v>>) -> u8
    where
        Self: 'v,
    {
        **view.get_mut().0
    }
}

#[call]
async fn value<A: ReceiverAccess<Family: Byte>>(io: &mut A) -> u8 {
    poll_fn(|cx| io.poll_access(cx, |a, _| Poll::Ready(A::Family::value(a.into_pin())))).await
}

fn send<T: Send>(_: T) {}

fn main() {
    send(Call::<Direct<Rc<u8>>, _>::new(Value::new()));
}
```

---

## Byte I/O vs. item I/O (`nitori_io`)

`nitori_io` separates continuous byte streams from discrete message/datagram channels because their progress, EOF, and cancellation contracts differ fundamentally:

| Property | Byte I/O (`Read`, `ReadChunk`, `Write<O>`, `WriteLent<O>`, `Flush`, `Skip`, `AtEnd`, `ExactLen`) | Item I/O (`ReceiveItem`, `SendItem<Item, O>`) |
| --- | --- | --- |
| **Unit of progress** | Variable-length byte segments (`ReadSegment`, `ChunkSegment`, `WriteSegment`); segments stop where byte metadata changes. | One whole owned item per poll (`Value<Item, Metadata>`). |
| **EOF / closure** | `Ok(None)` on a non-empty destination means EOF (on an empty destination it means zero progress, not EOF). `AtEnd` queries EOF without consuming bytes. | `Ok(None)` on `ReceiveItem` means the source ended normally (may have discarded earlier items if a queue was cleared). `AtEnd` is not required. |
| **Backpressure & partial progress** | `Write` may accept a prefix of `input`; `WriteLent` lends sink storage directly into a synchronous closure. `Flush` hands accepted bytes to lower layers (does not imply remote delivery). | `SendItem` accepts an item whole from `&mut Option<Value<Item, &O>>` or leaves it in the slot on `Pending`, `Err`, or `Ok(None)` (e.g. a bounded budget at capacity). |
| **Cancellation** | A single `Pending` or `Err` poll consumes no bytes, but multi-poll operations (such as `read_exact`) may have already consumed a prefix before failing or being dropped. `Whole<T>` / `PoisonState` does **not** roll back consumed bytes; instead it tracks whether an operation crossed a value boundary, leaving the resource in `PoisonError::Midway` (on drop) or `PoisonError::Interrupted` (on error) so later parsers cannot silently read mid-value garbage (`BoundedPayload::finish()` can still skip remaining declared payload bytes to resynchronize at the next boundary). | Dropping a waiting `ReceiveItem` or `SendItem` operation loses no item; multi-receiver sources wake all waiters when an item arrives or the channel closes. |

---

### Bounding a child parser with `ReadLimit`

> **Example type: Runnable example** — from [`nitori/crates/nitori_io/examples/limited_read/main.rs`](https://github.com/opengensokyonet/nitori/blob/main/crates/nitori_io/examples/limited_read/main.rs).
>
> **Dependencies:** `nitori_call = "0.1.0-alpha.2"`, `nitori_io = "0.1.0-alpha.2"`, `snafu = { package = "nitori_snafu", version = "0.1.0-alpha.2", default-features = false, features = ["rust_1_81"] }`.

`ReadLimit` wraps a parent access with an upper byte budget so a child operation cannot read past the declared quota:

```rust
#![feature(impl_trait_in_assoc_type)]

use nitori_call::{ReceiverAccess, call};
use nitori_io::{adapters::ReadLimit, calls::ReadArrayError, prelude::*};
use snafu::{ResultExt, Snafu};

// Reusable with both unrestricted and length-limited receivers.
#[call(sync)]
async fn read_word<F: Read<Metadata: nitori_io::Combine>, A: ReceiverAccess<Family = F>>(
    io: &mut A,
) -> Result<[u8; 2], ReadArrayError<F::Error>> {
    io.read_array::<2>().await.map(|read| read.value)
}

#[derive(Debug, Snafu)]
enum ReadRecordError<E> {
    #[snafu(display("could not read the record length"))]
    Length { source: ReadArrayError<E> },
    #[snafu(display("could not read the record word"))]
    Word { source: ReadArrayError<E> },
}

#[call(sync)]
async fn read_record<F: Read<Metadata: nitori_io::Combine>, A: ReceiverAccess<Family = F>>(
    io: &mut A,
) -> Result<[u8; 2], ReadRecordError<F::Error>> {
    let [length] = io.read_array::<1>().await.context(LengthSnafu)?.value;
    ReadLimit::new(&mut *io, usize::from(length))
        .read_word()
        .await
        .context(WordSnafu)
}

fn main() {
    // Without ReadLimit, a two-byte parser reads across into the next record's length.
    let mut payload = b"A\x02BC".as_slice();
    assert_eq!(payload.sync_read_word_unpin().unwrap(), *b"A\x02");

    // Record 1 declares length 1; ReadLimit stops read_word after 1 byte,
    // keeping record 2 (`\x02BC`) readable.
    let mut input = b"\x01A\x02BC".as_slice();
    let Err(ReadRecordError::Word { source }) = input.sync_read_record_unpin() else {
        panic!("expected the word to be cut short");
    };
    assert_eq!(source.completed(), 1);
    assert_eq!(input, b"\x02BC");
    assert_eq!(input.sync_read_record_unpin().unwrap(), *b"BC");
}
```

{{< callout type="info" >}}
**Scope of `ReadLimit`:** `ReadLimit` enforces an **upper bound equal to the declared quota**. It does not verify that the declared length matches the actual record, nor does it discard leftover bytes if a child parser returns early (for instance if a record declares length `5` and `read_word` consumes only `2` bytes, `3` unread payload bytes remain in `input`). To reject trailing bytes or skip unread bytes cleanly back to the next frame boundary, use [`BoundedPayload::decode_to_end` and `BoundedPayload::finish`](/docs/0.1-alpha/nitori/codecs-and-tlv/#4-bounded-payloads-boundedpayload) in `nitori_codec`.
{{< /callout >}}
