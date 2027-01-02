---
title: Umbrella Feature Matrix
linkTitle: Feature Matrix
weight: 20
toc: true
aliases:
  - /docs/crates/feature-matrix/
params:
  docsCrates:
    - nitori
    - kasen
    - iku
    - kyouko
    - kosuzu
    - mystia
    - sakuya
    - hatate
    - yukari
---

The six published umbrella crates expose modules through Cargo features. For `sakuya`, `hatate` and `yukari`, select [individual packages](/docs/0.1-alpha/crates/package-index/) directly.

## Default features

- **`nitori`** (`0.1.0-alpha.3`) defaults to `["std"]`.
- **`kasen`** (`0.1.0-alpha.2`) defaults to `["std", "handshake", "record"]`.
- **`iku`** (`0.1.0-alpha.2`) defaults to `["uri", "semantics", "pseudo-headers", "field-coding", "structured-fields"]`.
- **`kyouko`** (`0.1.0-alpha.2`) defaults to `["wire", "connection"]`.
- **`kosuzu`** (`0.1.0-alpha.2`) defaults to `["std", "wire", "hpack", "connection"]`.
- **`mystia`** (`0.1.0-alpha.2`) defaults to `["std", "wire", "transport", "session"]`.

## Nitori

`std` forwards standard library support to selected modules that provide it. Enabling `std` alone leaves the module list empty. For example, to use I/O and codecs on a target with `alloc` but no standard library, add the following dependency.

```toml
[dependencies]
nitori = { version = "0.1.0-alpha.3", default-features = false, features = ["io", "codec"] }
```

- **Individual `no_std` module features** (re-exported as `nitori::<name>`): `buffer`, `bytes`, `call`, `clock`, `codec`, `crypto`, `driver`, `driver_timer`, `hetero`, `id`, `io`, `iter`, `runtime`, `sync`, `tlv`.
- **Bundle and host features:**
  - `core`: enables all 15 `no_std` modules above.
  - `std`: enables `std` support on whichever selected modules support it (`call`, `codec`, `driver`, `driver_timer`, `io`, `runtime`, `sync`); adds no modules on its own.
  - `tokio`: enables `std`, `clock`, `runtime`, `clock_tokio`, and `runtime_tokio`.
  - `aws-lc`: enables `std`, `crypto`, and `crypto_aws_lc` (requires C compiler and CMake).
  - `ring`: enables `std`, `crypto`, and `crypto_ring`.
  - `full`: enables `core`, `tokio`, `aws-lc`, and `ring`.

## Kasen

`record` enables `handshake`. The `std` feature forwards to the handshake crate when selected. Add `platform-verifier` for system certificate verification. It enables both `std` and `handshake`. Early data is a runtime setting and defaults to off.

## Iku

`semantics` includes `uri`. Both `pseudo-headers` and `structured-fields` include `semantics`. The `field-coding` feature supplies integer and Huffman coding.

- `semantics-extended-connect` adds Extended CONNECT semantics. `pseudo-headers-extended-connect` includes those semantics and `pseudo-headers`. Use `extended-connect` for both.
- `capsule` includes `structured-fields`. `web-transport` includes `capsule`.
- `full` selects all modules.

## Kyouko and Kosuzu

In `kyouko`, `connection` enables `wire`. HTTP/1.0 requires explicit server configuration.

In `kosuzu`, `connection` enables `wire` and `hpack`. The default `std` feature forwards to `kosuzu_connection` when selected. For HTTP/2 without `std`, disable defaults and enable `connection`.

## Mystia

`session` enables `wire` and `transport`. The default `std` feature forwards to selected modules, including the memory transport. Each adapter enables `transport`.

- `transport-memory` exposes `mystia::transport_memory` for deterministic simulations.
- `transport-sakuya` enables `std` and exposes `mystia::transport_sakuya` for raw QUIC.
- `transport-hatate` enables `std` and exposes `mystia::transport_hatate` for WebTransport.

See [Media over QUIC](/docs/0.1-alpha/guides/media-over-quic/) for the negotiation and driver requirements of each adapter.
