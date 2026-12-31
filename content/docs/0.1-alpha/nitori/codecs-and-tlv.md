---
title: "Codecs & TLV (nitori_codec, nitori_tlv)"
linkTitle: Codecs & TLV
weight: 20
toc: true
aliases:
  - /docs/nitori/codecs-and-tlv/
params:
  docsCrates:
    - nitori
    - sakuya_var_int
    - iku
---

`nitori_codec` and `nitori_tlv` build structured wire encoding and decoding directly on `nitori_io`. They solve five problems that recur across QUIC, HTTP/3, Capsules, and MOQT:

1. Decoupling codec implementations from caller entry points while keeping `Send` proofs working across generic sources.
2. Reading a frame or capsule header first, then **retaining the underlying I/O** to stream or skip its payload in stages.
3. Tracking cancellation and mid-value failures so a subsequent parser never reads from the middle of a broken wire value.
4. Preserving per-segment read metadata (such as 0-RTT origin) and write options without silent loss.
5. Preserving non-shortest wire representations (such as 2- or 4-byte QUIC VarInt encodings) when intermediaries forward unknown or opaque TLV envelopes.

---

## 1. Implementing codecs (`DecodeOn` / `EncodeOn`) vs. calling them (`DecodeFrom` / `EncodeInto`)

Values implement **`DecodeOn<A>`** and **`EncodeOn<A>`**, where `A` is a borrowed access `&mut S` (the sealed `BorrowedIo` trait whose `Owner` is `S`). Because the framework requires the implementation for every borrow lifetime (`for<'x> DecodeOn<&'x mut S>`), the associated `Error`, `Decoded`, `Output`, and `Encoded` types must not depend on `'x`. The future types `DecodingOn` and `EncodingOn` use `impl Future` via `#![feature(impl_trait_in_assoc_type)]`.

Callers do **not** implement `DecodeFrom<S, How>` or `EncodeInto<S, How>` directly—the framework provides them automatically for every `DecodeOn` / `EncodeOn` type. Their associated `Decoding` and `Encoding` futures are named types (rather than anonymous `impl Future`), allowing generic callers to prove `Send` without hitting higher-ranked lifetime issues.

---

## 2. Inside an operation vs. on a host executor

Import `nitori_codec::prelude::*` for both entry styles:

- **Inside a `#[call]` operation (on a borrowed access):** call `io.decode::<V>().await` (`Decode` trait) and `io.encode(value).await` (`Encode` trait).
- **On a host executor (memory slice, `Vec<u8>`, mutex-guarded stream):** call `DecodeHostExt` / `EncodeHostExt` methods—including `sync_decode_unpin::<V>()` and `sync_encode_unpin(value)` on in-memory receivers that never return `Pending`.

Built-in `nitori_codec` implementations cover fixed byte arrays `[u8; N]` (decode & encode), byte slices `&[u8]`, and `Bytes` (encode into `Write<()>` sinks, returning the sink's combined write reports). Ordinary fixed-width integer endian reads/writes (`read_be`/`write_be`, `read_le`/`write_le`) live in `nitori_io`, while protocol-defined integer types (such as QUIC `VarInt` in `sakuya_var_int`) implement `DecodeOn` / `EncodeOn` themselves.

---

## 3. Staged decoding (`#[derive(MapIo)]`, `KeepsIo`, `MaybeMapIo`, `Option<T>`)

When a protocol frame or capsule starts with a header followed by a large or unknown payload, decoding the whole message into memory is undesirable. Instead, a staged value decodes its header and keeps the I/O object inside itself so the caller can decide whether to stream, decode, or skip the body.

- **`Decoded = KeepsIo<Self>`** (or `Encoded = KeepsIo<Self::Output>`): build the value inside `KeepsIo::new(|vacant| ...)` with a `Vacant` placeholder in the I/O field. Once the header future completes, `DecodeFrom` fills that slot with either the access (`OnAccess`) or the owned receiver (`OnReceiver`).
- **`#[derive(MapIo)]`**: generates `staged::MapIo` for structs and enums holding I/O (`#[map_io(S)]` for a direct I/O type parameter, or `#[map_io(within = P)]` when a nested field `P: MapIo` holds it). `staged::take_io(value)` splits a staged value into `IoParts { value, io }`, leaving `Vacant` in `value` and returning `io`.
- **`MaybeMapIo` / `MaybeKeepsIo<Self>`**: for enums where only *some* variants retain I/O (unlike `MapIo`, `take_io` is not available because an I/O-free variant holds nothing).
- **`Option<T>` for clean EOF:** decodes from any `nitori_io::AtEnd` source. It checks `at_end()` without consuming a byte, returning `Ok(None)` at clean EOF and otherwise decoding `T` (EOF midway through `T` still surfaces as `option::DecodeOptionError::Value`).

> **Example type: Runnable example** — adapted from [`nitori/crates/nitori_codec/README.md`](https://github.com/opengensokyonet/nitori/blob/main/crates/nitori_codec/README.md).
>
> **Dependencies:** `nitori_call = "0.1.0-alpha.2"`, `nitori_codec = "0.1.0-alpha.2"`, `nitori_io = "0.1.0-alpha.2"`.

```rust
#![feature(impl_trait_in_assoc_type)]

use core::{
    future::Future,
    pin::pin,
    task::{Context, Poll, Waker},
};
use nitori_call::ReceiverAccess;
use nitori_codec::{
    prelude::*,
    staged::{IoParts, KeepsIo, MapIo, take_io},
};
use nitori_io::{Read, calls::ReadArrayError};

#[derive(MapIo)]
#[map_io(S)]
struct Tagged<S> {
    tag: u8,
    source: S,
}

impl<'x, S: ReceiverAccess<Family: Read<Metadata = ()>>> DecodeOn<&'x mut S> for Tagged<S> {
    type Error = ReadArrayError<<S::Family as Read>::Error>;
    type Decoded = KeepsIo<Self>;
    type DecodingOn = impl Future<Output = Result<Self::Decoded, Self::Error>>;

    fn decode_on(source: &'x mut S) -> Self::DecodingOn {
        async move {
            let [tag] = source.decode::<[u8; 1]>().await?;
            Ok(KeepsIo::new(|source| Tagged { tag, source }))
        }
    }
}

fn block_on_ready<T>(future: impl Future<Output = T>) -> T {
    match pin!(future).poll(&mut Context::from_waker(Waker::noop())) {
        Poll::Ready(value) => value,
        Poll::Pending => panic!("in-memory slice does not wait"),
    }
}

fn main() {
    // Staged decode consumes the 1-byte tag and keeps the slice inside `Tagged`.
    let tagged = block_on_ready(Tagged::decode_from(b"abc".as_slice())).unwrap();
    let IoParts { value: tagged, io: mut source } = take_io(tagged);
    assert_eq!(tagged.tag, b'a');
    assert_eq!(source.sync_decode_unpin::<[u8; 2]>().unwrap(), *b"bc");

    // Clean EOF detection via Option<T> (requires AtEnd, implemented by slices).
    let mut single = b"x".as_slice();
    assert_eq!(single.sync_decode_unpin::<Option<[u8; 1]>>().unwrap(), Some(*b"x"));
    assert_eq!(single.sync_decode_unpin::<Option<[u8; 1]>>().unwrap(), None);
}
```

---

## 4. Bounded payloads (`BoundedPayload`)

`BoundedPayload<S, L>` (default `L = usize`, or `VarInt` for QUIC/HTTP/3) constrains a source to a declared payload byte length and tracks its own `PoisonState`:

| Method | Contract |
| --- | --- |
| `remaining() -> L` | Declared payload bytes not yet consumed. |
| `decode::<V, How>()` | Decodes one value as `Whole<V>` inside the payload. If it fails or is dropped after moving bytes, later reads on this payload fail with `PayloadError::Interrupted`—but unread bytes can still be discarded with `finish()`. |
| `decode_to_end::<V, How>()` | Decodes `V` and rejects any leftover payload bytes with `DecodeToEndError::Unread { left }`. |
| `finish()` | Skips all remaining payload bytes (using `nitori_io::Skip`) and returns the underlying stream positioned at the next frame boundary. If the source ends early, fails with `PayloadError::Truncated { missing }`. |
| `into_source()` | Returns `Ok(S)` immediately if `remaining == 0`, the payload is not truncated, and no `Whole` value is interrupted; otherwise returns `Err(self)`. |

On the write side, `nitori_codec::payload::encode_payload(sink, length, value)` wraps `sink` in `WriteLimit` and returns `EncodePayloadError::ShortPayload { source: ShortPayloadError }` if the encoder completes before writing all `length` bytes.

---

## 5. Interruption and cancellation (`Whole<T>`, `PoisonState`, `Poisonable`)

If an async decoder or encoder fails—or its future is dropped—after moving some bytes, the underlying byte stream is no longer aligned to a value boundary. `Whole<T>` prevents a later parser from silently reading garbage out of the middle of a partial value:

- A resource (such as `BoundedPayload` or `Poisonable<I>`) holds a `PoisonState`, implements `Poison`, and calls `PoisonState::check()` at the start of every capability (including `AtEnd` and `ExactLen`).
- `Whole<T>` runs `T` over a `whole::TrackedAccess` that tags capability calls with an owner identity allocated by `PoisonState`:
  1. **Failure or drop before moving any byte** (for example clean EOF on byte 0): the resource remains `InLine` and can be used or retried normally.
  2. **Dropped after moving at least one byte**: the resource stays **`PoisonError::Midway`**, refusing every other operation (including nested or sibling calls) from then on.
  3. **Error returned after moving at least one byte**: `Whole<T>` marks the resource **`PoisonError::Interrupted`** permanently.
  4. **Completion after moving bytes**: `Whole<T>` removes its layer, returning the resource to `InLine` (unless an inner `Whole` was dropped midway, which marks it `Interrupted`).

Between two `Whole<T>` values the stream is in line, so a composite type whose fields are each `Whole` can stop between fields; a value that must be all-or-nothing is itself wrapped in `Whole`. For concrete multi-step tests covering `Midway`, `Interrupted`, nested `Whole` drops, and `Poisonable<I>`, see [`nitori/crates/nitori_codec/tests/whole.rs`](https://github.com/opengensokyonet/nitori/blob/main/crates/nitori_codec/tests/whole.rs) and [`src/poisonable.rs`](https://github.com/opengensokyonet/nitori/blob/main/crates/nitori_codec/src/poisonable.rs).

---

## 6. Metadata, write options, lengths, and streaming payload wrappers

### Preserving read metadata and write options (`Value<V, M>`)

Sources can tag read segments with metadata `M: nitori_io::Combine` (for example whether bytes arrived in 0-RTT), and sinks accept write options `O` in `Write<O>`:

- **Base values**—`nitori_codec`'s built-in fixed-size array codec (`[u8; N]` implements both `DecodeOn` and `EncodeOn`, whereas `&[u8]` and `Bytes` have built-in `EncodeOn` implementations only) and protocol-defined integer types that implement `DecodeOn`/`EncodeOn` themselves (such as QUIC `VarInt` in `sakuya_var_int`; ordinary fixed-width integer endian reads/writes live in `nitori_io`)—implement `DecodeOn` only for `Metadata = ()` and `EncodeOn` only for `Write<()>`. Attempting to decode a base value directly from a source with non-unit metadata fails at compile time so metadata cannot be silently discarded:

  > **Example type: Compile-fail example** — from [`nitori/crates/nitori_codec/README.md`](https://github.com/opengensokyonet/nitori/blob/main/crates/nitori_codec/README.md).

  ```rust
  #![feature(impl_trait_in_assoc_type)]
  use nitori_call::{ReceiverAccess, call};
  use nitori_codec::prelude::*;
  use nitori_io::{Read, calls::ReadArrayError};

  #[derive(Default)]
  struct Early(bool);
  impl nitori_io::Combine for Early {
      fn combine(self, next: Self) -> Self {
          Early(self.0 || next.0)
      }
  }

  // Rejected (E0277): `[u8; 2]` requires `Metadata = ()`; wrap in `Value<[u8; 2], Early>` instead.
  #[call(sync)]
  async fn drops<F: Read<Metadata = Early>>(
      io: &mut impl ReceiverAccess<Family = F>,
  ) -> Result<[u8; 2], ReadArrayError<F::Error>> {
      io.decode::<[u8; 2]>().await
  }
  ```

- **`nitori_io::Value<V, M>`** wraps a base value `V` with the merged metadata `M` of the bytes it read (using `MergedMetadata`), or supplies `M` as the write options of every byte `V` writes (using `MappedOptions` + `FixedOptions`).
- **Composite values** parameterize over `M = ()` (or `O = ()`), storing each base field as `Value<Field, M>`. When writing a value whose options differ from the sink's options (for example writing into a `Vec<u8>` taking `()`), wrap the sink in `MappedOptions::new(sink, FixedOptions(()))`.

### Lengths and streaming sources as payloads

- **`KnownLen`** reports an immediate encoded length (`Length`), with **`Widen`** converting narrower unsigned lengths (such as `usize` to `u64`) without loss.
- **`ExactLen`** reports a source's remaining length asynchronously through `remaining_len().await` (constructors taking `ExactLen` use the `_async` suffix, such as `Tlv::new_async`).
- **Bare sources cannot be encoded directly** (compile-fail `E0277`); wrap a source explicitly to choose the copy pairing:
  - **`payload::Chunks { source, chunk_maximum }`**: `ReadChunk` source → `Write` sink (preserves shared chunks such as `Bytes` without copying).
  - **`payload::Fill { source, chunk_maximum }`**: `Read` + `AtEnd` source → `WriteLent` sink (reads directly into sink-lent storage).
  - **`payload::Buffered { source, buffer }`**: `Read` source → `Write` sink through a caller-provided slice.

> **Example type: Runnable example** — from [`nitori/crates/nitori_codec/README.md`](https://github.com/opengensokyonet/nitori/blob/main/crates/nitori_codec/README.md).
>
> **Dependencies:** `nitori_call = "0.1.0-alpha.2"`, `nitori_codec = "0.1.0-alpha.2"`, `nitori_io = "0.1.0-alpha.2"` (direct `nitori_call` dependency required because `#[call]` expands to `::nitori_call`). Run with `cargo run` on `nightly-2026-12-22`; exits with status `0` after asserting `count == 7`, `output == b"payload"`, and `source == b" and more"`.

```rust
#![feature(impl_trait_in_assoc_type)]
use core::num::NonZeroUsize;
use nitori_call::{ReceiverAccess, call};
use nitori_codec::{payload::Chunks, prelude::*};
use nitori_io::{ReadChunk, Write, adapters::ReadLimit};

#[call(sync)]
async fn write_bounded<F, G>(
    source: &mut impl ReceiverAccess<Family = F>,
    output: &mut impl ReceiverAccess<Family = G>,
) -> u64
where
    F: ReadChunk<Metadata = (), Error = !>,
    G: Write<(), Report = (), Error = !>,
{
    output
        .encode(Chunks {
            source: ReadLimit::new(source, 7u8),
            chunk_maximum: NonZeroUsize::new(4).unwrap(),
        })
        .await
        .unwrap()
        .count
}

fn main() {
    let mut source = &b"payload and more"[..];
    let mut output = Vec::new();
    let count = (&mut source, &mut output).sync_write_bounded_unpin();
    assert_eq!((count, &output[..]), (7, &b"payload"[..]));
    assert_eq!(source, b" and more");
}
```

---

## 7. Protocol-independent TLV envelopes (`nitori_tlv`)

`nitori_tlv` provides generic Type-Length-Value framing built on `nitori_codec`:

- **`TlvHeader<T, L>`** decodes **both** raw type and raw length fields before interpreting `T`. If type validation rejects the code point, the error still carries the complete raw header so the caller knows how many payload bytes to skip.
- **`TypeField`** converts between the raw wire type and a typed enum, requiring **lossless round-trip (`to_raw`)**—including non-shortest encoding width choices.
- **`PayloadLen`** extracts the logical byte count from the length field independently of its encoded width.
- **Whole vs. staged payloads:** `Tlv<T, L, V>` decodes `V` as `Whole<V>` (rejecting unread trailing bytes), while `Tlv<T, L, BoundedPayload<S, ...>>` retains the source so endpoints can stream or skip unknown types (`payload.finish().await`) and intermediaries can forward them verbatim.
- **Compile-time disjoint type registries:** `TypePart`, `ClaimedValues`, and `TypeSet` verify at compile time (`const` assertions) that independent extension crates do not claim overlapping TLV type ranges (`CLAIMS_VALID`).
- **No write rollback:** on encode, header fields write with their own options and the payload writes into a bounded sink; `TlvOutput` separates the header report from the payload output. Cancellation or error never rolls back bytes already accepted by the sink.

---

### Example 1: Whole vs. staged TLV decoding, boundary recovery, and shortfall diagnostics

> **Example type: Integration excerpt** — adapted from [`sakuya/crates/sakuya_var_int/tests/tlv.rs:27–91, 442–499`](https://github.com/opengensokyonet/sakuya/blob/main/crates/sakuya_var_int/tests/tlv.rs).
>
> **Dependencies & source alignment:** Run the full test suite inside a cloned [`sakuya`](https://github.com/opengensokyonet/sakuya) Git `main` checkout (`cargo test --locked -p sakuya_var_int --test tlv`), or wait until `sakuya_var_int` is published to crates.io (`0.1.0-alpha.1`) so `nitori_call`, `nitori_codec`, `nitori_io`, `nitori_tlv`, and `sakuya_var_int` all resolve from crates.io. **Do not mix crates.io `nitori_*` (`0.1.0-alpha.2`) with Git `main` `sakuya_var_int`** (which currently pins an earlier Git revision of `nitori_*` at `0.0.0`), or Cargo will produce duplicate trait identities across sources.

Here, the wire bytes `\x80\0\0\x01\x40\x03abc!` encode a TLV envelope whose type (`1`) uses a **4-byte** QUIC VarInt (`80 00 00 01`) and whose length (`3`) uses a **2-byte** QUIC VarInt (`40 03`), followed by 3 payload bytes (`abc`) and a trailing byte (`!`) belonging to the next message:

```rust
use core::{
    future::Future,
    pin::pin,
    task::{Context, Poll, Waker},
};
use nitori_call::DirectAccess;
use nitori_codec::{BoundedPayload, PayloadError, payload::DecodeToEndError, prelude::*, staged::MapIo};
use nitori_io::KnownLen;
use nitori_tlv::{DecodeTlvError, Tlv, TlvHeader, TypeField, UnclaimedTypeError};
use sakuya_var_int::{VarInt, VarIntField};

#[derive(Clone, Copy, Debug, PartialEq, Eq)]
struct Tag<const N: u32>;

impl<const N: u32> From<Tag<N>> for VarInt {
    fn from(_: Tag<N>) -> Self {
        Self::from_u32(N)
    }
}

impl<const N: u32> TryFrom<VarInt> for Tag<N> {
    type Error = UnclaimedTypeError<VarInt>;
    fn try_from(raw: VarInt) -> Result<Self, Self::Error> {
        if raw == VarInt::from_u32(N) {
            Ok(Self)
        } else {
            Err(UnclaimedTypeError { raw })
        }
    }
}

impl<const N: u32> TypeField for Tag<N> {
    type Raw = VarInt;
    type Error = UnclaimedTypeError<VarInt>;
    fn to_raw(&self) -> VarInt {
        (*self).into()
    }
    fn try_from_raw(raw: VarInt) -> Result<Self, Self::Error> {
        Self::try_from(raw)
    }
}

type Raw = VarIntField<VarInt>;
type Typed = VarIntField<Tag<1>>;

fn block_on_ready<T>(future: impl Future<Output = T>) -> T {
    match pin!(future).poll(&mut Context::from_waker(Waker::noop())) {
        Poll::Ready(value) => value,
        Poll::Pending => panic!("in-memory slice does not wait"),
    }
}

fn demo() {
    // Non-shortest 4-byte type (1) + 2-byte length (3) + payload "abc" + trailing "!"
    let bytes = &b"\x80\0\0\x01\x40\x03abc!"[..];

    // 1. Decode raw header first, then validate into Typed while keeping non-shortest width.
    let mut input = bytes;
    let raw = input.sync_decode_unpin::<TlvHeader<Raw, Raw>>().unwrap();
    let header = raw.try_into_type::<Typed>().unwrap();
    assert_eq!(input, b"abc!");
    assert_eq!(header.known_len(), 6);
    assert_eq!(header.try_into_type::<Raw>().unwrap(), raw);

    // 2. Whole-value decode stops at the exact payload boundary and preserves original width.
    let mut input = bytes;
    let whole = input.sync_decode_unpin::<Tlv<Typed, Raw, [u8; 3]>>().unwrap();
    assert_eq!(whole.header, header);
    assert_eq!(whole.payload, *b"abc");
    assert_eq!(whole.known_len(), 9);
    assert_eq!(input, b"!");

    // 3. Staged BoundedPayload: consume 1 byte, then finish() skips the remaining 2 bytes
    //    and returns the stream at the exact same boundary ("!").
    let staged = block_on_ready(Tlv::<Raw, Raw, BoundedPayload<_, VarInt>>::decode_from(
        DirectAccess(bytes),
    ))
    .unwrap();
    let staged = staged.try_into_type::<Typed>().unwrap();
    let mut body = staged.map_io(|io| io.0).payload;
    assert_eq!(body.remaining(), VarInt::from(3u8));
    assert_eq!(block_on_ready(body.decode::<[u8; 1], _>()).unwrap(), [b'a']);
    assert_eq!(body.remaining(), VarInt::from(2u8));
    assert_eq!(block_on_ready(body.finish()).unwrap(), b"!");

    // 4. Re-encoding `whole` preserves the exact 9 original wire bytes (including non-shortest widths).
    let mut output = Vec::new();
    output.sync_encode_unpin(whole).unwrap();
    assert_eq!(output, &bytes[..9]);

    // 5. Truncated maximum-length payload reports the exact missing byte count (VarInt::MAX - 2).
    let truncated = &b"\x01\xff\xff\xff\xff\xff\xff\xff\xffab"[..];
    let staged = block_on_ready(Tlv::<Typed, Raw, BoundedPayload<_, VarInt>>::decode_from(
        DirectAccess(truncated),
    ))
    .unwrap();
    let body = staged.map_io(|io| io.0).payload;
    assert_eq!(body.remaining(), VarInt::MAX);
    let err = block_on_ready(body.finish()).unwrap_err();
    assert!(matches!(
        err,
        PayloadError::Truncated { missing } if missing.get() == VarInt::MAX.saturating_sub(2u8.into())
    ));

    // 6. Decoding fewer bytes than declared in whole mode reports Unread and leaves remaining bytes intact.
    let mut short_reader = &b"\x01\x03abc!"[..];
    let err = short_reader
        .sync_decode_unpin::<Tlv<Typed, Raw, [u8; 2]>>()
        .unwrap_err();
    assert!(matches!(
        err,
        DecodeTlvError::Payload { source: DecodeToEndError::Unread { left } }
            if left.get() == VarInt::from(1u8)
    ));
    assert_eq!(short_reader, b"c!");
}
```

---

### Example 2: Capsule wire-width preservation (`iku_capsule`)

> **Example type: Runnable example** — from [`iku/crates/iku_capsule/src/lib.rs:47–97`](https://github.com/opengensokyonet/iku/blob/main/crates/iku_capsule/src/lib.rs).
>
> **Dependencies & source alignment:** Run directly inside a cloned [`iku`](https://github.com/opengensokyonet/iku) Git `main` checkout (`cargo test --locked -p iku_capsule --doc`), or wait until `iku_capsule` and `sakuya_var_int` are published to crates.io (`0.1.0-alpha.1`) so `iku_capsule`, `nitori_codec`, `nitori_io`, and `sakuya_var_int` all resolve from crates.io. **Do not mix crates.io `nitori_*` (`0.1.0-alpha.2`) with Git `main` `iku_capsule`** (which pins an earlier Git revision of `nitori_*` at `0.0.0`).

RFC 9297 §3.2 requires intermediaries to forward unknown capsules unmodified. Here, the input `40 05 40 02 08 09 06 00` contains a capsule with 2-byte type `5` (`40 05`), 2-byte length `2` (`40 02`), payload `08 09`, and a following capsule header `06 00`:

```rust
use iku_capsule::{Capsule, CapsuleHeader, CapsuleType};
use nitori_codec::prelude::*;
use nitori_io::Value;
use sakuya_var_int::{VarInt, VarIntField, VarIntWidth};

fn main() {
    // 1. Decode one capsule; leave the next capsule header (06 00) unread.
    let wire: &[u8] = &[0x40, 5, 0x40, 2, 8, 9, 6, 0];
    let mut input = wire;
    let capsule = input.sync_decode_unpin::<Capsule<CapsuleType, [u8; 2]>>().unwrap();
    assert_eq!(capsule.payload, [8, 9]);
    assert_eq!(input, &[6, 0]);

    // Verbatim forwarding preserves the original non-shortest widths (6 bytes).
    let mut forwarded = Vec::new();
    forwarded.sync_encode_unpin(capsule).unwrap();
    assert_eq!(forwarded, &wire[..6]);

    // Reconstructing a fresh capsule uses the shortest VarInt widths (4 bytes).
    let mut shortest = Vec::new();
    let fresh = Capsule::new(capsule.header.capsule_type(), capsule.payload).unwrap();
    shortest.sync_encode_unpin(fresh).unwrap();
    assert_eq!(shortest, [5, 2, 8, 9]);

    // 2. Strip read metadata while keeping original wire widths on a header.
    let header = CapsuleHeader {
        capsule_type: Value {
            value: VarIntField::new(CapsuleType::DATAGRAM, VarIntWidth::Two).unwrap(),
            metadata: 0usize..2,
        },
        length: Value {
            value: VarIntField::shortest(VarInt::from_u32(3)),
            metadata: 2..3,
        },
    };
    let mut out = Vec::new();
    out.sync_encode_unpin(header.without_metadata()).unwrap();
    assert_eq!(out, [0x40, 0, 3]);
    assert_eq!(header.capsule_type.metadata, 0..2);
    assert_eq!(header.length.metadata, 2..3);
}
```
