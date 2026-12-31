---
title: "Adapters, Hosts & Bridges"
linkTitle: Adapters & Bridges
weight: 20
toc: true
aliases:
  - /docs/nitori/io/adapters/
params:
  docsCrates:
    - nitori
---

`nitori_io` ships composable adapters (`nitori_io::adapters`), built-in in-memory hosts (`impls.rs`), and bidirectional ecosystem bridges (`nitori_io::bridge`) for `std::io`, `tokio::io`, and `futures_io`.

---

## 1. Adapters (`nitori_io::adapters`)

Every adapter composes cleanly on **either** a `Receiver` (outside an operation) or a `ReceiverAccess` (inside a `#[call]` via `ProvideAccess` / `ViewProjection`), except `Chunked`, `SegmentJoin`, and `UnitWriteBuffer`, which wrap `Receiver`s directly. Adapters forward all unrelated capabilities unchanged.

### `ReadLimit` and `WriteLimit` — byte quotas and budgets

- **`ReadLimit<IO, L, B>`** (family `Limited<F, L>`, [`read_limit.rs`](https://github.com/opengensokyonet/nitori/blob/main/crates/nitori_io/src/adapters/read_limit.rs)):
  Enforces an upper byte quota `L: ByteLength` across `Read`, `ReadChunk`, `Skip`, `AtEnd`, and `ExactLen` (returning the `Min` of the remaining quota and inner length). Once the quota reaches zero, it reports EOF without polling the inner receiver. Supports `new(io, quota)`, `borrowing(io, &mut quota)`, and `into_parts()`. **Bytes only:** writes, flushes, and items pass through uncounted.
- **`WriteLimit<IO, L, B>`** (family `WriteLimited<F, L>`, [`write_limit.rs`](https://github.com/opengensokyonet/nitori/blob/main/crates/nitori_io/src/adapters/write_limit.rs)):
  Enforces an upper byte budget `L: ByteLength` shared by `Write` and `WriteLent`. At zero budget, it returns `Ok(None)` without polling the inner sink (surfaced by `write_all` and copies as `WriteZeroError`). Supports `new`, `borrowing`, and `into_parts()`. Flushes, reads, and items pass through uncounted.

### `ReadSkip` and `ReadChunkSkip` — synthesized skipping

- **`ReadSkip<IO>` / `ReadChunkSkip<IO>`** (family `Skippable<F, S>`, [`skip.rs`](https://github.com/opengensokyonet/nitori/blob/main/crates/nitori_io/src/adapters/skip.rs)):
  Adds `Skip<Count = usize>` to sources that lack native skipping, forwarding all other capabilities unchanged:
  - `ReadSkip` discards up to 8 KiB per poll into a stack scratch buffer;
  - `ReadChunkSkip` takes and drops one `ReadChunk` per poll without copying.

### `SegmentJoin` — continuous reading across segmented sources

- **`SegmentJoin<IO, S>`** (family `Joined<G>`, [`segment_join.rs`](https://github.com/opengensokyonet/nitori/blob/main/crates/nitori_io/src/adapters/segment_join.rs)):
  Joins a `nitori_call::Segmented` source (such as payload chunks spanning multiple protocol frames) into one continuous read stream exposing `Read`, `ReadChunk`, `Skip`, and `AtEnd`. Runs `NextSegment` inside an inline `CallSlot` (`new`, making the wrapper `!Unpin`) or a caller-pinned slot (`borrowing`), surviving dropped read operations with zero allocation. Does **not** expose `ExactLen`, writes, or items.

### `UnitWriteBuffer` — fixed-storage framing over `WriteUnit`

- **`UnitWriteBuffer<W, B>`** ([`unit_write_buffer.rs`](https://github.com/opengensokyonet/nitori/blob/main/crates/nitori_io/src/adapters/unit_write_buffer.rs)):
  Buffers `Write<()>` calls into fixed caller-provided storage `B: AsRef<[u8]> + AsMut<[u8]>` (rejecting empty storage with `ZeroCapacityError`), emitting full buffers or `Flush` tails as single units via `WriteUnit::write_payload` in an inline `CallSlot` (`!Unpin`, zero allocation). Pending or failed unit writes preserve the buffered bytes; dropping discards unflushed bytes. Exposes `Write<()>` and `Flush` only.

### `MergedMetadata` — accumulating read attributes

- **`MergedMetadata<IO, M, B>`** (family `Merging<F, M>`, [`merged_metadata.rs`](https://github.com/opengensokyonet/nitori/blob/main/crates/nitori_io/src/adapters/merged_metadata.rs)):
  Accumulates metadata from `Read`, `ReadChunk`, and `ReceiveItem` in order via `Combine` into an owned (`new`) or borrowed (`borrowing`) accumulator, exposing `Metadata = ()` to inner parsers that do not handle metadata directly. Skips, length queries, writes, and sends pass through.

### `MappedOptions` — translating write and send options

- **`MappedOptions<IO, P>`** (family `OptionsMapping<F, P>`, [`options.rs`](https://github.com/opengensokyonet/nitori/blob/main/crates/nitori_io/src/adapters/options.rs)):
  Adapts `Write<O>`, `WriteLent<O>` (requires `O: Clone`), and `SendItem<Item, O>` into `Write<M>` / `WriteLent<M>` / `SendItem<Item, M>` using `P: MapOptions<M, Options = O>` (or `FixedOptions(o)` for constant options). Uses an RAII guard on `SendItem` so an unaccepted item returns to the caller's slot even on unwind. Reads, receives, and flushes pass through.

### `Chunked` — owned chunk views over `Read`

- **`Chunked<T>`** ([`adapters.rs`](https://github.com/opengensokyonet/nitori/blob/main/crates/nitori_io/src/adapters.rs)):
  Adds copying `ReadChunk<Chunk = Bytes>` to any `Read` receiver (including bridges) with an explicit `chunk_capacity: NonZeroUsize`. Retains empty scratch storage across `Pending`, never prefetches, and forwards all other capabilities. Short reads still retain the full `min(max, chunk_capacity)` `BytesMut` allocation.

### Exhaustive capability forwarding (`Lent<F>` & `adapters/forward.rs`)

- **`Lent<F>`** ([`adapters.rs:299–465`](https://github.com/opengensokyonet/nitori/blob/main/crates/nitori_io/src/adapters.rs#L299-L465)) forwards all ten capabilities through a `ViewLoan`, enabling adapters built on `ViewProjection` (`ReadLimit`, `WriteLimit`, `ReadSkip`, `ReadChunkSkip`, `MergedMetadata`, `MappedOptions`) to wrap arbitrary parent accesses without duplicating boilerplate.
- **`adapters/forward.rs`** provides internal `#[doc(hidden)]` macros (`forward!` and `declare_capabilities!`) used by `nitori_io` and higher-layer crates in the stack: every wrapper family must explicitly declare `pass`, `with(helper)`, `own`, or `none` for **all ten capabilities** (`all_declared::<Family>()`). Adding a new capability to `nitori_io` causes a compile-time error on any wrapper that has not decided how to handle it, preventing accidental capability bypass.

---

## 2. Built-in in-memory hosts (`impls.rs`)

Memory hosts use `Metadata = ()`, `Report = ()`, `Write<()>` / `WriteLent<()>`, and `Error = !` (except `std::io::Cursor` writes, which preserve `std::io::Error`). None implements `ReceiveItem` or `SendItem`.

| Receiver | `Read` | `ReadChunk` | `Skip` | `AtEnd` / `ExactLen` | `Write<()>` | `WriteLent<()>` |
| --- | --- | --- | --- | --- | --- | --- |
| `&'a [u8]` | yes | borrowed `&'a [u8]` | advance | yes (`KnownLen`) | — | — |
| `&mut [u8]` | — | — | — | yes (unwritten len) | bounded | unwritten rest |
| `Bytes` | yes | zero-copy `split_to` | advance | yes (`KnownLen`) | — | — |
| `BytesMut` | yes | zero-copy `split_to` | advance | yes | append | spare capacity (`split_off`/`unsplit`) |
| `Vec<u8>` | — | — | — | yes (current len) | append | `VecSpareCapacity` (no zeroing) |
| `VecDeque<u8>` | consume front | — | consume front | yes | append | — |
| `std::io::Cursor<T>` (`std`) | `T: AsRef<[u8]> + Unpin` | — | `T: AsRef<[u8]> + Unpin` | `AtEnd`: `AsRef<[u8]> + Unpin`; `ExactLen`: stable byte storage | `Cursor<T>: io::Write, T: Unpin` | — |

Transparent pointer forwarding: `&mut T` and `Box<T>` forward supported capabilities when `T: Unpin`; `Pin<P>` forwards when `P: DerefMut + Unpin` without requiring `T: Unpin` (covering `Pin<&mut T>` and `Pin<Box<T>>`).

---

## 3. External I/O bridges (`nitori_io::bridge`, requires `std`)

- **`bridge::Std<T>`** (feature `std`, default) — wraps `std::io::Read` / `Write` as `Read` and `Write<()>`. Synchronous/blocking: `WouldBlock` and `Interrupted` remain `Err` (never mapped to `Pending`), and `Flush` is intentionally not implemented.
- **`bridge::Tokio<T>`** (feature `tokio`) — wraps `tokio::io::AsyncRead` / `AsyncWrite` as `Read`, `Write<()>`, and `Flush`. Supports `!Unpin` (`get_pin_mut`), non-`Send`, and borrowed hosts without pulling in a Tokio runtime.
- **`bridge::Futures<T>`** (feature `futures`) — wraps `futures_io::AsyncRead` / `AsyncWrite` as `Read`, `Write<()>`, and `Flush`. Depends only on `futures-io` and supports `!Unpin` (`get_pin_mut`).
- **`bridge::ReadAccess<A, M>`** (feature `tokio` or `futures`) — reverse bridge exposing a `ReceiverAccess` inside a `#[call]` as `tokio::io::AsyncRead` or `futures_io::AsyncRead`. Converts errors via `bridge::IntoIoError` (implemented for `io::Error` and `!`), buffers nothing, and accumulates segment metadata via `Combine` (`metadata()` / `take_metadata()`). Writing is not adapted in reverse because close is not a `nitori_io` capability.

All inbound bridges (`Std`, `Tokio`, `Futures`) read through a bounded 8 KiB stack scratch buffer (no `unsafe`, no prefetching, no retained tail), write one contiguous input chunk per poll, do **not** implement `AtEnd` (copy them with `calls::copy_buffered`, not `copy_into_lent`), and never flush or close implicitly.

---

## 4. Runnable example: bridging `std::io` with `Chunked` and `ReadSkip`

> **Example type: Runnable example** — adapts `std::io::Cursor` (which lacks native `ReadChunk` and `Skip` when accessed through `bridge::Std`) by layering `adapters::Chunked` and `adapters::ReadSkip`. Verified with `cargo run` on `nightly-2026-12-22`.
>
> **Dependencies:** `nitori_io = "0.1.0-alpha.2"` (default `std` feature). No nightly `#![feature(...)]` is needed when calling existing host methods without defining new `#[call]` functions.

```rust
use nitori_io::{
    ChunkSegment, PollReadExt,
    adapters::{Chunked, ReadSkip},
    bridge::Std,
    prelude::*,
};
use std::{
    io::Cursor,
    num::NonZeroUsize,
    pin::Pin,
    task::{Context, Poll, Waker},
};

fn main() {
    // Wrap std::io::Cursor via bridge::Std, add chunk reads (Chunked) and skipping (ReadSkip).
    let std_io = Std::new(Cursor::new(b"HEADER:payload"));
    let mut reader = ReadSkip::new(Chunked::new(std_io, NonZeroUsize::new(16).unwrap()));

    // Skip "HEADER:" (7 bytes) through ReadSkip without exposing scratch buffers to callers.
    reader.sync_skip_exact_unpin(7).unwrap();

    // Read a bounded owned `Bytes` chunk without prefetching past the requested maximum.
    let mut cx = Context::from_waker(Waker::noop());
    let Poll::Ready(Ok(Some(ChunkSegment { chunk, metadata: () }))) =
        Pin::new(&mut reader).poll_read_chunk(&mut cx, NonZeroUsize::new(4).unwrap())
    else {
        panic!("in-memory Cursor completes immediately");
    };
    assert_eq!(chunk, &b"payl"[..]);
    assert_eq!(reader.into_inner().into_inner().into_inner().position(), 11);
}
```
