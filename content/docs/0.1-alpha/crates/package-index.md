---
title: Package Index
linkTitle: Package Index
weight: 10
toc: true
aliases:
  - /docs/crates/package-index/
params:
  docsCrates:
    - nitori
    - nitori_snafu
    - nitori_snafu_derive
    - sakuya_var_int
    - kasen
    - iku
    - kyouko
    - kosuzu
    - mystia
    - sakuya
    - hatate
    - yukari
---

Complete inventory of every package across all ten Open Gensokyo Network repositories. Counts explicitly separate three distinct numbers that do not need to match: **workspace members on Git `main`**, **planned crates.io packages**, and **umbrella re-exported modules**.

## Repository summary

| Repository | Workspace members (Git `main`) | Planned crates.io packages | Umbrella re-exported modules | Current crates.io status |
| --- | --- | --- | --- | --- |
| **`snafu`** | 2 | 2 | — *(standalone error crate)* | Published (`nitori_snafu` `0.1.0-alpha.2`, `nitori_snafu_derive` `0.1.0-alpha.1`) |
| **`nitori`** | 27 *(22 packages + 5 test/bench/example members)* | 22 *(umbrella + 21 subcrates)* | 19 *(excludes 2 proc-macro crates)* | Published (`0.1.0-alpha.2`) |
| **`kasen`** | 3 *(release branch adds `kasen` → 4)* | 4 *(umbrella + 3 subcrates)* | 3 | Not yet published (targeting `0.1.0-alpha.1`) |
| **`sakuya`** | 45 *(incl. nested `client`/`server` test crates; `publish = false` on `main`)* | 41 *(planned umbrella + 40 subcrates; 5 internal crates stay unpublished)* | 37 *(planned)* | Not yet published (targeting `0.1.0-alpha.1`) |
| **`iku`** | 9 *(release branch adds `iku` → 10)* | 10 *(umbrella + 9 subcrates)* | 9 | Not yet published (targeting `0.1.0-alpha.1`) |
| **`kyouko`** | 2 *(release branch adds `kyouko` → 3)* | 3 *(umbrella + 2 subcrates)* | 2 | Not yet published (targeting `0.1.0-alpha.1`) |
| **`kosuzu`** | 3 *(release branch adds `kosuzu` → 4)* | 4 *(umbrella + 3 subcrates)* | 3 | Not yet published (targeting `0.1.0-alpha.1`) |
| **`hatate`** | 11 *(`publish = false` on `main`)* | 12 *(planned umbrella + 11 subcrates)* | 11 *(planned)* | Not yet published (targeting `0.1.0-alpha.1`) |
| **`yukari`** | 8 *(`publish = false` on `main`)* | 6 *(planned umbrella + 5 core subcrates; 3 test/field crates stay unpublished)* | 5 *(planned)* | Not yet published (targeting `0.1.0-alpha.1`) |
| **`mystia`** | 4 *(release branch adds `mystia` → 5)* | 5 *(umbrella + 4 subcrates)* | 4 | Not yet published (targeting `0.1.0-alpha.1`) |

---

## 1. Error handling (`snafu`)

- **Repository:** [opengensokyonet/snafu](https://github.com/opengensokyonet/snafu)
- **Count:** Two published packages (`nitori_snafu` `0.1.0-alpha.2`, `nitori_snafu_derive` `0.1.0-alpha.1` on crates.io).

| Package | Path | Version / status | Role |
| --- | --- | --- | --- |
| `nitori_snafu` (`[lib] name = "snafu"`) | `.` | `0.1.0-alpha.2` (crates.io) | SNAFU `0.9.2` fork adding conditional `Debug`/`Display`/`Error` bounds (pending upstream PR #565). |
| `nitori_snafu_derive` | `snafu-derive` | `0.1.0-alpha.1` (crates.io) | Procedural macro crate backing `nitori_snafu`. |

---

## 2. Foundations (`nitori`)

- **Repository:** [opengensokyonet/nitori](https://github.com/opengensokyonet/nitori)
- **Count:** Twenty-one subcrates plus the `nitori` umbrella crate (22 packages total; all published at `0.1.0-alpha.2` on crates.io).

| Package | Path | Role |
| --- | --- | --- |
| `nitori` *(umbrella)* | `crates/nitori` | Feature-gated re-export umbrella (`default = []`). |
| `nitori_call` | `crates/nitori_call` | Resource-lending async operations (`Call`, `LentCall`, `ReceiverAccess`, `Drive`). |
| `nitori_call_macros` | `crates/nitori_call_macros` | Proc macros (`#[call]`, `#[capability]`, `#[derive(MapIo)]`). |
| `nitori_driver` | `crates/nitori_driver` | Single-owner typed state tree, `part!`/`composition!`, `OuterWake`, `EndedNodes`. |
| `nitori_driver_macros` | `crates/nitori_driver_macros` | Proc macros (`#[derive(Numbered)]`, `#[export_needs]`, `part!`, `composition!`). |
| `nitori_driver_timer` | `crates/nitori_driver_timer` | `TimerTable` component and `Part<Q>` for scheduling component wakeups. |
| `nitori_hetero` | `crates/nitori_hetero` | Canonical segmented heterogeneous lists (`List!`) and sums (`Sum!`). |
| `nitori_iter` | `crates/nitori_iter` | Lending iterators (`LendNext`) and `FromIter` adapters. |
| `nitori_io` | `crates/nitori_io` | Byte and discrete-item I/O capabilities, operations, and adapters (`ReadLimit`, `MappedOptions`). |
| `nitori_codec` | `crates/nitori_codec` | `DecodeOn`/`EncodeOn`, staged `KeepsIo`/`MapIo`, `BoundedPayload`, `Whole`/`PoisonState`, streaming payloads. |
| `nitori_tlv` | `crates/nitori_tlv` | Protocol-independent TLV envelopes, width-preserving `TypeField`, compile-time disjoint type registries. |
| `nitori_bytes` | `crates/nitori_bytes` | Independent read cursors, joining, and prefix splitting over byte sequences. |
| `nitori_buffer` | `crates/nitori_buffer` | Bounded FIFO record queues, paged out-of-order reassembly, reclaimable receive blocks, `ByteQuota`. |
| `nitori_sync` | `crates/nitori_sync` | Host-selected `SharedState` and `Synchronization` (`RefCellSynchronization`, `MutexSynchronization`). |
| `nitori_id` | `crates/nitori_id` | Process-local, never-reused identifiers. |
| `nitori_clock` | `crates/nitori_clock` | `MonotonicClock` trait and async sleep abstraction. |
| `nitori_clock_tokio` | `crates/nitori_clock_tokio` | Tokio implementation of `nitori_clock`. |
| `nitori_runtime` | `crates/nitori_runtime` | `Spawn`, `SpawnBlocking`, `TaskHandle`, `Runtime`, and `std` `TaskTracker`. |
| `nitori_runtime_tokio` | `crates/nitori_runtime_tokio` | Tokio implementation of `nitori_runtime` and `nitori_clock`. |
| `nitori_crypto` | `crates/nitori_crypto` | Cryptographic capability traits, algorithm identifiers, and `Issuer`/`Supported<C, A>`. |
| `nitori_crypto_ring` | `crates/nitori_crypto_ring` | `nitori_crypto` backend using `ring`. |
| `nitori_crypto_aws_lc` | `crates/nitori_crypto_aws_lc` | `nitori_crypto` backend using `aws-lc-rs` (adds P-521, ML-KEM; requires C compiler + CMake). |

---

## 3. TLS 1.3 (`kasen`)

- **Repository:** [opengensokyonet/kasen](https://github.com/opengensokyonet/kasen)
- **Counts:** 3 workspace members on Git `main` (`version = "0.0.0"`, `publish = false`); 4 planned crates.io packages (3 subcrates + `kasen` umbrella re-exporting 3 modules, targeting `0.1.0-alpha.1`).

| Package | Path | Role |
| --- | --- | --- |
| `kasen` *(umbrella)* | `crates/kasen` | TLS 1.3 umbrella (`default = ["std", "handshake", "record"]`). |
| `kasen_handshake` | `crates/kasen_handshake` | TLS 1.3 handshake state machine, key schedule, and verification traits for QUIC and record streams. |
| `kasen_record` | `crates/kasen_record` | Authenticated TLS 1.3 record streams over `nitori_io`. |
| `kasen_platform_verifier` | `crates/kasen_platform_verifier` | OS-native X.509 certificate verification (`std`, Linux/macOS/Windows). |

---

## 4. QUIC transport (`sakuya`)

- **Repository:** [opengensokyonet/sakuya](https://github.com/opengensokyonet/sakuya)
- **Counts:** 45 workspace members on Git `main` ([`sakuya/Cargo.toml:2–48`](https://github.com/opengensokyonet/sakuya/blob/main/Cargo.toml#L2-L48), currently `version = "0.0.0"`, `publish = false` across `[workspace.package]`), including nested `crates/sakuya_v1_test_compositions/client` (`sakuya_v1_test_client`) and `crates/sakuya_v1_test_compositions/server` (`sakuya_v1_test_server`). Planned crates.io rollout targets **41** packages (40 subcrates + planned `sakuya` umbrella re-exporting **37** modules; `sakuya_udp_macos`, `sakuya_udp_windows`, and `sakuya_connection_id_strategy_checks` publish as standalone subcrates), while 5 internal test/interop crates remain `publish = false`.

| Group | Packages (under `crates/`) | Role |
| --- | --- | --- |
| **Wire formats** | `sakuya_var_int`, `sakuya_wire`, `sakuya_wire_v1`, `sakuya_wire_v2`, `sakuya_wire_version_negotiation`, `sakuya_wire_datagram`, `sakuya_wire_reset_stream_at`, `sakuya_wire_grease_quic_bit`, `sakuya_wire_multipath`, `sakuya_wire_address_discovery` | QUIC VarInts, v1/v2 headers and frames, Compatible Version Negotiation (RFC 9368), DATAGRAM (RFC 9221), `RESET_STREAM_AT`, QUIC Bit greasing (RFC 9287), Multipath (RFC 10069), and Address Discovery wire types. |
| **Packet protection** | `sakuya_packet_protection_v1`, `sakuya_packet_protection_v2`, `sakuya_packet_protection_multipath` | AEAD and header protection for QUIC v1, v2 (RFC 9369), and Multipath (RFC 10069 §2.4). |
| **Recovery & streams** | `sakuya_recovery_v1`, `sakuya_stream_v1`, `sakuya_receive_buffer_paged`, `sakuya_stream_receive_buffer_fragmented`, `sakuya_stream_sets`, `sakuya_stream_reset_stream_at` | Loss detection, NewReno/CUBIC/BBRv3 congestion control, DPLPMTUD, stream send/receive components, paged and fragmented receive buffers, stream sets, reliable reset. |
| **Connection & extensions** | `sakuya_connection`, `sakuya_connection_handshake`, `sakuya_connection_migration`, `sakuya_connection_keep_alive`, `sakuya_connection_defaults`, `sakuya_connection_version_negotiation`, `sakuya_connection_v2`, `sakuya_connection_datagram`, `sakuya_connection_reset_stream_at`, `sakuya_connection_grease_quic_bit`, `sakuya_connection_multipath`, `sakuya_connection_address_discovery` | `nitori_driver` connection state tree, `kasen` handshake integration, preferred-address migration, keep-alive PINGs, host-choices defaults, and modular extension `Part` crates. |
| **Endpoints, links & OS UDP** | `sakuya_link`, `sakuya_datagram_routing_v1`, `sakuya_endpoint_v1`, `sakuya_udp_tokio`, `sakuya_udp_macos`, `sakuya_udp_windows`, `sakuya_sync_std` | Link abstractions, CID routing/claims, Retry/token endpoints, Tokio UDP drivers, macOS/Windows network/MTU bindings, `std` synchronization wrappers. |
| **Diagnostics, interop & test helpers** | `sakuya_qlog_v1`, `sakuya_connection_id_strategy_checks`, and 5 internal `publish = false` crates: `sakuya_interop`, `sakuya_test_support`, `sakuya_v1_test_compositions`, `sakuya_v1_test_client` (`crates/sakuya_v1_test_compositions/client`), `sakuya_v1_test_server` (`crates/sakuya_v1_test_compositions/server`) | JSON-SEQ qlog writer, CID strategy contract checks (`[dev-dependencies]`), `hq-interop` client/server + loopback tests, and internal in-memory test harnesses/compositions. |

---

## 5. HTTP stack & WebTransport (`iku`, `kyouko`, `kosuzu`, `hatate`)

### `iku` — Shared HTTP semantics
- **Repository:** [opengensokyonet/iku](https://github.com/opengensokyonet/iku)
- **Counts:** 9 workspace members on Git `main` (`publish = false`); 10 planned crates.io packages (9 subcrates + `iku` umbrella re-exporting 9 modules, targeting `0.1.0-alpha.1`).

| Package | Path | Role |
| --- | --- | --- |
| `iku` *(umbrella)* | `crates/iku` | Shared HTTP umbrella (`default = ["uri", "semantics", "pseudo-headers", "field-coding", "structured-fields"]`). |
| `iku_uri` | `crates/iku_uri` | Checked HTTP target URI components (RFC 3986). |
| `iku_semantics` | `crates/iku_semantics` | Version-independent HTTP semantics value types (RFC 9110). |
| `iku_semantics_extended_connect` | `crates/iku_semantics_extended_connect` | Extended CONNECT request control data for HTTP/2 and HTTP/3. |
| `iku_pseudo_headers` | `crates/iku_pseudo_headers` | Checked pseudo-header collection for HTTP/2 and HTTP/3. |
| `iku_pseudo_headers_extended_connect` | `crates/iku_pseudo_headers_extended_connect` | `:protocol` pseudo-header support for Extended CONNECT. |
| `iku_field_coding` | `crates/iku_field_coding` | Prefixed integers and Huffman coding shared by HPACK and QPACK. |
| `iku_structured_fields` | `crates/iku_structured_fields` | RFC 9651 Structured Field Values parser and serializer. |
| `iku_capsule` | `crates/iku_capsule` | RFC 9297 §3 Capsule Protocol with whole and bounded codecs (`sakuya_var_int`). |
| `iku_web_transport` | `crates/iku_web_transport` | Shared WebTransport capsules and protocol negotiation fields (`sakuya_var_int`). |

### `kyouko` — HTTP/1.0 and HTTP/1.1
- **Repository:** [opengensokyonet/kyouko](https://github.com/opengensokyonet/kyouko)
- **Counts:** 2 workspace members on Git `main` (`publish = false`); 3 planned crates.io packages (2 subcrates + `kyouko` umbrella re-exporting 2 modules, targeting `0.1.0-alpha.1`).

| Package | Path | Role |
| --- | --- | --- |
| `kyouko` *(umbrella)* | `crates/kyouko` | HTTP/1.x umbrella (`default = ["wire", "connection"]`). |
| `kyouko_wire` | `crates/kyouko_wire` | Incremental HTTP/1.x syntax, framing, and chunked coding (`no_std`). |
| `kyouko_connection` | `crates/kyouko_connection` | Duplex HTTP/1.x client and server connection state machines (`no_std`). |

### `kosuzu` — HTTP/2
- **Repository:** [opengensokyonet/kosuzu](https://github.com/opengensokyonet/kosuzu)
- **Counts:** 3 workspace members on Git `main` (`publish = false`); 4 planned crates.io packages (3 subcrates + `kosuzu` umbrella re-exporting 3 modules, targeting `0.1.0-alpha.1`).

| Package | Path | Role |
| --- | --- | --- |
| `kosuzu` *(umbrella)* | `crates/kosuzu` | HTTP/2 umbrella (`default = ["wire", "hpack", "connection"]`). |
| `kosuzu_wire` | `crates/kosuzu_wire` | HTTP/2 frames, settings, and connection preface codecs (`no_std`). |
| `kosuzu_hpack` | `crates/kosuzu_hpack` | RFC 7541 HPACK header compression (`no_std`). |
| `kosuzu_connection` | `crates/kosuzu_connection` | Multiplexed HTTP/2 `nitori_driver` connection, Extended CONNECT, and `h2c` upgrades (`no_std`). |

### `hatate` — HTTP/3, QPACK, and WebTransport
- **Repository:** [opengensokyonet/hatate](https://github.com/opengensokyonet/hatate)
- **Counts:** 11 workspace members on Git `main` (`publish = false`); 12 planned crates.io packages (11 subcrates + planned `hatate` umbrella re-exporting 11 modules, targeting `0.1.0-alpha.1`).

| Package | Path | Role |
| --- | --- | --- |
| `hatate_qpack` | `crates/hatate_qpack` | RFC 9204 QPACK field-line coding and dynamic table (`no_std`). |
| `hatate_wire` | `crates/hatate_wire` | Composable HTTP/3 frames, settings, and unidirectional stream types (`no_std`). |
| `hatate_wire_qpack` | `crates/hatate_wire_qpack` | QPACK settings, stream types, and error codes (`no_std`). |
| `hatate_wire_datagram` | `crates/hatate_wire_datagram` | RFC 9297 `SETTINGS_H3_DATAGRAM` and datagram framing (`no_std`). |
| `hatate_wire_extended_connect` | `crates/hatate_wire_extended_connect` | RFC 9220 `SETTINGS_ENABLE_CONNECT_PROTOCOL` (`no_std`). |
| `hatate_wire_web_transport` | `crates/hatate_wire_web_transport` | WebTransport over HTTP/3 (`draft-17`) settings, stream headers, and error codes (`no_std`). |
| `hatate_connection` | `crates/hatate_connection` | QUIC-neutral HTTP/3 `nitori_driver` connection and stream handles (`no_std`). |
| `hatate_connection_datagram` | `crates/hatate_connection_datagram` | HTTP Datagrams connection part (`no_std`). |
| `hatate_connection_extended_connect` | `crates/hatate_connection_extended_connect` | Extended CONNECT negotiation and request forms (`no_std`). |
| `hatate_connection_web_transport` | `crates/hatate_connection_web_transport` | WebTransport over HTTP/3 (`draft-17`) connection part and session driver (`no_std`). |
| `hatate_quic_sakuya` | `crates/hatate_quic_sakuya` | Adapter binding `hatate` to an established `sakuya` QUIC connection (`std`). |

---

## 6. NAT traversal (`yukari`)

- **Repository:** [opengensokyonet/yukari](https://github.com/opengensokyonet/yukari)
- **Counts:** 8 workspace members on Git `main` (`publish = false`); 6 planned crates.io packages (5 core subcrates + planned `yukari` umbrella re-exporting 5 modules, targeting `0.1.0-alpha.1`), while 3 test/field crates (`yukari_memory_network`, `yukari_test_support`, `yukari_udp_network`) remain `publish = false`.

| Package | Path | Role |
| --- | --- | --- |
| `yukari_wire` | `crates/yukari_wire` | `v = 0` NAT traversal frames, pairing requests, transport parameters, error codes (`std`). |
| `yukari_address` | `crates/yukari_address` | Three-layer local/external address observation table (`SharedAddressTable`, `std`). |
| `yukari_address_discovery` | `crates/yukari_address_discovery` | External address observations via QUIC Address Discovery (`QadAddressSource`, `std`). |
| `yukari_connection` | `crates/yukari_connection` | Multipath QUIC `nitori_driver` part (`yukari_connection::Part`) and capabilities (`std`). |
| `yukari_hole_punching` | `crates/yukari_hole_punching` | Client and entity candidate-publishing, probing, and orchestration drivers (`std`). |
| `yukari_memory_network` *(test-only)* | `crates/yukari_memory_network` | In-memory NAT and firewall simulator for integration testing. |
| `yukari_test_support` *(test-only)* | `crates/yukari_test_support` | Shared test hosts and base connection compositions. |
| `yukari_udp_network` *(test-only)* | `crates/yukari_udp_network` | Real-UDP field-test binaries (`forwarder`, `qad_provider`, `entity`, `client`) and Linux NAT lab scripts. |

---

## 7. Media over QUIC (`mystia`)

- **Repository:** [opengensokyonet/mystia](https://github.com/opengensokyonet/mystia)
- **Counts:** 4 workspace members on Git `main` (`publish = false`); 5 planned crates.io packages (4 subcrates + `mystia` umbrella re-exporting 4 modules, targeting `0.1.0-alpha.1`).

| Package | Path | Role |
| --- | --- | --- |
| `mystia` *(umbrella)* | `crates/mystia` | MOQT umbrella (`default = ["wire", "transport", "session"]`). |
| `mystia_wire` | `crates/mystia_wire` | MOQT (`draft-ietf-moq-transport-23`) wire format, `VI64`, KVP, control & object messages (`no_std`). |
| `mystia_transport` | `crates/mystia_transport` | Protocol-neutral stream and datagram transport traits (`no_std`). |
| `mystia_transport_memory` | `crates/mystia_transport_memory` | Deterministic in-memory `mystia_transport` implementation (`no_std`). |
| `mystia_session` | `crates/mystia_session` | Endpoint MOQT session driver (`SETUP`, `SUBSCRIBE`, `PUBLISH`, `PUBLISH_NAMESPACE`, subgroups, datagrams; `no_std`). |
