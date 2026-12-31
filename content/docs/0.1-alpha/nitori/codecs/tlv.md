---
title: "TLV Envelopes (nitori_tlv)"
linkTitle: TLV Envelopes
weight: 10
toc: true
aliases:
  - /docs/nitori/tlv/
  - /docs/nitori/codecs/tlv/
params:
  docsCrates:
    - nitori
    - sakuya_var_int
    - iku
---

`nitori_tlv` provides protocol-independent Type-Length-Value framing built directly on [`nitori_codec`](/docs/0.1-alpha/nitori/codecs/). Across HTTP/3 frames (`hatate`), RFC 9297 Capsules (`iku_capsule`), and QUIC transport parameters, TLV envelopes share a subtle set of wire requirements: headers must decode before rejecting unknown types, intermediaries must forward non-shortest encodings (such as 2- or 4-byte QUIC VarInts) unmodified, and independently developed extension crates must not accidentally claim overlapping type code points.

---

## Core abstractions and contracts

- **`TlvHeader<T, L>`:** decodes **both** raw type and raw length fields before interpreting `T`. If type validation rejects an unknown or unsupported code point, the error still carries the complete raw header so the caller knows how many payload bytes to skip (`BoundedPayload::finish`).
- **`TypeField`:** converts between the raw wire type and a typed domain enum (`try_from_raw` / `to_raw`), requiring **lossless round-trip**—including non-shortest encoding width choices when paired with width-preserving wrappers such as `sakuya_var_int::VarIntField`.
- **`PayloadLen`:** extracts the logical byte count from the length field independently of its wire encoding width.
- **Whole vs. staged payloads:**
  - `Tlv<T, L, V>` decodes `V` as `Whole<V>` through `BoundedPayload::decode_to_end`, rejecting any unread trailing payload bytes (`DecodeToEndError::Unread { left }`).
  - `Tlv<T, L, BoundedPayload<S, ...>>` retains the underlying source inside the decoded envelope so endpoints can stream large payloads or skip unknown types (`payload.finish().await`) and intermediaries can forward them verbatim.
- **Compile-time disjoint type registries:** `TypePart`, `ClaimedValues`, and `TypeSet` verify at compile time (`const` assertions via `CLAIMS_VALID`) that independent extension crates do not claim overlapping TLV type code points or ranges.
- **No write rollback:** on encode, header fields write with their own options and the payload writes into a bounded sink (`encode_payload`); `TlvOutput` separates the header write report from the payload output. Cancellation or error never rolls back bytes already accepted by the sink.

---

## Example 1: Whole vs. staged TLV decoding, boundary recovery, and shortfall diagnostics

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

## Example 2: Capsule wire-width preservation (`iku_capsule`)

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
