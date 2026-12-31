---
title: "Buffers, Crypto, Host Traits & Errors"
linkTitle: Buffers, Crypto & Errors
weight: 40
toc: true
aliases:
  - /docs/crates/runtime-and-errors/
  - /docs/nitori/buffers-crypto-and-errors/
params:
  docsCrates:
    - nitori
    - nitori_snafu
    - nitori_snafu_derive
---

This page covers Nitori's storage, cryptography, and host-capability crates (`nitori_buffer`, `nitori_bytes`, `nitori_crypto`, `nitori_clock`, `nitori_runtime`, `nitori_sync`, `nitori_hetero`, `nitori_id`, `nitori_iter`) alongside the error-handling fork `nitori_snafu`.

---

## Buffers and reassembly (`nitori_buffer`, `nitori_bytes`)

### Why paged reassembly beats naive zero-copy on QUIC receive paths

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

### Bounded reassembly and shared `ByteQuota`

`ByteQuota` (`nitori_buffer::byte_quota`) tracks an atomic byte cap shared across multiple queues (such as buffered datagrams across every incoming connection on an endpoint). `quota.charge(len)` returns a `ByteCharge` RAII guard that automatically releases the reservation on `Drop`, so callers cannot leak quota on early return or cancellation.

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

In `sakuya`, `PagedReceiveBuffer` (`sakuya_receive_buffer_paged`) wraps `PagedReassemblyBuffer<VarInt, PAGE_SIZE>` to preserve QUIC stream metadata (`accounted_end`, `final_size`, and `destroy()` semantics) even after stored payload bytes are dropped.

### Choosing the right storage primitive (`nitori_buffer` & `nitori_bytes`)

Each storage component controls a distinct concern—held byte count, allocation lifetime/reuse, cross-holder budget, or cursor access position:

| Component | Primary types | When to use | What it controls |
| --- | --- | --- | --- |
| **FIFO record queue** (`nitori_buffer::record_queue`) | `RecordQueue`, `BlockRecordQueue`, `BoxedRecordQueue`, `RingRecordQueue` | Queuing discrete messages/datagrams with per-record metadata in arrival order while copying bytes out of receive buffers so source allocations are never pinned. Choose `BlockRecordQueue` (fixed blocks, contiguous slices), `BoxedRecordQueue` (exact per-record allocation, zero-copy pop), or `RingRecordQueue` (single reusable ring buffer, may wrap). | **Held bytes** (strict byte capacity including unused space). |
| **Paged stream reassembly** (`nitori_buffer::reassembly`) | `ReassemblyBuffer`, `PagedReassemblyBuffer` | Reassembling out-of-order or overlapping stream frames written at arbitrary offsets and delivering contiguous prefixes in order without pinning UDP datagram buffers. | **Held bytes & allocation lifetime** (bounded by flow-control window rounded to pages; shares cuts ≥ 512 B, copies smaller tails). |
| **Reclaimable receive pool** (`nitori_buffer::reclaimable`) | `ReclaimableBlock`, `ReclaimableSlice`, `RetiringPool` | Reading repeatedly from sockets into initialized blocks, cutting each packet off the front (`split_to`), and reusing the whole block without re-allocating or re-zeroing once all sliced views drop. | **Allocation lifetime & reuse** (blocks wait in a short retiring queue until outstanding slices release). |
| **Shared byte quota** (`nitori_buffer::byte_quota`) | `ByteQuota`, `ByteCharge` | Bounding total queued bytes across multiple independent queues or connections with atomic accounting and RAII release on drop. | **Cross-holder held-byte budget** (no storage of its own). |
| **Byte cursors & slicing** (`nitori_bytes`) | `AsBuf`, `BytesCursor`, `Join`, `SplitTo` | Reading the same shared `Bytes` or `Chain` from independent cursors, joining byte sequences, or splitting prefixes when storage ownership is already decided. | **Access position & views** (no storage pool or byte cap). |

---

## Cryptographic capabilities (`nitori_crypto`)

`nitori_crypto` (`#![no_std]`, depending on `smallvec`, `nitori_snafu`, and `zeroize`) defines algorithm code points (`AeadAlgorithm`, `HashAlgorithm`, `NamedGroup`, `SignatureScheme`) separately from the capability traits (`Hash`, `Hmac`, `Hkdf`, `KeyExchange`, `SignatureVerify`, `Random`, `Aead`, `HeaderProtection`).

### Type-branded algorithm support (`Issuer` and `Supported<C, A>`)

When a protocol asks a backend whether it supports an algorithm (such as `NamedGroup::X25519MLKEM768`), the backend does not return a bare `bool`—it returns `Option<Supported<Self, NamedGroup>>`:

- **`Issuer::Token`** is an associated type on `Issuer` required by `Supported::new(token, algorithm)`. Rust's trait syntax itself does not enforce visibility on `Token`; keeping `Token` private and unconstructible outside the backend crate is an **implementor contract** ([`nitori_crypto/src/supported.rs:3–24`](https://github.com/opengensokyonet/nitori/blob/main/crates/nitori_crypto/src/supported.rs#L3-L24)) that each real backend maintains so external crates cannot forge `Supported<C, A>`.
- Operations taking `Supported<C, A>` cannot fail for "unsupported algorithm" at runtime.
- Because `Supported<C, A>` carries no runtime instance of `C` (only `PhantomData<fn() -> C>`), `Issuer` requires every instance of `C` to support the exact same algorithm set. A `Supported` value issued by one backend type is rejected by the compiler if passed to another (the snippet below uses `type Token = ();` solely to demonstrate cross-backend type branding):

> **Example type: Compile-fail example** — from [`nitori/crates/nitori_crypto/src/lib.rs:49–63`](https://github.com/opengensokyonet/nitori/blob/main/crates/nitori_crypto/src/lib.rs).

```rust
use nitori_crypto::{Issuer, Supported};

struct First;
struct Second;
impl Issuer for First { type Token = (); }
impl Issuer for Second { type Token = (); }

fn main() {
    let first: Supported<First, u8> = Supported::new((), 0);
    // Rejected: mismatched types (`Supported<Second, u8>` vs `Supported<First, u8>`)
    let _: Supported<Second, u8> = first;
}
```

### How protocol layers compose crypto capabilities

Each protocol layer requests only the exact capability traits it uses:

1. **TLS 1.3 handshake (`kasen_handshake::crypto::TlsCrypto`):** requires `Hash + Hmac + Hkdf + KeyExchange + SignatureVerify + Random` ([`kasen_handshake/src/crypto.rs:14–19`](https://github.com/opengensokyonet/kasen/blob/main/crates/kasen_handshake/src/crypto.rs)). **Signing is intentionally excluded from `TlsCrypto`:** private-key signing belongs to the credential (`SigningKey`), allowing HSMs, external signers, or software keys to pair with any backend.
2. **TLS 1.3 record streams (`kasen_record`):** adds `Aead` (`B: TlsCrypto + Aead + Clone`, [`kasen_record/src/handshake/entry.rs:92`](https://github.com/opengensokyonet/kasen/blob/main/crates/kasen_record/src/handshake/entry.rs)) to encrypt and authenticate records.
3. **QUIC transport (`sakuya`):** uses `TlsCrypto` for QUIC-TLS handshakes plus `Aead` and `HeaderProtection` for QUIC packet and header protection (RFC 9001).

### Pluggable backends (`std`)

- **`nitori_crypto_ring`**: backed by `ring` (no CMake required).
- **`nitori_crypto_aws_lc`**: backed by `aws-lc-rs`, adding P-521 and ML-KEM hybrid/standalone key exchange (requires a C compiler and CMake).

---

## Clocks, runtime, synchronization, and utilities

### Monotonic time vs. calendar wall clock (`nitori_clock`)

- **`nitori_clock::MonotonicClock`** provides monotonic instants and async `sleep_until` timers for connection drivers, recovery timeouts, and `nitori_driver_timer`. `nitori_clock_tokio::TokioClock` binds it to a Tokio runtime.
- **Wall-clock time is intentionally separate:** X.509 certificate validity and TLS session-ticket lifetimes depend on calendar UTC time, which `kasen_handshake::clock::Clock` supplies via `UtcDateTime` (`SystemClock` with `std`, or deterministic `ManualClock` for tests and replay).

### Task ownership and blocking offload (`nitori_runtime`)

- `Spawn`, `SpawnBlocking`, and `Runtime` (`Spawn` + monotonic `Clock`) are `core`-only traits (`nitori_runtime` with `default-features = false`).
- **`TaskHandle<T>` is `#[must_use]`:** dropping a handle requests cancellation without waiting for cleanup; call `abort()` and `.await` to wait for exit, or `detach()` to let a task run independently.
- With the default `std` feature, `nitori_runtime` adds `TaskTracker` (`TaskTrackerToken`, `WaitIdle`) for structured shutdown of spawned connection tasks. `nitori_runtime_tokio` binds all traits to Tokio.

### Host-chosen synchronization (`nitori_sync`)

`nitori_sync` lets libraries parameterize shared state over a `Synchronization` strategy chosen once by the host:

- **`RefCellSynchronization`** (`Rc<RefCell<T>>`, `LocalShare`): single-threaded, `!Send`, `!Sync`, no atomic locking overhead; works in `no_std + alloc`.
- **`MutexSynchronization`** (`Arc<std::sync::Mutex<T>>`, requires `std`): multi-threaded; resulting handles are `Send` and `Sync` whenever the wrapped state is `Send`.

### Supporting utility crates

- **`nitori_hetero`** (`core`-only): canonical segmented heterogeneous lists (`List!`, `list!`, `list_pat!`) and sums (`Sum!`) powering static part lists, `Needs` tuples, and typed error sums without allocation or trait objects.
- **`nitori_id`** (`core` + target atomics, no `alloc`, zero deps): process-unique, never-reused identifiers backed by an atomic `u64` counter ([`nitori_id/src/lib.rs:10–47`](https://github.com/opengensokyonet/nitori/blob/main/crates/nitori_id/src/lib.rs#L10-L47)).
- **`nitori_iter`** (`core`-only): lending iterators (`LendNext`) and `FromIter` adapters for ordinary iterators.

---

## Error handling (`nitori_snafu`)

- **Repository:** [github.com/opengensokyonet/snafu](https://github.com/opengensokyonet/snafu)
- **Published crates:** `nitori_snafu` `0.1.0-alpha.2` (library name `snafu`) and `nitori_snafu_derive` `0.1.0-alpha.1`
- **Toolchain / MSRV:** Stable Rust `1.65` manifest MSRV when built with `default-features = false` (without `rust_1_81`); **Rust `1.81+`** when using default features (`std`, `rust_1_81`) or enabling `rust_1_81` (`core::error::Error`).

### Why this fork exists

`nitori_snafu` forks [SNAFU](https://github.com/shepmaster/snafu) `0.9.2` while [upstream PR #565](https://github.com/shepmaster/snafu/pull/565) is pending. Generic protocol crates (such as `nitori_io`, `nitori_codec`, and `kyouko_connection`) wrap a caller-supplied underlying error `E` without forcing `E: Debug + Display + Error + 'static` onto every construction site—for example when `E` is `!`, a borrowed error, or an internal diagnostic-free marker.

`nitori_snafu` decouples **constructing** a typed error (`context`, `into_error`, `build`) from **reporting** it (`Debug`, `Display`, `Error`, `ErrorCompat`), generating conditional trait bounds on the diagnostic impls automatically:

> **Example type: Runnable example** — from [`snafu/tests/conditional_bounds.rs:10–65`](https://github.com/opengensokyonet/snafu/blob/main/tests/conditional_bounds.rs).
>
> **Dependencies:** `snafu = { package = "nitori_snafu", version = "0.1.0-alpha.2", default-features = false, features = ["std", "rust_1_81"] }` (Rust 1.81+).

```rust
use snafu::{ErrorCompat, ResultExt, Snafu};
use std::error::Error;

// Intentionally implements NO Debug, Display, or Error.
struct Raw<'a>(&'a str);

#[derive(Debug, Snafu)]
enum ReadFailure<E> {
    #[snafu(display("read failed after {completed} bytes"))]
    Host { source: E, completed: usize },
    #[snafu(display("unexpected EOF after {completed} bytes"))]
    Eof { completed: usize },
}

fn attach<T, E>(result: Result<T, E>) -> Result<T, ReadFailure<E>> {
    result.context(HostSnafu { completed: 3usize })
}

fn main() {
    // 1. A non-Error, borrowed source can still be constructed and formatted.
    let text = String::from("borrowed failure");
    let err = attach::<(), _>(Err(Raw(&text))).err().unwrap();
    assert_eq!(err.to_string(), "read failed after 3 bytes");
    assert!(ErrorCompat::backtrace(&err).is_none());
    match err {
        ReadFailure::Host { source: Raw(s), completed } => {
            assert_eq!(s, "borrowed failure");
            assert_eq!(completed, 3);
        }
        _ => panic!("expected Host variant"),
    }

    // 2. When `E` is `std::io::Error`, the exact same type keeps the full `Error::source()` chain.
    let io_err = attach::<(), _>(Err(std::io::Error::other("device failed")))
        .err()
        .unwrap();
    assert!(io_err.source().unwrap().is::<std::io::Error>());
    let outer = attach::<(), _>(Err(io_err)).err().unwrap();
    assert!(outer.source().unwrap().source().unwrap().is::<std::io::Error>());
    assert_eq!(ErrorCompat::iter_chain(&outer).count(), 3);
}
```
