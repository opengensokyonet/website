---
title: "Shared HTTP Semantics & Capsules (iku)"
linkTitle: "Shared Semantics (iku)"
weight: 10
toc: true
aliases:
  - /docs/guides/http/semantics/
params:
  docsCrates:
    - iku
    - nitori
---

## What you will build

Validate a request URI, canonicalize repeated `Content-Length` headers while preserving `Never` indexing on `Authorization`, update an RFC 9218 `Priority` dictionary, and forward an RFC 9297 capsule verbatim without altering its wire VarInt encoding width.

## Requirements

- **Repository**: [github.com/opengensokyonet/iku](https://github.com/opengensokyonet/iku) (nine `no_std + alloc` protocol subcrates on Git `main`, `#![forbid(unsafe_code)]`; `iku 0.1.0-alpha.1` umbrella crate with `default = ["uri", "semantics", "pseudo-headers", "field-coding", "structured-fields"]` and opt-in `extended-connect`, `capsule`, `web-transport`, `full`).
- **Toolchain**: Nightly Rust (`nightly-2026-12-22`, Rust 2024 edition).
- **Runtime model**: Pure value types, parsers, and `nitori_codec` / `nitori_tlv` codecs—no driver future or background task.

## Working example: semantics, Priority update, and verbatim Capsule forwarding

Here one request flows through URI validation, duplicate `Content-Length` canonicalization, RFC 9218 `Priority` modification (`u=3, i` → `u=1, i`), and RFC 9297 capsule forwarding that preserves non-shortest VarInt widths while leaving the next capsule header (`[6, 0]`) untouched in the input slice.

> **Example type: Runnable example** — adapted from [`iku/crates/iku_semantics/README.md`](https://github.com/opengensokyonet/iku) and [`iku/crates/iku_capsule/src/lib.rs`](https://github.com/opengensokyonet/iku/blob/main/crates/iku_capsule/src/lib.rs#L47-L63). The `Cargo.toml` below targets the `iku 0.1.0-alpha.1` umbrella release; on Git `main` subcrates, depend on `iku_uri`, `iku_semantics`, `iku_structured_fields`, and `iku_capsule` from `https://github.com/opengensokyonet/iku` (with `nitori_codec` aligned to the same revision) and replace `iku::<mod>` with `iku_<mod>`. Run with `cargo run` (exits 0 and prints `iku checks passed`).

```toml
[dependencies]
iku = { version = "0.1.0-alpha.1", features = ["capsule"] }
nitori_codec = "0.1.0-alpha.2"
```

```rust
use iku::capsule::{Capsule, CapsuleType};
use iku::semantics::{
    content_length::{ContentLength, ContentLengthKey},
    field::{FieldIndexing, FieldLine, FieldName, FieldSection, FieldValue, ReadField, SetField},
};
use iku::structured_fields::{BareItem, Dictionary, Integer, Item, Key};
use iku::uri::{Authority, PathAndQuery, Scheme};
use nitori_codec::prelude::*;

fn main() -> Result<(), Box<dyn std::error::Error>> {
    // 1. Validate URI components (case-normalizes scheme, rejects userinfo).
    let scheme = Scheme::from_static("HtTpS")?;
    let authority = Authority::new(b"Example.ORG:443")?;
    let implicit = Authority::new(b"example.org")?;
    let target = PathAndQuery::from_static("/v1/upload?part=1")?;
    assert!(authority.eq_normalized(&implicit, &scheme));
    assert!(Authority::new(b"user@example.org").is_err());
    assert_eq!(target.path(), b"/v1/upload");

    // 2. Validate repeated Content-Length and preserve Never indexing on Authorization.
    let mut fields: FieldSection = FieldSection::new();
    fields.append(FieldLine::with_default_indexing(
        FieldName::CONTENT_LENGTH,
        FieldValue::from_static("42, 42")?,
    ));
    fields.append(FieldLine::with_default_indexing(
        FieldName::AUTHORIZATION,
        FieldValue::from_static("Bearer opaque")?,
    ));
    assert_eq!(fields.read_field(ContentLengthKey)?, Some(ContentLength::new(42)));
    assert_eq!(FieldIndexing::default_for(&FieldName::AUTHORIZATION), FieldIndexing::Never);
    // Replace duplicate Content-Length values with one canonical line before forwarding:
    let Ok(()) = fields.set_field(ContentLengthKey, ContentLength::new(42));

    // 3. Parse RFC 9218 Priority (u=3, i) and raise urgency to u=1.
    let raw_priority = FieldValue::from_static("u=3, i")?;
    let mut priority = Dictionary::from_field_value(&raw_priority)?;
    priority.insert(
        Key::from_static("u")?,
        Item::new(BareItem::Integer(Integer::new(1)?)).into(),
    );
    assert_eq!(priority.to_field_value().expect("non-empty").as_bytes(), b"u=1, i");

    // 4. Decode one RFC 9297 capsule with non-shortest widths, leaving the next header [6, 0] intact.
    let wire: &[u8] = &[0x40, 5, 0x40, 2, 8, 9, 6, 0];
    let mut input = wire;
    let capsule = input.sync_decode_unpin::<Capsule<CapsuleType, [u8; 2]>>()?;
    assert_eq!(capsule.payload, [8, 9]);
    assert_eq!(input, &[6, 0]);

    // Forwarding verbatim keeps original widths; constructing fresh uses shortest widths.
    let mut forwarded = Vec::new();
    forwarded.sync_encode_unpin(capsule)?;
    assert_eq!(forwarded, &wire[..6]);

    let mut shortest = Vec::new();
    let fresh = Capsule::new(capsule.header.capsule_type(), capsule.payload)?;
    shortest.sync_encode_unpin(fresh)?;
    assert_eq!(shortest, [5, 2, 8, 9]);

    println!("iku checks passed");
    Ok(())
}
```

## Reference

- **Underlying TLV framing**: [TLV Envelopes (`nitori_tlv`)](/docs/0.1-alpha/nitori/codecs/tlv/)
- **Source files**: [`iku/crates/iku_capsule/src/lib.rs`](https://github.com/opengensokyonet/iku/blob/main/crates/iku_capsule/src/lib.rs) — RFC 9297 capsule codecs and width preservation
- **Next**: [HTTP/1.1 (`kyouko`)](/docs/0.1-alpha/guides/http/http1/)
