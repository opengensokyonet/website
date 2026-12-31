---
title: "Operations (nitori_io::calls)"
linkTitle: Operations
weight: 10
toc: true
aliases:
  - /docs/nitori/io/operations/
params:
  docsCrates:
    - nitori
---

`nitori_io` pairs its ten core capability traits (see [Streaming I/O](/docs/0.1-alpha/nitori/io/)) with primitive capability operations and derived async operations under `nitori_io::calls`.

Import `use nitori_io::prelude::*;` to bring all ten capability traits and every generated extension trait (anonymously) into scope. Operations expose **two entry styles**:

1. **Inside a `#[call]` operation (on `&mut impl ReceiverAccess`):** call methods from `{Name}Ext` (e.g., `io.read_exact(...)`, `io.write_be(val, opts)`), or call free functions directly (`calls::copy_chunks(&mut src, &mut dst, max).await`).
2. **On a host executor (memory buffer, bridge, mutex):** call `{Name}HostExt` methods—pinned (`host.read_exact(...)`), unpinned (`host.read_exact_unpin(...)`), or synchronous (`host.sync_read_exact_unpin(...)` when the resource never returns `Pending`). Two-receiver copies are called on a receiver pair (`(&mut src, &mut dst).sync_copy_chunks_unpin(max)`).

> **Note on `sync_*` availability:** `AtEnd` and `ExactLen` are defined with `#[nitori_call::capability]` (async-only, no `sync_*` host method). All other seven generated capabilities (`Read`, `ReadChunk`, `Skip`, `Write`, `Flush`, `ReceiveItem`, `SendItem`) and **every** derived operation in `nitori_io::calls` are annotated `sync` and provide `sync_*` host methods.

---

## 1. Complete operation reference

In the table below, `M = F::Metadata`, `R = <F as Write<O>>::Report` (or `<F as SendItem<Item, O>>::Report`), and `E` is the capability's `Error` (for copies, `RE` is the source error, `WE` is the sink error, and `AE` is `<S as AtEnd>::RemainderError`).

| Category | Access method / Function | Operation struct | Final output | Notes & bounds |
| --- | --- | --- | --- | --- |
| **Primitive read** | `io.read(&mut dest)` | `read::Read` | `Result<Option<ReadSegment<M>>, E>` | Empty `dest` reaches host; `None` on non-empty `dest` = EOF. |
| **Primitive chunk** | `io.read_chunk(max)` | `read_chunk::ReadChunk` | `Result<Option<ChunkSegment<F::Chunk, M>>, E>` | `max: NonZeroUsize`; stops at metadata change. |
| **Primitive skip** | `io.skip(max)` | `skip::Skip` | `Result<Option<F::Count>, E>` | `max: Min<F::Count, Output = F::Count> + Clone` (e.g., `usize`, `u64`, `Infinite`). |
| **Source queries** | `io.at_end()` / `io.remaining_len()` | `at_end::AtEnd` / `exact_len::ExactLen` | `Result<bool, RErr>` / `Result<F::Length, RErr>` | Non-consuming; async-only (`#[capability]`). |
| **Primitive write** | `io.write(&mut input, &opts)` | `write::Write` | `Result<Option<WriteSegment<R>>, E>` | Advances `input` cursor by accepted count; `None` = nothing accepted. |
| **Primitive flush** | `io.flush()` | `flush::Flush` | `Result<(), E>` | Flushes this layer and all lower layers; does not imply remote delivery. |
| **Primitive items** | `io.receive_item()` / `io.send_item(&mut slot)` | `receive_item::ReceiveItem` / `send_item::SendItem` | `Result<Option<Value<Item, M>>, E>` / `Result<Option<R>, E>` | `slot: &mut Option<Value<Item, &O>>`; unaccepted item stays in `slot`. |
| **Exact / full reads** | `io.read_exact(&mut dest, len)` | `calls::ReadExact` | `Result<M, ReadExactError<E>>` | Checks `dest.remaining_mut() >= len` before any I/O; needs `M: Combine`. |
| **Read to EOF** | `io.read_to_end(&mut dest)` | `calls::ReadToEnd` | `Result<ReadTotal<M>, ReadToEndError<E>>` | Full `dest` before confirmed EOF returns `DestinationFullError` (no probe byte). |
| **Chunk streams** | `io.read_chunks(max, chunk_max)` | `calls::ReadChunks` | Yields `ChunkSegment`; final `Result<usize, ReadChunksError<E>>` | Streams `ControlFlow::Continue(seg)` then `Break(...)`; EOF is `Ok(total)`. |
| **Exact chunk stream** | `io.read_chunks_exact(len, chunk_max)` | `calls::ReadChunksExact` | Yields `ChunkSegment`; final `Result<(), ReadChunksExactError<E>>` | Premature EOF returns `IncompleteError` with completed count. |
| **Fixed array read** | `io.read_array::<N>()` | `calls::ReadArray<N>` | `Result<Value<[u8; N], M>, ReadArrayError<E>>` | Zero-length completes locally with `M::default()`. |
| **Endian numeric reads** | `io.read_le::<T>()` / `io.read_be::<T>()` | `calls::ReadLe<T>` / `calls::ReadBe<T>` | `Result<Value<T, M>, ReadLeError<E>>` / `ReadBeError<E>` | All 14 `EndianValue` primitives (see below); reads full `size_of::<T>()` first. |
| **Full & array writes** | `io.write_all(input, opts)` / `io.write_array(arr, opts)` | `calls::WriteAll` / `calls::WriteArray<N>` | `Result<R, WriteAllError<E>>` / `WriteArrayError<E>` | Pass `&mut buf` to `write_all` to retain unaccepted tail on error/cancel. |
| **Endian numeric writes** | `io.write_le(val, opts)` / `io.write_be(val, opts)` | `calls::WriteLe<T>` / `calls::WriteBe<T>` | `Result<R, WriteLeError<E>>` / `WriteBeError<E>` | All 14 `EndianValue` primitives; `R: Combine`. |
| **Derived skips** | `io.skip_exact(len)` / `io.skip_to_end()` | `calls::SkipExact` / `calls::SkipToEnd` | `Result<(), SkipExactError<E, Count>>` / `Result<(), E>` | `SkipExactError` carries non-zero `SkipRemainder<Count>` (`remaining()`). |
| **Stream copies** | `calls::copy_chunks(src, dst, max)` | `calls::CopyChunks` | `Result<CopyTotal<M, R>, CopyChunksError<RE, WE>>` | `ReadChunk` → `Write<M>`; avoids copying owned chunks (`Bytes`). |
| **Lent-storage copy** | `calls::copy_into_lent(src, dst, max)` | `calls::CopyIntoLent` | `Result<CopyTotal<M, R>, CopyIntoLentError<RE, WE, AE>>` | `Read + AtEnd` → `WriteLent<M>` (`M: Combine + Clone`); zero intermediate buffer; safe on cancel while waiting. |
| **Buffered copy** | `calls::copy_buffered(src, dst, buf)` | `calls::CopyBuffered` | `Result<CopyTotal<M, R>, CopyBufferedError<RE, WE>>` | `Read` → `Write<M>` via `&mut [u8]`; flushes each metadata segment before reading next. |
| **Owned item send** | `io.send(item, opts)` | `calls::send::Send` | `Result<R, SendError<E>>` | Struct lives in `calls::send` to avoid shadowing `core::marker::Send`; drops unaccepted item on error/cancel (`SendError::SendZero` on `Ok(None)`). |

---

## 2. Fixed-width endian primitives (`EndianValue`)

`read_le`, `read_be`, `write_le`, and `write_be` accept every type implementing the sealed trait `nitori_io::calls::EndianValue` ([`nitori_io/src/calls/read.rs:510–512`](https://github.com/opengensokyonet/nitori/blob/main/crates/nitori_io/src/calls/read.rs#L510-L512)):

- **Unsigned integers:** `u8`, `u16`, `u32`, `u64`, `u128`, `usize`
- **Signed integers:** `i8`, `i16`, `i32`, `i64`, `i128`, `isize`
- **Floating point:** `f32`, `f64` (preserving exact IEEE-754 bit patterns via `from_{le,be}_bytes` / `to_{le,be}_bytes`)

Pointer-sized encodings (`usize` / `isize`) depend on the target pointer width; prefer fixed-width types for wire formats.

---

## 3. Copy contracts and reusable error primitives

### Stream-to-stream copy contracts

All three copy operations transfer until the source reaches EOF, forwarding **each segment's `Metadata = M` directly as the sink's `Write<M>` options**, and return `CopyTotal { count: u64, metadata: M, report: R }`:

- If a sink expects different options (or `()`), wrap the sink in [`MappedOptions::new(sink, map)` or `MappedOptions::new(sink, FixedOptions(...))`](/docs/0.1-alpha/nitori/io/adapters/).
- To copy **at most / exactly `n` bytes**, wrap the source in `ReadLimit::new(source, n)` and check `total.count == n`.
- A single copy is bounded to `u64::MAX` bytes (exceeding it panics); split larger transfers with successive `ReadLimit` regions.
- Dropping `copy_chunks` or `copy_buffered` while waiting on the sink loses bytes already taken from the source; `copy_into_lent` gives up its loan on source `Pending`, losing nothing while waiting for the source.

### Reusable error primitives (`nitori_io::error`)

Every derived operation defines its own SNAFU-backed error enum/struct with conditional bounds (via [`nitori_snafu`](/docs/0.1-alpha/nitori/errors/)), exposing `completed()` and `host_error()` alongside four reusable primitives in `nitori_io::error`:

- **`IncompleteError`** (private fields enforcing `completed < expected`; validated constructor `IncompleteError::new` returns `CompletedNotBelowExpectedError`)
- **`InsufficientCapacityError`** (private fields enforcing `available < required`, checked before any I/O)
- **`DestinationFullError { completed: usize }`** (destination ran out of room before EOF was confirmed)
- **`WriteZeroError<C = usize> { completed: C }`** (`usize` for single-buffer writes, `u64` for copies)

---

## 4. Runnable example: metadata-aware framed forwarding pipeline

> **Example type: Runnable example** — combines `read_be` / `write_be`, `MergedMetadata`, `ReadLimit`, `skip_exact`, `WriteLimit`, `MappedOptions` (`FixedOptions` + custom `MapOptions`), and `calls::copy_chunks`. Verified with `cargo run` on `nightly-2026-12-22`.
>
> **Dependencies:** `bytes = "1"`, `nitori_call = "0.1.0-alpha.2"`, `nitori_io = "0.1.0-alpha.2"`, `snafu = { package = "nitori_snafu", version = "0.1.0-alpha.2", default-features = false, features = ["rust_1_81"] }`.

This example parses a big-endian frame `[id: u16][body_len: u16][pad_len: u16][pad][payload]` from a source whose segments carry 0-RTT metadata (`Early(bool)`), merges header metadata with `MergedMetadata`, bounds and skips padding with `ReadLimit` + `skip_exact`, rewrites the frame header at `Priority(0)` under a shared `WriteLimit`, and copies payload chunks through `MappedOptions` so 0-RTT and 1-RTT segments keep distinct downstream priorities—then proves that exceeding `WriteLimit` reports `CopyChunksError::WriteZero` with the exact byte count copied before exhaustion:

```rust
#![feature(impl_trait_in_assoc_type)]

use bytes::{Buf, BufMut};
use nitori_call::{ReceiverAccess, call, family_receiver};
use nitori_io::{
    ChunkSegment, Combine, ReadSegment, WriteSegment,
    adapters::{FixedOptions, MapOptions, MappedOptions, MergedMetadata, ReadLimit, WriteLimit},
    calls::{self, CopyChunksError, ReadBeError, SkipExactError, WriteBeError},
    prelude::*,
};
use snafu::{ResultExt, Snafu};
use std::{
    collections::VecDeque,
    num::NonZeroUsize,
    pin::Pin,
    task::{Context, Poll},
};

/// Segment metadata: whether any bytes arrived in 0-RTT.
#[derive(Clone, Copy, Debug, Default, PartialEq, Eq)]
struct Early(bool);

impl Combine for Early {
    fn combine(self, next: Self) -> Self {
        Early(self.0 || next.0)
    }
}

/// Write option: forwarding urgency on the downstream sink.
#[derive(Clone, Copy, Debug, PartialEq, Eq)]
struct Priority(u8);

/// A source yielding tagged segments (e.g., 0-RTT followed by 1-RTT bytes).
struct TaggedSource(VecDeque<(&'static [u8], Early)>);
family_receiver!(impl [] for TaggedSource);

impl Read for TaggedSource {
    type Error = !;
    type Metadata = Early;
    fn poll_read<'v, O: BufMut + ?Sized>(
        host: Pin<&mut Self::ReceiverView<'v>>,
        _: &mut Context<'_>,
        dest: &mut O,
    ) -> Poll<Result<Option<ReadSegment<Early>>, !>>
    where
        Self: 'v,
    {
        let queue = &mut host.get_pin_mut().get_mut().0;
        while let Some((head, _)) = queue.front() {
            if head.is_empty() {
                queue.pop_front();
            } else {
                break;
            }
        }
        let Some((head, meta)) = queue.front_mut() else {
            return Poll::Ready(Ok(None));
        };
        let n = head.len().min(dest.remaining_mut());
        dest.put_slice(&head[..n]);
        *head = &head[n..];
        let meta = *meta;
        if head.is_empty() {
            queue.pop_front();
        }
        Poll::Ready(Ok(NonZeroUsize::new(n).map(|count| ReadSegment {
            count,
            metadata: meta,
        })))
    }
}

impl ReadChunk for TaggedSource {
    type Chunk = &'static [u8];
    fn poll_read_chunk<'v>(
        host: Pin<&mut Self::ReceiverView<'v>>,
        _: &mut Context<'_>,
        maximum: NonZeroUsize,
    ) -> Poll<Result<Option<ChunkSegment<&'static [u8], Early>>, !>>
    where
        Self: 'v,
    {
        let queue = &mut host.get_pin_mut().get_mut().0;
        while let Some((head, _)) = queue.front() {
            if head.is_empty() {
                queue.pop_front();
            } else {
                break;
            }
        }
        let Some((head, meta)) = queue.front_mut() else {
            return Poll::Ready(Ok(None));
        };
        let n = head.len().min(maximum.get());
        let (chunk, tail) = head.split_at(n);
        *head = tail;
        let meta = *meta;
        if head.is_empty() {
            queue.pop_front();
        }
        Poll::Ready(Ok(Some(ChunkSegment {
            chunk,
            metadata: meta,
        })))
    }
}

impl Skip for TaggedSource {
    type Count = usize;
    fn poll_skip<'v, M: nitori_io::Min<usize, Output = usize> + Clone>(
        host: Pin<&mut Self::ReceiverView<'v>>,
        _: &mut Context<'_>,
        maximum: M,
    ) -> Poll<Result<Option<usize>, !>>
    where
        Self: 'v,
    {
        let queue = &mut host.get_pin_mut().get_mut().0;
        while let Some((head, _)) = queue.front() {
            if head.is_empty() {
                queue.pop_front();
            } else {
                break;
            }
        }
        let Some((head, _)) = queue.front_mut() else {
            return Poll::Ready(Ok(None));
        };
        let n = nitori_io::Min::min(maximum, head.len());
        *head = &head[n..];
        if head.is_empty() {
            queue.pop_front();
        }
        Poll::Ready(Ok(Some(n)))
    }
}

/// Sink recording each accepted segment alongside its write priority.
#[derive(Default)]
struct PrioritySink(Vec<(Vec<u8>, Priority)>);
family_receiver!(impl [] for PrioritySink);

impl Write<Priority> for PrioritySink {
    type Error = !;
    type Report = ();
    fn poll_write<'v, I: Buf + ?Sized>(
        host: Pin<&mut Self::ReceiverView<'v>>,
        _: &mut Context<'_>,
        input: &mut I,
        priority: &Priority,
    ) -> Poll<Result<Option<WriteSegment<()>>, !>>
    where
        Self: 'v,
    {
        let bytes = input.copy_to_bytes(input.remaining()).to_vec();
        let count = NonZeroUsize::new(bytes.len());
        if count.is_some() {
            host.get_pin_mut().get_mut().0.push((bytes, *priority));
        }
        Poll::Ready(Ok(count.map(|count| WriteSegment { count, report: () })))
    }
}

struct EarlyToPriority {
    early: Priority,
    regular: Priority,
}

impl MapOptions<Early> for EarlyToPriority {
    type Options = Priority;
    fn map_options<'a>(&'a mut self, early: &'a Early) -> &'a Priority {
        if early.0 { &self.early } else { &self.regular }
    }
}

#[derive(Debug, Snafu)]
enum ForwardError<R, W> {
    Header { source: ReadBeError<R> },
    SkipPadding { source: SkipExactError<R, usize> },
    WriteHeader { source: WriteBeError<W> },
    CopyPayload { source: CopyChunksError<R, W> },
}

#[derive(Debug, PartialEq, Eq)]
struct FrameSummary {
    frame_id: u16,
    header_early: Early,
    payload_early: Early,
    copied: u64,
    write_budget_left: usize,
}

/// Frame layout: `[id: u16 BE][body_len: u16 BE][pad_len: u16 BE][pad][payload]`.
/// Forwards `[id: u16 BE][payload]` under a caller-supplied output byte budget.
#[call(sync)]
async fn forward_frame<R, W>(
    source: &mut impl ReceiverAccess<Family = R>,
    sink: &mut impl ReceiverAccess<Family = W>,
    out_budget: usize,
) -> Result<FrameSummary, ForwardError<R::Error, W::Error>>
where
    R: ReadChunk<Metadata = Early> + Skip<Count = usize>,
    W: Write<Priority, Report = ()>,
{
    // 1. Parse big-endian header fields while merging their Early metadata.
    let mut header_io = MergedMetadata::new(&mut *source, Early::default());
    let frame_id = header_io.read_be::<u16>().await.context(HeaderSnafu)?.value;
    let body_len = usize::from(header_io.read_be::<u16>().await.context(HeaderSnafu)?.value);
    let pad_len = usize::from(header_io.read_be::<u16>().await.context(HeaderSnafu)?.value);
    let header_early = header_io.into_parts().merged;

    // 2. Bound reading to the declared body and skip padding bytes natively.
    let mut body = ReadLimit::new(&mut *source, body_len);
    body.skip_exact(pad_len).await.context(SkipPaddingSnafu)?;

    // 3. Enforce an output byte budget across both the rewritten header and payload.
    let mut limited_sink = WriteLimit::new(&mut *sink, out_budget);
    MappedOptions::new(&mut limited_sink, FixedOptions(Priority(0)))
        .write_be(frame_id, ())
        .await
        .context(WriteHeaderSnafu)?;

    // 4. Copy payload chunks directly, mapping each segment's Early metadata to Priority.
    let mapper = EarlyToPriority {
        early: Priority(1),
        regular: Priority(5),
    };
    let mut mapped_sink = MappedOptions::new(&mut limited_sink, mapper);
    let total = calls::copy_chunks(
        &mut body,
        &mut mapped_sink,
        NonZeroUsize::new(4).unwrap(),
    )
    .await
    .context(CopyPayloadSnafu)?;

    let write_budget_left = limited_sink.into_parts().budget;
    Ok(FrameSummary {
        frame_id,
        header_early,
        payload_early: total.metadata,
        copied: total.count,
        write_budget_left,
    })
}

fn main() {
    // Frame 1: id=0x002A, body_len=8 (2B pad + 6B payload split across 0-RTT "hel" & 1-RTT "lo!").
    // Frame 2: id=0x002B, body_len=4 (0B pad + 4B payload "tail").
    let mut src = TaggedSource(VecDeque::from([
        (&b"\x00\x2A\x00\x08\x00\x02XXhel"[..], Early(true)),
        (&b"lo!\x00\x2B\x00\x04\x00\x00tail"[..], Early(false)),
    ]));
    let mut dst = PrioritySink::default();

    // Forward frame 1 with plenty of budget (10 bytes; uses 2 header + 6 payload = 8).
    let summary = (&mut src, &mut dst)
        .sync_forward_frame_unpin(10)
        .unwrap();
    assert_eq!(
        summary,
        FrameSummary {
            frame_id: 0x002A,
            header_early: Early(true),
            payload_early: Early(true),
            copied: 6,
            write_budget_left: 2,
        }
    );
    // Notice segment metadata boundaries are preserved as distinct sink priorities:
    assert_eq!(
        dst.0,
        [
            (vec![0x00, 0x2A], Priority(0)),
            (b"hel".to_vec(), Priority(1)),
            (b"lo!".to_vec(), Priority(5)),
        ]
    );

    // Forward frame 2 with a tight 4-byte budget (2 header + only 2 of 4 payload bytes fit).
    let Err(ForwardError::CopyPayload { source }) = (&mut src, &mut dst).sync_forward_frame_unpin(4)
    else {
        panic!("expected WriteLimit to reject the excess payload");
    };
    assert!(matches!(source, CopyChunksError::WriteZero { .. }));
    assert_eq!(source.completed(), 2);
}
```
