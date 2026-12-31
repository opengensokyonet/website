---
title: "Buffers & Bytes (nitori_bytes, nitori_buffer)"
linkTitle: Buffers & Bytes
weight: 40
toc: true
sidebar:
  open: false
aliases:
  - /docs/nitori/buffers/
  - /docs/nitori/buffers-and-bytes/
  - /docs/nitori/buffers-crypto-and-errors/
  - /docs/0.1-alpha/nitori/buffers-crypto-and-errors/
params:
  docsCrates:
    - nitori
---

`nitori_bytes` and [`nitori_buffer`](/docs/0.1-alpha/nitori/buffers/reassembly/) provide the byte-cursor, slicing, reassembly, queue, and quota primitives used on receive and send paths across QUIC, TLS, HTTP, and MOQT. Each component deliberately owns one distinct concern—access position, held byte count, allocation lifetime/reuse, or cross-holder budget—so protocol layers avoid hidden memory amplification.

{{< cards >}}
  {{< card link="reassembly" title="Reassembly & Quotas (nitori_buffer)" subtitle="QUIC paged reassembly against memory amplification, FIFO record queues, reclaimable receive pools, and RAII ByteQuota accounting." >}}
{{< /cards >}}

---

## 1. Byte cursors, joining, and zero-copy prefix splits (`nitori_bytes`)

`nitori_bytes` (`#![no_std]` with `alloc`, `#![forbid(unsafe_code)]`) operates on byte storage whose ownership is already decided, exposing three focused traits ([`nitori_bytes/src/lib.rs`](https://github.com/opengensokyonet/nitori/blob/main/crates/nitori_bytes/src/lib.rs)):

### Independent read cursors (`AsBuf`, `BytesCursor`)

`AsBuf` lets multiple parsers borrow independent `Buf` cursors starting at the beginning of the same underlying bytes without mutating or advancing the original value—including across both segments of a `bytes::buf::Chain`:

- For `bytes::Bytes`, `AsBuf::as_buf()` returns a **`BytesCursor<'_>`**. Reading borrows the source; calling `copy_to_bytes(len)` shares the underlying reference-counted bytes for any non-empty range inside a single segment (a range spanning two segments of a `Chain` copies).
- Callers that need a contiguous slice of the unconsumed tail can require `D::Buf<'a>: Into<&'a [u8]>` rather than hardcoding `&[u8]`.

### Joining byte sequences (`Join`)

`Join` consumes a first sequence, a separator, and an iterator of remaining sequences in order, returning the same storage type. For `Bytes` and `Vec<u8>`, the separator is copied so it can live on the caller's stack; segmented buffer types can implement `Join` for borrowed separators.

### Zero-copy prefix cutting (`SplitTo`, `SplitToError`)

`SplitTo` splits a prefix of `n` bytes off the front of a buffer without copying, leaving the tail in place. It is implemented for `Bytes` (read-only pieces), `BytesMut` (independently writable pieces), and `&[u8]` (subslices). Requesting more bytes than remain returns **`SplitToError`** carrying both requested and available counts while leaving the buffer untouched. Because each split piece is one contiguous buffer, QUIC packet handlers use `SplitTo` directly before in-place header unprotection and AEAD opening.

> **Example type: Integration excerpt** — from [`nitori/crates/nitori_bytes/README.md`](https://github.com/opengensokyonet/nitori/blob/main/crates/nitori_bytes/README.md) (executed by `cargo test --locked -p nitori_bytes --doc`).

```rust
use bytes::{Buf, Bytes};
use nitori_bytes::{AsBuf, Join, SplitTo};

// 1. Independent read cursors over a Chain without moving the original cursor.
let data = b"ab".as_slice().chain(b"cd".as_slice());
let mut first = data.as_buf();
let mut second = data.as_buf();
first.advance(2);
assert_eq!(first.chunk(), b"cd");
assert_eq!(second.get_u8(), b'a');
assert_eq!(data.remaining(), 4);

// 2. BytesCursor shares subranges via copy_to_bytes and converts the tail to `&[u8]`.
let source = Bytes::from_static(b"abcdef");
let mut cursor = source.as_buf();
cursor.advance(1);
let part = cursor.copy_to_bytes(2);
let rest: &[u8] = cursor.into();
assert_eq!((&part[..], rest), (&b"bc"[..], &b"def"[..]));

// 3. Join byte sequences with a local separator.
let joined = Bytes::from_static(b"red").join(b", ", [Bytes::new(), Bytes::from_static(b"blue")]);
assert_eq!(&joined[..], b"red, , blue");

// 4. Cut a contiguous prefix without copying.
let mut datagram = &b"headbody"[..];
let head = datagram.split_to(4).unwrap();
assert_eq!((head, datagram), (&b"head"[..], &b"body"[..]));
```

---

## 2. Choosing the right storage primitive (`nitori_buffer` & `nitori_bytes`)

Each storage component controls a distinct concern—held byte count, allocation lifetime/reuse, cross-holder budget, or cursor access position:

| Component | Primary types | When to use | What it controls |
| --- | --- | --- | --- |
| **FIFO record queue** (`nitori_buffer::record_queue`) | `RecordQueue`, `BlockRecordQueue`, `BoxedRecordQueue`, `RingRecordQueue` | Queuing discrete messages/datagrams with per-record metadata in arrival order while copying bytes out of receive buffers so source allocations are never pinned. Choose `BlockRecordQueue` (fixed blocks, contiguous slices), `BoxedRecordQueue` (exact per-record allocation, zero-copy pop), or `RingRecordQueue` (single reusable ring buffer, may wrap). | **Held bytes** (strict byte capacity including unused space). |
| **Paged stream reassembly** (`nitori_buffer::reassembly`) | `ReassemblyBuffer`, `PagedReassemblyBuffer` | Reassembling out-of-order or overlapping stream frames written at arbitrary offsets and delivering contiguous prefixes in order without pinning UDP datagram buffers. | **Held bytes & allocation lifetime** (bounded by flow-control window rounded to pages; shares cuts ≥ 512 B, copies smaller tails). |
| **Reclaimable receive pool** (`nitori_buffer::reclaimable`) | `ReclaimableBlock`, `ReclaimableSlice`, `RetiringPool` | Reading repeatedly from sockets into initialized blocks, cutting each packet off the front (`split_to`), and reusing the whole block without re-allocating or re-zeroing once all sliced views drop. | **Allocation lifetime & reuse** (blocks wait in a short retiring queue until outstanding slices release). |
| **Shared byte quota** (`nitori_buffer::byte_quota`) | `ByteQuota`, `ByteCharge` | Bounding total queued bytes across multiple independent queues or connections with atomic accounting and RAII release on drop. | **Cross-holder held-byte budget** (no storage of its own). |
| **Byte cursors & slicing** (`nitori_bytes`) | `AsBuf`, `BytesCursor`, `Join`, `SplitTo` | Reading the same shared `Bytes` or `Chain` from independent cursors, joining byte sequences, or splitting prefixes when storage ownership is already decided. | **Access position & views** (no storage pool or byte cap). |

---

## Subsection

- [Reassembly & Quotas (`nitori_buffer`)](/docs/0.1-alpha/nitori/buffers/reassembly/) — QUIC paged stream reassembly, FIFO record queues, reclaimable receive pools, and shared `ByteQuota` accounting with a runnable example.
