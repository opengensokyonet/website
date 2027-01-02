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

The Open Gensokyo Network stack is organized into nine Rust workspaces and a separate error-handling dependency. Each layer defines explicit trait boundaries so applications can adopt individual codecs, transport components, or the full stack without pulling in unrelated runtimes, OS bindings, or cryptographic backends.

## 1. Compile-time Cargo dependency graph

Each protocol selects the `nitori_*` crates it needs and uses `nitori_snafu` for errors. The diagram shows the core dependencies with the in-memory MOQT transport.

![Compile-time Cargo dependency graph of the Open Gensokyo Network stack](/diagrams/cargo-dependencies.svg)

*Figure 1 — Compile-time `Cargo.toml` dependencies for the protocol cores and in-memory MOQT transport.*

- **HTTP over byte streams** — `kyouko_connection` and `kosuzu_connection` consume duplex `nitori_io` streams. The application supplies plaintext TCP, a `kasen_record` TLS stream or an in-memory pipe.
- **HTTP semantics** — Within Iku, only `iku_capsule` and `iku_web_transport` depend on `sakuya_var_int`. The URI, semantics, structured field, pseudo-header and field coding crates have no QUIC dependency.
- **QUIC and TLS** — `sakuya_connection_handshake` uses `kasen_handshake` for TLS 1.3 negotiation and key derivation. QUIC supplies its own framing.
- **HTTP/3** — Hatate’s ten portable libraries handle QPACK, wire formats and connection state. Only `hatate_quic_sakuya` binds them to the Sakuya QUIC implementation.
- **NAT traversal** — `yukari_connection` depends on Sakuya’s connection and multipath crates. `yukari_address_discovery` uses `sakuya_connection_address_discovery` to feed observations into `SharedAddressTable` for `yukari_hole_punching`.
- **MOQT** — `mystia_session` uses `mystia_wire` and `mystia_transport`. The optional network adapters bring in QUIC or WebTransport dependencies separately.

---

## 2. Runtime composition

![HTTP, NAT traversal and MOQT transport choices](/diagrams/runtime-composition.svg)

- **HTTP/1.1 and HTTP/2** run over duplex `nitori_io` streams. Add `kasen_record` for TLS.
- **HTTP/3 and WebTransport** use `hatate_quic_sakuya` over an established QUIC layer.
- **NAT traversal** adds Multipath QUIC, Yukari and QUIC Address Discovery (QAD) tasks to a forwarded connection.
- **Media over QUIC** has three implementations of `mystia_transport::Transport`. `mystia_transport_memory` pairs local endpoints. The `transport-sakuya` feature adds `mystia_transport_sakuya` and its QUIC dependencies. The `transport-hatate` feature adds `mystia_transport_hatate` and its HTTP/3 and WebTransport dependencies. Both network adapters require `std`.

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

Nitori provides four groups of building blocks.

1. `nitori_call` lends a resource for a single poll.
2. `nitori_io`, `nitori_codec` and `nitori_tlv` preserve framing, lengths and metadata across partial operations.
3. `nitori_driver` schedules typed state trees. HTTP/2, HTTP/3 and MOQT use `DriverHost` to manage driver ownership and defer notifications until state borrows end.
4. Buffers, clocks, synchronization, task spawning and cryptographic capabilities are independent modules.

See the **[Nitori Foundations](/docs/0.1-alpha/nitori/)** section for dedicated guides and runnable examples across each Nitori mechanism.

### Separation of `no_std` protocol cores and host adapters

Protocol wire formats, parsers, and state machines target `no_std` (with `alloc`, or `core` alone for crates such as `nitori_clock`, `nitori_hetero`, `nitori_iter`, `nitori_runtime` with `default-features = false`, and `nitori_id` with target atomics). OS sockets (`sakuya_udp_tokio`, `sakuya_udp_macos`, `sakuya_udp_windows`), Tokio timers and task spawning (`nitori_clock_tokio`, `nitori_runtime_tokio`), platform certificate stores (`kasen_platform_verifier`), and cryptographic backends (`nitori_crypto_ring`, `nitori_crypto_aws_lc`) live in separate `std` adapter crates.

Because declaring `#![no_std]` in one crate does not guarantee that its entire dependency graph builds on a bare-metal target, see [Platform & `no_std` Support](/docs/0.1-alpha/crates/platform-and-no-std/) for the exact per-repository checks.

---

## 4. Umbrella crates vs. fine-grained subcrates

The nine Rust workspaces publish [106 library packages](/docs/0.1-alpha/crates/package-index/) on crates.io. Use individual packages for `sakuya`, `hatate` and `yukari`. The other six workspaces also publish [umbrella crates](/docs/0.1-alpha/crates/feature-matrix/).

- `0.1.0-alpha.3` covers `nitori` (22 packages).
- `0.1.0-alpha.2` covers `kasen` (4), `sakuya` (40), `iku` (10), `kyouko` (3), `kosuzu` (4) and `mystia` (7).
- `0.1.0-alpha.1` covers `hatate` (11) and `yukari` (5).

The count excludes test tools, examples, benchmarks, fixtures and the separate `nitori_snafu` dependency.

The `nitori` default is `["std"]`. Choose modules individually or enable the `core` bundle. For example, `features = ["io", "codec"]` selects two modules with standard library support.

Choose a direct dependency for a single codec such as `iku_uri` or `sakuya_var_int`, for a package-specific feature, or when a macro expansion uses a crate name such as `nitori_call`. See the [Feature Matrix](/docs/0.1-alpha/crates/feature-matrix/) for all umbrella defaults.
