---
title: "Streaming I/O (nitori_io)"
linkTitle: Streaming I/O
weight: 20
toc: true
sidebar:
  open: false
aliases:
  - /docs/nitori/io/
params:
  docsCrates:
    - nitori
---

`nitori_io` builds asynchronous byte-stream and discrete-item I/O directly on [`nitori_call`](/docs/0.1-alpha/nitori/calls/). Every capability is a trait on a `ReceiverFamily` (not dyn-compatible; buffer arguments belong to methods and may be unsized, and neither hosts nor buffers require `Send`, `Sync`, `Unpin`, or `'static`). Without the default `std` feature, `nitori_io` builds in `#![no_std]` with `alloc`.

{{< cards >}}
  {{< card link="operations" title="Operations (nitori_io::calls)" subtitle="All primitive & derived reads/writes/skips, 14 EndianValue numeric codecs, stream copies, item sends, error primitives, and pipeline example." >}}
  {{< card link="adapters" title="Adapters, Hosts & Bridges" subtitle="ReadLimit, WriteLimit, ReadSkip, SegmentJoin, UnitWriteBuffer, MergedMetadata, MappedOptions, Chunked, memory hosts, and Tokio/futures/std bridges." >}}
{{< /cards >}}

---

## 1. Byte I/O vs. item I/O

`nitori_io` defines **ten capabilities** ([`nitori_io/src/lib.rs:50–61`](https://github.com/opengensokyonet/nitori/blob/main/crates/nitori_io/src/lib.rs#L50-L61)) split between two families whose progress, EOF, backpressure, and cancellation rules differ fundamentally:

- **Byte I/O** — `Read`, `ReadChunk`, `Skip`, `AtEnd`, `ExactLen`, `Write<O>`, `WriteLent<O>`, and `Flush`.
- **Item I/O** — `ReceiveItem` and `SendItem<Item, O>`.

### Unit of progress

- **Byte I/O:** advances in variable-length byte segments (`ReadSegment<M>`, `ChunkSegment<C, M>`, `WriteSegment<R>`, `LentSegment<R, T>`). Read segments and chunks stop wherever byte metadata changes so distinct attributes are never silently mixed.
- **Item I/O:** moves one whole owned item per poll (`Value<Item, Metadata>`).

### EOF and closure

- **Byte I/O:** `Ok(None)` on a **non-empty** read destination signals EOF; on an empty destination it signals zero progress, not EOF. `AtEnd` queries EOF without consuming bytes, and `ExactLen: AtEnd` queries the exact remaining byte count.
- **Item I/O:** `Ok(None)` on `ReceiveItem` means the source ended normally (it may have dropped earlier items if a queue was cleared). `AtEnd` is not required.

### Backpressure and partial progress

- **Byte I/O:** `Write<O>` may accept only a prefix of `input`; `WriteLent<O>: Write<O>` lends sink storage directly into a synchronous fill closure. `Flush` hands all accepted bytes to lower layers and flushes them (it does not imply remote delivery).
- **Item I/O:** `SendItem<Item, O>` takes an item whole from `&mut Option<Value<Item, &O>>` or leaves it untouched in the slot on `Pending`, `Err`, or `Ok(None)` (for example when a bounded capacity is reached). Sinks that buffer items flush them via `Flush`.

### Cancellation

- **Byte I/O:** a single `Pending` or `Err` poll consumes no bytes, while multi-poll derived operations (`read_exact`, `write_all`, `copy_chunks`, `copy_buffered`) preserve completed prefixes and never roll back. Use `Whole<T>` / `PoisonState` in [`nitori_codec`](/docs/0.1-alpha/nitori/codecs/#5-interruption-and-cancellation-wholet-poisonstate-poisonable) to track mid-value interruption (`Midway` / `Interrupted`).
- **Item I/O:** dropping a waiting `ReceiveItem` or `SendItem` loses no item; multi-waiter sources wake every waiting receiver or sender on arrival or closure so a single wake cannot target a dropped wait.

{{< callout type="info" >}}
**Close and seek are intentionally not `nitori_io` capabilities:** Neither `Shutdown` nor `Seek` exists as a `nitori_io` trait. Transport half-close, stream reset, and cursor seeking remain explicit operations on the underlying receiver or protocol handle, and no bridge or adapter flushes implicitly on `Drop`.
{{< /callout >}}

---

## 2. Segments, `Value<V, M>`, and `Combine` metadata

Every byte poll returns a typed segment structure ([`nitori_io/src/segment.rs`](https://github.com/opengensokyonet/nitori/blob/main/crates/nitori_io/src/segment.rs)):

- **`ReadSegment<M> { count: NonZeroUsize, metadata: M }`** — bytes placed into a `BufMut` sharing one `Read::Metadata` value (e.g., whether those bytes arrived in 0-RTT). A fill stops where attributes change so distinct metadata are never silently mixed.
- **`ChunkSegment<C, M> { chunk: C, metadata: M }`** — owned `C: Buf` chunk from `ReadChunk` (1..=`maximum` bytes) with its metadata.
- **`WriteSegment<R> { count: NonZeroUsize, report: R }`** — accepted byte count plus the sink's `Write<O>::Report`.
- **`LentSegment<R, T> { count: NonZeroUsize, report: R, value: T }`** — bytes kept by a `WriteLent<O>` sink along with its report and the fill closure's return value `T`.
- **`Value<V, M> { value: V, metadata: M }`** — pairs a decoded value with its combined read metadata, a written value with its write options, or a received/sent item with its metadata/`&O` options.

Associated `Metadata` and `Report` types have **no default** (`()` must be written explicitly by hosts without attributes), so a forwarding wrapper that forgets to propagate metadata fails to compile rather than dropping it silently. Multi-segment derived operations merge consecutive attributes via **`Combine: Default`** (`combine(self, next: Self) -> Self`, where `Default::default()` is the identity for zero segments; `()` implements `Combine`).

---

## 3. Writing model: `Write<O>`, `WriteLent<O>`, and `WriteUnit`

- **Parameterized write options (`Write<O>`):** `Write<O>` is generic over write options `O` (use `()` when a sink takes none). A single sink family can implement `Write<O>` for multiple option types—each with its own `Error` and `Report`. Every `poll_write` borrows `&O` for that poll only; `WriteAll` holds `O` by value across `Pending`. Returning `Ok(None)` on non-empty input means zero progress (`WriteZeroError`), never "wait" (`Pending` is for waiting).
- **Lending sink storage (`WriteLent<O>: Write<O>`):** Lets a sink lend a writable region (`Self::Buffer<'l>: BufMut`) wrapped in **`LentBuffer<B>`** (capped to `granted: NonZeroUsize` via `bytes::buf::Limit`) into a synchronous `FnOnce(&mut LentBuffer<...>) -> Result<Filled<T, O>, A>` closure. The sink counts what it keeps from its own storage and returns **`LentOutcome<R, T, A>`**:
  - `LentOutcome::Kept(LentSegment { count, report, value })` — at least one byte written and kept;
  - `LentOutcome::NotKept(value)` — zero bytes put, or the fill bypassed the granted limit;
  - `LentOutcome::GaveUp(abandoned)` — fill aborted (e.g., source returned `Pending` inside `copy_into_lent`), keeping nothing.
  Because `fill` executes within one poll and cannot `.await`, `WriteLent` has no generated async operation; callers invoke `poll_write_lent` inside `poll_access` (or via `PollWriteExt::poll_write_lent`). For `Vec<u8>`, `nitori_io` lends uninitialized tail capacity via **`VecSpareCapacity<'a>`** without zeroing or exposing already-written bytes, committing them to `vec.len()` only on `Kept`.
- **Unit-framed sinks (`WriteUnit: Flush`):** For sinks that emit one framed unit per payload (such as a length-prefixed frame writer), `WriteUnit` defines `type WritePayload` operating over **`WithPayload<Self>`** whose view **`WithPayloadView<'p, V>`** lends both the sink view and `&'p [u8]` payload on every poll (since a stored operation cannot hold a borrowed slice across polls). Paired with [`adapters::UnitWriteBuffer`](/docs/0.1-alpha/nitori/io/adapters/), arbitrary byte writes accumulate in fixed caller storage and flush as framed units.

---

## 4. Length contracts and conversion helpers

### Length contracts (`KnownLen`, `AtEnd`, `ExactLen`, `ByteLength`, `Min`, `Infinite`)

- **`KnownLen`**: synchronous encoded byte count (`known_len(&self) -> Self::Length`), implemented for `[u8; N]`, `&[u8]`, `&mut [u8]`, `Box<[u8]>`, `Vec<u8>`, `VecDeque<u8>`, `Bytes`, `BytesMut`, `DirectAccess<V>`, and `Value<V, M>`. Any `Direct<T>` where `T: KnownLen<Length: From<u8> + PartialEq>` automatically implements `AtEnd` and `ExactLen` with `RemainderError = !`.
- **`AtEnd`**: asynchronously checks whether the cursor is at normal EOF without consuming bytes (`poll_at_end -> Poll<Result<bool, RemainderError>>`). A QUIC stream can answer `false` as soon as one byte arrives, before its final length is known.
- **`ExactLen: AtEnd`**: asynchronously reports exact remaining bytes to normal EOF (`poll_remaining_len -> Poll<Result<Self::Length, RemainderError>>`), returning `Pending` until known (e.g., awaiting QUIC FIN) or `Err(RemainderError)` if unknowable (e.g., stream reset). An unbounded source can report **`Infinite`**.
- **`ByteLength` & `Min<Rhs>`**: logical byte budgets (`u8`, `u16`, `u32`, `u64`, `u128`, `usize`, `Infinite`, or custom types such as `VarInt`) supporting `limit(max: usize) -> usize`, `deduct(count: usize)`, and `is_zero()`. `Min<Rhs>` computes the mathematical minimum across mixed widths—for built-in unsigned integers, a finite right operand selects the result type while `Infinite` on the right preserves the left type—keeping 64-bit or 128-bit budgets exact on 32-bit targets.

For a mutable slice, `known_len()` tracks the unwritten tail as writes advance it. For a vector it reports the current byte length, independent of spare capacity. A single `Skip::poll_skip` takes a `usize` maximum and returns an optional `usize` count. Use [`skip_exact`](/docs/0.1-alpha/nitori/io/operations/#derived-writes-and-skips) for a wider logical budget.

### Explicit conversion helpers (`helpers` and `Poll*Ext`)

`nitori_io` intentionally provides **no blanket impls** between `Read` and `ReadChunk`:

- **`helpers::poll_read_from_chunk`**: fills a `BufMut` from one `ReadChunk` poll without retaining a tail (hosts must run terminal-error checks first because an empty destination returns `Ok(None)` locally).
- **`helpers::poll_chunk_from_read`**: adapts a `Read` host into chunked output using caller-managed `&mut Option<Storage>`, `create`, and `finish` closures, keeping empty storage across `Pending` and giving the caller full control over allocation caps and fallibility.
- **`PollReadExt` & `PollWriteExt<O>`**: direct one-poll synchronous helpers (`poll_read`, `poll_read_chunk`, `poll_write`, `poll_write_lent`) on any `Pin<&mut Receiver>`.

---

## 5. Bounding a child parser with `ReadLimit`

> **Example type: Runnable example** — from [`nitori/crates/nitori_io/examples/limited_read/main.rs`](https://github.com/opengensokyonet/nitori/blob/main/crates/nitori_io/examples/limited_read/main.rs). Verified with `cargo run` on `nightly-2026-12-22`.
>
> **Dependencies:** `nitori_call = "0.1.0-alpha.3"`, `nitori_io = "0.1.0-alpha.3"`, `snafu = { package = "nitori_snafu", version = "0.1.0-alpha.2", default-features = false, features = ["rust_1_81"] }`.

`ReadLimit` wraps a parent access with an upper byte budget so a malformed short record cannot let a child parser consume the next record:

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
**Scope of `ReadLimit`:** `ReadLimit` enforces an **upper bound equal to the declared quota**. It does not verify that the declared length matches the actual record, nor does it discard leftover bytes if a child parser returns early (for instance if a record declares length `5` and `read_word` consumes only `2` bytes, `3` unread payload bytes remain in `input`). To reject trailing bytes or skip unread bytes cleanly back to the next frame boundary, use [`BoundedPayload::decode_to_end` and `BoundedPayload::finish`](/docs/0.1-alpha/nitori/codecs/#4-bounded-payloads-boundedpayload) in `nitori_codec`.
{{< /callout >}}

---

## Subsections

- [Operations (`nitori_io::calls`)](/docs/0.1-alpha/nitori/io/operations/) — Complete catalog of primitive & derived operations, 14 `EndianValue` types, stream copies, error primitives, and a full metadata-aware forwarding pipeline.
- [Adapters, Hosts & Bridges](/docs/0.1-alpha/nitori/io/adapters/) — All adapter families, exhaustive capability forwarding, built-in memory hosts, and `std`/`tokio`/`futures` bridges.
