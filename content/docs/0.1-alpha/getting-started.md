---
title: Getting Started
linkTitle: Getting Started
weight: 10
toc: true
aliases:
  - /docs/getting-started/
params:
  docsCrates:
    - nitori
    - nitori_snafu
    - kasen
    - sakuya
    - hatate
    - mystia
---

This guide covers release versions, Rust toolchain and MSRV requirements, installing published crates from crates.io, and running your first protocol checks from a clean Git checkout.

## Release status & version matrix

{{< callout type="warning" >}}
All `0.1.0-alpha.*` releases are experimental previews. Public APIs, crate boundaries, and feature sets may change between alpha releases and are not yet stable production interfaces.
{{< /callout >}}

Crates roll out to [crates.io](https://crates.io/) in dependency order across three distinct installation channels:

| Installation channel | Repositories / packages | Current version & availability |
| --- | --- | --- |
| **1. Published on crates.io today** | `nitori_snafu_derive` (`0.1.0-alpha.1`), `nitori_snafu` (`0.1.0-alpha.2`), and `nitori` + 21 subcrates (`0.1.0-alpha.2`) | Installable directly from crates.io today. |
| **2. Git `main` source checkouts today** | [kasen](https://github.com/opengensokyonet/kasen), [iku](https://github.com/opengensokyonet/iku), [kyouko](https://github.com/opengensokyonet/kyouko), [kosuzu](https://github.com/opengensokyonet/kosuzu), [mystia](https://github.com/opengensokyonet/mystia), [sakuya](https://github.com/opengensokyonet/sakuya), [hatate](https://github.com/opengensokyonet/hatate), [yukari](https://github.com/opengensokyonet/yukari) | Fine-grained subcrates only (`version = "0.0.0"`, `publish = false`); top-level umbrella crates are **not** yet on `main`. |
| **3. Upcoming `0.1.0-alpha.1` registry umbrellas** | Planned `kasen`, `iku`, `kyouko`, `kosuzu`, `mystia`, `sakuya`, `hatate`, `yukari` umbrellas + publishable subcrates | Targeting `0.1.0-alpha.1` on crates.io in dependency order after release-gate acceptance; **not yet installable from crates.io**. |

## Toolchain & MSRV requirements

Keep the three toolchain tiers separate:

1. **`nitori_snafu` manifest MSRV (`1.65`):** `nitori_snafu` declares `rust-version = "1.65"` (Rust 2018 edition) when built with `default-features = false` (without `rust_1_81`).
2. **`nitori_snafu` default or `rust_1_81` features (`1.81+`):** `nitori_snafu`'s default feature set (`std`, `rust_1_81`) and any configuration enabling `rust_1_81` uses `core::error::Error`, which requires **Rust 1.81 or newer**—it does not build on Rust 1.65.
3. **Protocol stack (`nightly-2026-12-22`):** All nine protocol repositories (`nitori`, `kasen`, `sakuya`, `iku`, `kyouko`, `kosuzu`, `hatate`, `yukari`, `mystia`) require nightly Rust and pin `nightly-2026-12-22` (`rustc 1.103.0-nightly`, Rust 2024 edition, Cargo resolver `3`) in `rust-toolchain.toml` with `rustfmt` and `clippy`. Eight of those nine repositories also include the `x86_64-unknown-none` target; **`yukari` is `std`-only and does not configure `x86_64-unknown-none`**.

Nightly features used across the protocol stack include `impl_trait_in_assoc_type` (for `nitori_call` operations and `nitori_codec` implementations), `associated_type_defaults` (in `nitori_codec` and `hatate_connection`), `const_trait_impl` / `const_cmp` (in `nitori_tlv`), and `const_precise_live_drops` (in `iku_web_transport`).

### Native build tools

- **C compiler and CMake:** Required whenever `nitori_crypto_aws_lc` (`aws-lc-rs`) is built, including default test suites in `nitori`, `kasen`, `sakuya`, `hatate`, and `yukari`. On Windows x86-64, also install NASM or set `AWS_LC_SYS_PREBUILT_NASM=1`.
- **Python 3:** Required by repository verification scripts (`scripts/check.sh`). `kyouko`, `kosuzu`, and `yukari` require Python 3.11+. The `sakuya` QUIC Interop Runner recommends Python 3.12.

---

## Channel 1: Published on crates.io today (`nitori` & `nitori_snafu`)

`nitori` and `nitori_snafu` are published at `0.1.0-alpha.2` today. You can run your first framed stream-reassembly and codec program without writing any `nitori_driver` boilerplate.

### 1. Create a nightly project

```sh
cargo new nitori-quickstart
cd nitori-quickstart
```

Add `rust-toolchain.toml` and `Cargo.toml` in the project root:

```toml
# rust-toolchain.toml
[toolchain]
channel = "nightly-2026-12-22"
```

```toml
# Cargo.toml
[package]
name = "nitori-quickstart"
version = "0.1.0"
edition = "2024"

[dependencies]
nitori = { version = "0.1.0-alpha.2", features = ["buffer", "io", "codec"] }
```

### 2. Reassemble out-of-order bytes, decode, and round-trip re-encode (`src/main.rs`)

> **Example type: Runnable example** — adapted from [`nitori/crates/nitori/README.md`](https://github.com/opengensokyonet/nitori/blob/main/crates/nitori/README.md).
>
> **File:** `src/main.rs` | **Run:** `cargo run` | **Expected result:** exits with status `0` after verifying out-of-order reassembly, framing decode, and exact wire round-trip of the decoded payload.

This example feeds out-of-order stream segments into `PagedReassemblyBuffer`, waits until a contiguous prefix is available, decodes a 2-byte big-endian length prefix and payload through `nitori::io`, and re-encodes that decoded length prefix and payload back through `nitori::io` and `nitori::codec`:

```rust
use nitori::buffer::reassembly::{ReassemblyBuffer, paged::PagedReassemblyBuffer};
use nitori::codec::prelude::*;
use nitori::io::prelude::*;

fn main() {
    // Reassemble out-of-order stream segments into contiguous bytes.
    let mut reassembly = PagedReassemblyBuffer::<u64, 4096>::new();
    reassembly.write(2, b"ok").unwrap();
    // Bytes at offset 2..4 cannot be read before 0..2 arrives.
    assert!(reassembly.read_chunk(u64::MAX).is_none());

    reassembly.write(0, &[0x00, 0x02]).unwrap();
    let mut wire = Vec::new();
    reassembly.read_into(u64::MAX, &mut wire);

    // Read a 2-byte big-endian length prefix and exact payload.
    let mut input = wire.as_slice();
    let len = input.sync_read_be_unpin::<u16>().unwrap().value as usize;
    let mut payload = vec![0; len];
    let mut dst = payload.as_mut_slice();
    input.sync_read_exact_unpin(&mut dst, len).unwrap();
    assert_eq!(payload, b"ok");
    assert!(input.is_empty());

    // Re-encode the actual decoded length prefix and payload and verify exact wire round-trip.
    let mut out = Vec::new();
    let encoded_len = u16::try_from(payload.len()).unwrap();
    out.sync_write_be_unpin(encoded_len, ()).unwrap();
    out.sync_encode_unpin(payload.as_slice()).unwrap();
    assert_eq!(out, wire);
}
```

Run it from `nitori-quickstart/`:

```sh
cargo run
```

### Error handling (`nitori_snafu`)

`nitori_snafu` preserves `[lib] name = "snafu"`, so downstream crates consume it under the `snafu` name:

```toml
[dependencies]
# Requires Rust 1.81+ because `rust_1_81` enables `core::error::Error`.
snafu = { package = "nitori_snafu", version = "0.1.0-alpha.2", default-features = false, features = ["rust_1_81"] }
```

To see why the stack uses `nitori_snafu` (conditional `Debug`/`Display`/`Error` bounds for generic protocol errors), see [Buffers, Crypto & Errors](/docs/0.1-alpha/nitori/buffers-crypto-and-errors/#error-handling-nitori_snafu).

To write custom resource-lending `#[call]` operations (including `ReadLimit` and streaming `DATA` frame parsing), continue to [Calls & I/O](/docs/0.1-alpha/nitori/calls-and-io/) and [Codecs & TLV](/docs/0.1-alpha/nitori/codecs-and-tlv/).

---

## Channel 2: Git `main` source checkouts today (subcrates only)

For protocol layers not yet published to crates.io (`kasen`, `iku`, `kyouko`, `kosuzu`, `mystia`, `sakuya`, `hatate`, `yukari`), cloning a repository directly on `main` gives you complete runnable loopback tests and examples without setting up external containers or sibling checkouts.

{{< callout type="warning" >}}
**Do not mix crates.io `nitori_*` with Git `main` protocol crates:**
- `nitori`'s `main` branch is already published at `0.1.0-alpha.2` and resolves `nitori_snafu` from crates.io (`nitori/Cargo.toml:75`).
- The eight protocol repositories on Git `main` currently contain fine-grained subcrates only (`version = "0.0.0"`, `publish = false`, **no** top-level umbrella crates yet) and pin specific upstream Git revisions of `nitori_*` and sibling repositories in `Cargo.toml` / `Cargo.lock`.
- Mixing crates.io `nitori_*` (`0.1.0-alpha.2`) with Git `main` protocol subcrates in one project causes Cargo to compile two distinct copies of `nitori_*` from different sources, producing incompatible duplicate trait identities (`nitori_io::Read`, `nitori_codec::DecodeOn`, etc.). Keep every crate in a Git `main` experiment on one consistent source and revision.
{{< /callout >}}

### Fast first exchanges (no Docker required)

1. **QUIC v1 and v1→v2 negotiated transfer (`sakuya`, requires Bash and OpenSSL):**
   ```sh
   git clone https://github.com/opengensokyonet/sakuya.git
   cd sakuya
   cargo test --locked -p sakuya_interop --lib loopback
   ```
   Source: [`crates/sakuya_interop/src/loopback.rs`](https://github.com/opengensokyonet/sakuya/blob/main/crates/sakuya_interop/src/loopback.rs). Runs client and server over an in-memory network, transfers and verifies a 1,024-byte payload, and checks both packet versions and qlog negotiation records.

2. **HTTP/3 + WebTransport in-memory self-test (`hatate`, requires OpenSSL 3, C compiler, CMake):**
   ```sh
   git clone https://github.com/opengensokyonet/hatate.git
   cd hatate
   cargo run --locked -p hatate_quic_sakuya --example browser_interop -- --self-test-memory
   ```
   Source: [`crates/hatate_quic_sakuya/examples/browser_interop.rs`](https://github.com/opengensokyonet/hatate/blob/main/crates/hatate_quic_sakuya/examples/browser_interop.rs). Exercises HTTP/3 requests and WebTransport streams/datagrams over an in-memory QUIC network (pass `--self-test` instead to run over loopback UDP).

3. **Checked HTTP URIs and Structured Fields (`iku_uri`, `iku_semantics`, `iku_structured_fields` on Git `main`):**

   On `iku`'s `main` branch, run the workspace unit tests directly:

   ```sh
   git clone https://github.com/opengensokyonet/iku.git
   cd iku
   cargo test --locked -p iku_uri -p iku_semantics -p iku_structured_fields
   ```

   > **Example type: Integration excerpt** — uses the fine-grained subcrates present on [`iku` Git `main`](https://github.com/opengensokyonet/iku) (`iku_uri`, `iku_semantics`, `iku_structured_fields`), inside a function returning `Result<(), Box<dyn core::error::Error>>`.

   ```rust
   use iku_semantics::{field::FieldValue, target::TargetUri};
   use iku_structured_fields::{BareItem, Dictionary, Integer, Item, Key, ListMember};
   use iku_uri::{Authority, PathAndQuery, Scheme};

   // 1. Construct a checked HTTP target URI (RFC 3986 + RFC 9110 §7.1).
   let target = TargetUri::new(
       Scheme::HTTPS,
       Some(Authority::new(b"example.org:443")?),
       PathAndQuery::from_static("/events?live=1")?,
   )?;
   assert_eq!(target.authority().unwrap().port(), Some(443));

   // 2. Parse an RFC 9218 Priority header (RFC 9651 Dictionary) and raise urgency 3 -> 1.
   let raw = FieldValue::from_static("u=3, i")?;
   let mut priority = Dictionary::from_field_value(&raw)?;
   assert!(matches!(
       priority.get("u"),
       Some(ListMember::Item(item)) if *item.bare_item() == BareItem::Integer(Integer::new(3)?)
   ));
   priority.insert(
       Key::from_static("u")?,
       Item::new(BareItem::Integer(Integer::new(1)?)).into(),
   );
   assert_eq!(
       priority.to_field_value().expect("non-empty").as_bytes(),
       b"u=1, i"
   );
   ```

   For a runnable capsule forwarding and wire-width preservation example, run `cargo test --locked -p iku_capsule --doc` inside the cloned `iku` repository (see [`iku_capsule/src/lib.rs`](https://github.com/opengensokyonet/iku/blob/main/crates/iku_capsule/src/lib.rs) and [Codecs & TLV](/docs/0.1-alpha/nitori/codecs-and-tlv/#example-2-capsule-wire-width-preservation-iku_capsule)).

### Running repository check suites and local API docs

Inside any cloned repository on `main`:

```sh
git clone https://github.com/opengensokyonet/nitori.git
cd nitori
cargo fetch --locked
scripts/check.sh
cargo doc --workspace --no-deps --open
```

Each repository's `scripts/check.sh` verifies its own check matrix (formatting, Clippy, tests, doctests, and—where applicable—`cargo doc` warnings and `x86_64-unknown-none` `no_std` builds; see [Interoperability & Verification](/docs/0.1-alpha/interop-and-verification/#per-repository-quality-checks) for exact per-repo coverage).

---

## Channel 3: Upcoming `0.1.0-alpha.1` registry umbrellas (not yet on crates.io)

Top-level umbrella crates (`kasen`, `iku`, `kyouko`, `kosuzu`, `mystia`, `sakuya`, `hatate`, `yukari`) and their publishable fine-grained subcrates are targeting `0.1.0-alpha.1` on crates.io in dependency order after this release-verification cycle completes. Until they are published:

- Do **not** add `kasen = "0.1.0-alpha.1"`, `iku = "0.1.0-alpha.1"`, or other unreleased `0.1.0-alpha.1` protocol umbrellas to `Cargo.toml` expecting registry resolution.
- Use Channel 1 (`nitori` / `nitori_snafu` `0.1.0-alpha.2`) for crates.io experiments, or Channel 2 (cloning a repository on Git `main` and using its fine-grained subcrates) for full protocol stacks.
- See [Feature Matrix](/docs/0.1-alpha/crates/feature-matrix/) for the planned umbrella feature flags and [Package Index](/docs/0.1-alpha/crates/package-index/) for the exact separation between Git `main` workspace members, planned crates.io packages, and umbrella re-exported modules.

---

## Runnable entry points by repository

| Goal | Repository | Direct source / runnable entry point | Guide |
| --- | --- | --- | --- |
| Resource-lending calls, codecs, TLV, drivers | [nitori](https://github.com/opengensokyonet/nitori) | [`examples/data-frame-codec`](https://github.com/opengensokyonet/nitori/tree/main/examples/data-frame-codec), [`crates/nitori_io/examples/limited_read`](https://github.com/opengensokyonet/nitori/tree/main/crates/nitori_io/examples/limited_read), [`crates/nitori_driver/tests/walkthrough.rs`](https://github.com/opengensokyonet/nitori/blob/main/crates/nitori_driver/tests/walkthrough.rs) | [Nitori Foundations](/docs/0.1-alpha/nitori/) |
| TLS 1.3 handshakes and authenticated streams | [kasen](https://github.com/opengensokyonet/kasen) | [`crates/kasen_record/tests/records/endpoints.rs`](https://github.com/opengensokyonet/kasen/blob/main/crates/kasen_record/tests/records/endpoints.rs), [`crates/kasen_record/tests/records/interop.rs`](https://github.com/opengensokyonet/kasen/blob/main/crates/kasen_record/tests/records/interop.rs) | [Protocol Guides](/docs/0.1-alpha/guides/) |
| QUIC v1/v2 endpoints, streams, and extensions | [sakuya](https://github.com/opengensokyonet/sakuya) | [`crates/sakuya_interop/src/loopback.rs`](https://github.com/opengensokyonet/sakuya/blob/main/crates/sakuya_interop/src/loopback.rs), [`crates/sakuya_var_int/tests/tlv.rs`](https://github.com/opengensokyonet/sakuya/blob/main/crates/sakuya_var_int/tests/tlv.rs) | [Protocol Guides](/docs/0.1-alpha/guides/) |
| Shared HTTP semantics, structured fields, capsules | [iku](https://github.com/opengensokyonet/iku) | [`crates/iku_capsule/src/lib.rs`](https://github.com/opengensokyonet/iku/blob/main/crates/iku_capsule/src/lib.rs), [`crates/iku_structured_fields/src/lib.rs`](https://github.com/opengensokyonet/iku/blob/main/crates/iku_structured_fields/src/lib.rs) | [Protocol Guides](/docs/0.1-alpha/guides/) |
| HTTP/1.0 and HTTP/1.1 connections | [kyouko](https://github.com/opengensokyonet/kyouko) | [`crates/kyouko_connection/tests/exchanges.rs`](https://github.com/opengensokyonet/kyouko/blob/main/crates/kyouko_connection/tests/exchanges.rs), [`crates/kyouko_connection/tests/https.rs`](https://github.com/opengensokyonet/kyouko/blob/main/crates/kyouko_connection/tests/https.rs) | [Protocol Guides](/docs/0.1-alpha/guides/) |
| HTTP/2 connections, HPACK, Extended CONNECT | [kosuzu](https://github.com/opengensokyonet/kosuzu) | [`crates/kosuzu_connection/tests/https2/exchange.rs`](https://github.com/opengensokyonet/kosuzu/blob/main/crates/kosuzu_connection/tests/https2/exchange.rs) | [Protocol Guides](/docs/0.1-alpha/guides/) |
| HTTP/3, QPACK, and WebTransport | [hatate](https://github.com/opengensokyonet/hatate) | [`crates/hatate_quic_sakuya/examples/browser_interop/`](https://github.com/opengensokyonet/hatate/tree/main/crates/hatate_quic_sakuya/examples/browser_interop), [`verification/h3-interop/`](https://github.com/opengensokyonet/hatate/tree/main/verification/h3-interop) | [Protocol Guides](/docs/0.1-alpha/guides/) |
| NAT traversal and hole punching over Multipath QUIC | [yukari](https://github.com/opengensokyonet/yukari) | [`crates/yukari_memory_network/tests/hole_punching/lifecycle.rs`](https://github.com/opengensokyonet/yukari/blob/main/crates/yukari_memory_network/tests/hole_punching/lifecycle.rs), [`crates/yukari_udp_network/src/field.rs`](https://github.com/opengensokyonet/yukari/blob/main/crates/yukari_udp_network/src/field.rs) | [Protocol Guides](/docs/0.1-alpha/guides/) |
| Media over QUIC Transport (`draft-23`) | [mystia](https://github.com/opengensokyonet/mystia) | [`crates/mystia_session/tests/session.rs`](https://github.com/opengensokyonet/mystia/blob/main/crates/mystia_session/tests/session.rs), [`crates/mystia_transport_memory/src/lib.rs`](https://github.com/opengensokyonet/mystia/blob/main/crates/mystia_transport_memory/src/lib.rs) | [Protocol Guides](/docs/0.1-alpha/guides/) |
