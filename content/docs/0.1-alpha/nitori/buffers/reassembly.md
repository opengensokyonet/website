---
title: "Reassembly & Quotas (nitori_buffer)"
linkTitle: Reassembly & Quotas
weight: 10
toc: true
aliases:
  - /docs/nitori/buffers/reassembly/
params:
  docsCrates:
    - nitori
    - sakuya
---

`nitori_buffer` (`#![no_std]` with `alloc`) provides bounded storage structures—paged stream reassembly, FIFO record queues, reclaimable socket receive pools, and shared atomic byte quotas—designed to prevent memory amplification on untrusted network inputs. For the full five-primitive selection table and `nitori_bytes` cursor utilities, see [Buffers & Bytes](/docs/0.1-alpha/nitori/buffers/).

---

## 1. Why paged reassembly beats naive zero-copy on QUIC receive paths

On a QUIC stream, frames arrive out of order inside UDP datagram buffers:

```text
Out-of-order stream frames (inside UDP datagram buffers)
  → write at stream offset into PagedReassemblyBuffer
  → wait until gaps from read_end are filled
  → deliver only the contiguous prefix (read_chunk / read_into)
  → release consumed bytes and drop ByteCharge to return ByteQuota
```

A common temptation is to store zero-copy slices (`Bytes`) cut directly from received UDP datagrams. As documented in [`sakuya_receive_buffer_paged/src/lib.rs:18–31`](https://github.com/opengensokyonet/sakuya/blob/main/crates/sakuya_receive_buffer_paged/src/lib.rs) and [`nitori_buffer/src/reassembly/paged.rs:7–19`](https://github.com/opengensokyonet/nitori/blob/main/crates/nitori_buffer/src/reassembly/paged.rs), that exposes a memory amplification hazard: **a peer sending 1-byte stream frames inside large UDP datagrams could keep dozens of full datagram allocations alive for as long as a small receive window waits to be read.**

`PagedReassemblyBuffer<Offset, PAGE_SIZE>` (default 16 KiB pages, power-of-two enforced at compile time) prevents this by copying incoming slices into offset-aligned pages (`[k·S, (k+1)·S)`) and keeping nothing of the input datagram buffer. Memory held by a stream is therefore bounded by its flow-control window rounded to whole pages, regardless of how the peer fragments frames:

- When `read_chunk` reaches the **end of a page**, the remaining bytes transfer to the caller without copying and the buffer releases the page.
- When a chunk ends **inside a page**, it shares the page allocation without copying if it holds at least **512 bytes** (`LEAST_CUT`), or copies into a right-sized block if shorter so a tiny slice never pins a 16 KiB page.
- Pages written in order track only their contiguous end; a per-byte bitmap is allocated only for pages with an out-of-order gap.

In `sakuya`, `PagedReceiveBuffer` (`sakuya_receive_buffer_paged`) wraps `PagedReassemblyBuffer<VarInt, PAGE_SIZE>` to preserve QUIC stream metadata (`accounted_end`, `final_size`, and `destroy()` semantics) even after stored payload bytes are dropped.

---

## 2. Record queues, reclaimable receive pools, and shared `ByteQuota`

- **FIFO record queues (`nitori_buffer::record_queue`):** `RecordQueue` implementations (`BlockRecordQueue`, `BoxedRecordQueue`, `RingRecordQueue`) copy discrete datagrams/records out of receive buffers so source allocations are never pinned, enforcing strict held-byte capacity (including unused internal space) alongside per-record metadata.
- **Reclaimable receive pools (`nitori_buffer::reclaimable`):** `ReclaimableBlock`, `ReclaimableSlice`, and `RetiringPool` let socket loops read repeatedly into initialized blocks, cut packets off the front (`split_to`), and recycle the whole block without re-allocating or re-zeroing once all outstanding slices drop.
- **Shared byte quota (`nitori_buffer::byte_quota`):** `ByteQuota` tracks an atomic byte cap shared across multiple independent queues or connections (such as buffered datagrams across an endpoint). `quota.charge(len)` returns a `ByteCharge` RAII guard that automatically releases the reservation on `Drop`, so callers cannot leak quota on early return or cancellation.

---

## 3. Runnable example: out-of-order reassembly and `ByteQuota`

> **Example type: Runnable example** — combining [`nitori_buffer/src/reassembly/paged/tests/contract.rs:148–156`](https://github.com/opengensokyonet/nitori/blob/main/crates/nitori_buffer/src/reassembly/paged/tests/contract.rs) and [`nitori_buffer/src/byte_quota.rs:132–159`](https://github.com/opengensokyonet/nitori/blob/main/crates/nitori_buffer/src/byte_quota.rs).
>
> **Dependencies:** `nitori = { version = "0.1.0-alpha.2", features = ["buffer"] }` (if depending directly on `nitori_buffer = "0.1.0-alpha.2"` instead, replace `nitori::buffer` with `nitori_buffer`). Run with `cargo run` on `nightly-2026-12-22`; exits with status `0`.

```rust
use nitori::buffer::{
    byte_quota::ByteQuota,
    reassembly::{ReassemblyBuffer, paged::PagedReassemblyBuffer},
};

fn main() {
    // 1. Out-of-order reassembly delivers only the contiguous prefix from offset 0.
    let mut buffer = PagedReassemblyBuffer::<u64, 4096>::new();
    buffer.write(0, b"0123456789").unwrap();
    buffer.write(10, b"abcdefghij").unwrap();
    buffer.write(30, b"GAP_BEYOND").unwrap(); // gap at 20..30

    let mut out = Vec::new();
    assert_eq!(buffer.read_into(u64::MAX, &mut out), 20);
    assert_eq!(out, b"0123456789abcdefghij");
    assert_eq!(buffer.read_end(), 20);

    // 2. Shared ByteQuota bounds queued bytes across independent holders via RAII ByteCharge.
    let quota = ByteQuota::new(8);
    let charge = quota.charge(8).expect("within capacity");
    assert!(quota.charge(1).is_none());
    quota.count_refused();
    assert_eq!(quota.refused(), 1);

    drop(charge);
    assert_eq!(quota.used(), 0);
    assert!(quota.charge(8).is_some());
}
```
