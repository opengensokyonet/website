---
title: Architecture & Crate Granularity
linkTitle: Architecture
weight: 20
toc: true
aliases:
  - /docs/architecture/
params:
  docsCrates:
    - nitori
    - nitori_snafu
    - kasen
    - iku
    - kyouko
    - kosuzu
    - sakuya
    - hatate
    - yukari
    - mystia
---

The Open Gensokyo Network stack is organized into ten independent repositories and fine-grained Rust crates. Each layer defines explicit trait boundaries so applications can adopt individual codecs, transport components, or the full stack without pulling in unrelated runtimes, OS bindings, or cryptographic backends.

## 1. Compile-time Cargo dependency graph

The first diagram shows only real compile-time `Cargo.toml` dependencies. Every layer above `nitori` also depends on the specific `nitori_*` subcrates it needs and on `nitori_snafu`.

![Compile-time Cargo dependency graph of the Open Gensokyo Network stack](/diagrams/cargo-dependencies.svg)

*Figure 1 — Compile-time `Cargo.toml` dependencies across all ten repositories (solid arrows only).*

Summary of compile-time edges:
- `kyouko`, `kosuzu`, and `hatate` depend on `iku`; `hatate_quic_sakuya` also depends on `sakuya`.
- Only `iku_capsule` and `iku_web_transport` depend on `sakuya_var_int`.
- `yukari` (`yukari_connection`, `yukari_address_discovery`) depends on `sakuya`; `sakuya` depends on `kasen_handshake` (not `kasen_record`).
- `mystia_session` depends on `mystia_wire` and `mystia_transport` (`mystia_transport_memory` implements `mystia_transport`), with no dependency on `kasen`, `iku`, `sakuya`, `hatate`, or `yukari`.
- Every protocol repository depends on the specific `nitori_*` subcrates it needs, and `nitori` builds on `nitori_snafu` / `nitori_snafu_derive`.

Key compile-time boundaries:

- **`kyouko` and `kosuzu` do not depend on `kasen`:** HTTP/1.1 (`kyouko_connection`) and HTTP/2 (`kosuzu_connection`) depend only on `iku` and `nitori_*`. They run over any duplex `nitori_io` byte stream—plaintext TCP, `kasen_record` TLS 1.3, or an in-memory pipe.
- **`iku` stays minimal:** Only `iku_capsule` and `iku_web_transport` depend on `sakuya_var_int`; the core HTTP semantics, URI, structured fields, pseudo-header, and field-coding crates have no QUIC dependency.
- **`sakuya` depends on `kasen_handshake`, not `kasen_record`:** QUIC-TLS (RFC 9001) reuses TLS 1.3 handshake messages, verification, and key derivation without pulling in TLS record framing.
- **`hatate` stays QUIC-neutral in its core:** `hatate_wire*`, `hatate_qpack`, and `hatate_connection*` are `no_std` and depend on `iku`, `nitori_*`, and `sakuya_var_int`. Only `hatate_quic_sakuya` binds `hatate` to `sakuya`'s established QUIC layer.
- **`yukari` extends `sakuya` Multipath QUIC:** `yukari_connection` depends on `sakuya`'s connection and multipath crates (not on `sakuya_connection_address_discovery` or HTTP). External address observation is isolated in `yukari_address_discovery`, which depends on `sakuya_connection_address_discovery` and `yukari_address` and feeds observations into `SharedAddressTable` for `yukari_hole_punching` to consume alongside `yukari_connection`.
- **`mystia` is decoupled from HTTP, QUIC, and `yukari`:** `mystia_session` depends only on `mystia_wire`, `mystia_transport`, `nitori_*`, and `nitori_snafu`. `mystia_transport_memory` implements `mystia_transport` for deterministic in-memory execution.

---

## 2. Runtime composition (available today vs. planned adapters)

Compile-time crate dependencies do not show how transports and application layers connect at runtime over trait boundaries. The second diagram separates **runtime compositions that exist and run today** from **planned transport adapters** that are not yet included.

![Runtime composition diagram separating available pipelines from planned MOQT transport adapters](/diagrams/runtime-composition.svg)

*Figure 2 — Runtime compositions available today (solid) versus planned MOQT transport adapters (dashed).*

Runtime pipelines shown above:
- **Available today:**
  1. `TCP / memory` → `nitori_io` → `kasen_record` (optional) → `kyouko` (HTTP/1.1) or `kosuzu` (HTTP/2).
  2. `UDP / memory` → `sakuya + kasen_handshake` → `hatate` (`hatate_quic_sakuya`) → HTTP/3 & WebTransport.
  3. `UDP / memory` → `sakuya + Multipath + yukari + QAD tasks` → direct path with retained forwarder fallback.
  4. `mystia_transport_memory` → `mystia_session` → MOQT tracks, subgroups & datagrams.
- **Planned adapters (not yet included):** `sakuya` (Raw QUIC) and `hatate` (WebTransport) implementations of `mystia_transport`.

### Requirements for NAT traversal (`yukari`)

`yukari` plugs into `sakuya`'s Multipath QUIC stack rather than automatically upgrading arbitrary QUIC connections. Establishing direct peer paths with fallback requires:

1. Statically composing both `sakuya_connection_multipath` and `yukari_connection::Part` into the QUIC connection type.
2. Configuring path budgets and Yukari extension transport parameters on the connection.
3. Negotiating Multipath and Yukari capabilities with a supporting peer.
4. Establishing an initial forwarded path between the peers.
5. Running the external tasks for QUIC Address Discovery (`QadAddressSource`), candidate publishing, path probing, and hole-punching orchestration alongside the connection driver.
6. Maintaining local-endpoint-to-external-address mappings (`SharedAddressTable`).
7. Retaining the initial forwarder path so traffic continues over it if the direct path fails or times out.

---

## 3. Nitori's four architectural pillars

Every protocol repository builds on `nitori`. Rather than treating `nitori` as only an async-borrowing helper, its crates address four distinct system-programming problems:

| Pillar | Core crates | Question it answers |
| --- | --- | --- |
| **1. Operations & resource lending** | `nitori_call`, `nitori_call_macros` | Who owns a resource, when is a view lent for one poll, and how are borrow and `Send` boundaries checked at compile time? |
| **2. Data, I/O & staged codecs** | `nitori_io`, `nitori_codec`, `nitori_tlv` | How do async parsers read and write structured wire formats over bytes or items while preserving boundaries, metadata, encoding width, and cancellation safety? |
| **3. State trees & scheduling** | `nitori_driver`, `nitori_driver_macros`, `nitori_driver_timer` | How do concurrent protocol loops and modular extension crates share one connection state tree and coordinate structural edits, priorities, and timers without re-entrancy hazards? |
| **4. Storage & host capabilities** | `nitori_buffer`, `nitori_bytes`, `nitori_crypto`, `nitori_clock`, `nitori_runtime`, `nitori_sync`, `nitori_hetero`, `nitori_id`, `nitori_iter` | Where are received bytes stored and bounded, how are clocks, tasks, locks, and crypto backends injected, and how are parts composed statically? |

See the **[Nitori Foundations](/docs/0.1-alpha/nitori/)** section for full contracts and runnable examples across all four pillars (organized into nine bottom-up topics).

### Separation of `no_std` protocol cores and host adapters

Protocol wire formats, parsers, and state machines target `no_std` (with `alloc`, or `core` alone for crates such as `nitori_clock`, `nitori_hetero`, `nitori_iter`, `nitori_runtime` with `default-features = false`, and `nitori_id` with target atomics). OS sockets (`sakuya_udp_tokio`, `sakuya_udp_macos`, `sakuya_udp_windows`), Tokio timers and task spawning (`nitori_clock_tokio`, `nitori_runtime_tokio`), platform certificate stores (`kasen_platform_verifier`), and cryptographic backends (`nitori_crypto_ring`, `nitori_crypto_aws_lc`) live in separate `std` adapter crates.

Because declaring `#![no_std]` in one crate does not guarantee that its entire dependency graph builds on a bare-metal target, see [Platform & `no_std` Support](/docs/0.1-alpha/crates/platform-and-no-std/) for the exact per-repository CI verification table.

---

## 4. Umbrella crates vs. fine-grained subcrates

Each of the nine protocol repositories pairs fine-grained subcrates (`<repo>_*`) with a top-level umbrella crate (`<repo>`). Umbrella defaults differ intentionally by layer:

- **Empty defaults (`default = []`):**
  - **`nitori`** (`0.1.0-alpha.2`, published on crates.io) enables zero modules by default so consumers pull only the primitives or bundles they explicitly select (`features = ["io", "codec"]`, `core`, `tokio`, `aws-lc`, `ring`, `full`).
  - **`sakuya`**, **`hatate`**, and **`yukari`** define empty defaults (`default = []`) in their planned umbrella contract (umbrella manifests are not yet landed on `main`; see [Feature Matrix](/docs/0.1-alpha/crates/feature-matrix/)).
- **Core protocol modules enabled by default (`0.1.0-alpha.1` pre-release):**
  - **`kasen`**: `std`, `handshake`, `record` (`platform-verifier` is opt-in).
  - **`iku`**: `uri`, `semantics`, `pseudo-headers`, `field-coding`, `structured-fields` (`extended-connect`, `capsule`, `web-transport` are opt-in).
  - **`kyouko`**: `wire`, `connection`.
  - **`kosuzu`**: `wire`, `hpack`, `connection` (`std` is opt-in).
  - **`mystia`**: `wire`, `transport`, `session` (`std` and `transport-memory` are opt-in).

See the complete **[Feature Matrix](/docs/0.1-alpha/crates/feature-matrix/)** for every umbrella feature and bundle.

### When to choose each form

| Use case | Recommended dependency | Rationale |
| --- | --- | --- |
| Exploring a layer or using several modules from one repository | Top-level umbrella crate with explicit features | Single `Cargo.toml` entry and aligned module versions without unused adapters. |
| Library crates minimizing compile time and dependency surface | Direct fine-grained subcrate (e.g., `iku_uri`, `sakuya_var_int`, `kyouko_wire`) | Pulls only the exact subcrate and its direct dependencies. |
| Enabling subcrate-specific Cargo features (e.g., `sakuya_stream_sets/reset_stream_at`, `sakuya_connection_datagram/qlog`) | Direct fine-grained subcrate | Umbrella re-exports do not mirror every internal feature toggle. |
| Authoring proc-macro expansions that reference a subcrate by name (e.g., `#[nitori_call::call]`, `nitori_driver::composition!`, `sakuya_connection::composition!`) | Direct fine-grained subcrate | Ensures macro-generated crate paths resolve cleanly in consumer crates. |
