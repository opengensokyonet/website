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

The nine workspaces publish **106 library packages on crates.io**. Six include an umbrella crate. For `sakuya`, `hatate` and `yukari`, add the individual packages directly. The totals exclude unpublished workspace tools and the two error-handling packages below.

## Error handling

All nine workspaces use [`nitori_snafu`](https://crates.io/crates/nitori_snafu) `0.1.0-alpha.2` as `snafu`. Its procedural macro package is [`nitori_snafu_derive`](https://crates.io/crates/nitori_snafu_derive) `0.1.0-alpha.1`. See [Error handling](/docs/0.1-alpha/nitori/errors/).

## Foundations (`nitori`)

[nitori](https://github.com/opengensokyonet/nitori) publishes 22 packages at `0.1.0-alpha.3`.

- [nitori](https://crates.io/crates/nitori) — Feature-gated umbrella. The default `std` feature selects no modules on its own.
- [nitori_buffer](https://crates.io/crates/nitori_buffer) — Bounded FIFO record queues, paged out-of-order reassembly, reclaimable receive blocks, `ByteQuota`.
- [nitori_bytes](https://crates.io/crates/nitori_bytes) — Independent read cursors, joining, and prefix splitting over byte sequences.
- [nitori_call](https://crates.io/crates/nitori_call) — Resource-lending async operations (`Call`, `LentCall`, `ReceiverAccess`, `Drive`).
- [nitori_call_macros](https://crates.io/crates/nitori_call_macros) — Proc macros (`#[call]`, `#[capability]`, `#[derive(MapIo)]`).
- [nitori_clock](https://crates.io/crates/nitori_clock) — `MonotonicClock` trait and async sleep abstraction.
- [nitori_clock_tokio](https://crates.io/crates/nitori_clock_tokio) — Tokio implementation of `nitori_clock`.
- [nitori_codec](https://crates.io/crates/nitori_codec) — `DecodeOn`/`EncodeOn`, staged `KeepsIo`/`MapIo`, `BoundedPayload`, `Whole`/`PoisonState`, streaming payloads.
- [nitori_crypto](https://crates.io/crates/nitori_crypto) — Cryptographic capability traits, algorithm identifiers, and `Issuer`/`Supported<C, A>`.
- [nitori_crypto_aws_lc](https://crates.io/crates/nitori_crypto_aws_lc) — `nitori_crypto` backend using `aws-lc-rs` (adds P-521, ML-KEM; requires C compiler + CMake).
- [nitori_crypto_ring](https://crates.io/crates/nitori_crypto_ring) — `nitori_crypto` backend using `ring`.
- [nitori_driver](https://crates.io/crates/nitori_driver) — Typed state trees, `DriverHost`, lifecycle management and deferred cleanup.
- [nitori_driver_macros](https://crates.io/crates/nitori_driver_macros) — Proc macros (`#[derive(Numbered)]`, `#[export_needs]`, `part!`, `composition!`).
- [nitori_driver_timer](https://crates.io/crates/nitori_driver_timer) — `TimerTable` component and `Part<Q>` for scheduling component wakeups.
- [nitori_hetero](https://crates.io/crates/nitori_hetero) — Canonical segmented heterogeneous lists (`List!`) and sums (`Sum!`).
- [nitori_id](https://crates.io/crates/nitori_id) — Process-local, never-reused identifiers.
- [nitori_io](https://crates.io/crates/nitori_io) — Byte and discrete-item I/O capabilities, operations, and adapters (`ReadLimit`, `MappedOptions`).
- [nitori_iter](https://crates.io/crates/nitori_iter) — Lending iterators (`LendNext`) and `FromIter` adapters.
- [nitori_runtime](https://crates.io/crates/nitori_runtime) — `Spawn`, `SpawnBlocking`, `TaskHandle`, `Runtime`, and `std` `TaskTracker`.
- [nitori_runtime_tokio](https://crates.io/crates/nitori_runtime_tokio) — Tokio implementation of `nitori_runtime` and `nitori_clock`.
- [nitori_sync](https://crates.io/crates/nitori_sync) — Mutable and shared state, deferred work, ownership tokens and intrusive queues.
- [nitori_tlv](https://crates.io/crates/nitori_tlv) — Protocol-independent TLV envelopes, width-preserving `TypeField`, compile-time disjoint type registries.

The 6 unpublished members (`publish = false`) are `nitori-call-bench`, `nitori_driver_allocations`, `nitori_driver_lend_fixture`, `nitori_driver_renamed_fixture`, `nitori_driver_twin_fixture` and `nitori-data-frame-codec-example`.

## TLS 1.3 (`kasen`)

[kasen](https://github.com/opengensokyonet/kasen) publishes 4 packages at `0.1.0-alpha.2`.

- [kasen](https://crates.io/crates/kasen) — TLS 1.3 umbrella (`default = ["std", "handshake", "record"]`).
- [kasen_handshake](https://crates.io/crates/kasen_handshake) — TLS 1.3 handshake state machine, key schedule, and verification traits for QUIC and record streams.
- [kasen_platform_verifier](https://crates.io/crates/kasen_platform_verifier) — OS-native X.509 certificate verification (`std`, Linux/macOS/Windows).
- [kasen_record](https://crates.io/crates/kasen_record) — Authenticated TLS 1.3 record streams over `nitori_io`.

## QUIC transport (`sakuya`)

[sakuya](https://github.com/opengensokyonet/sakuya) publishes 40 packages at `0.1.0-alpha.2`.

### Wire formats

QUIC VarInts, v1/v2 headers and frames, Compatible Version Negotiation (RFC 9368), DATAGRAM (RFC 9221), `RESET_STREAM_AT`, QUIC Bit greasing (RFC 9287), Multipath (RFC 10069), and Address Discovery wire types.

[sakuya_var_int](https://crates.io/crates/sakuya_var_int), [sakuya_wire](https://crates.io/crates/sakuya_wire), [sakuya_wire_v1](https://crates.io/crates/sakuya_wire_v1), [sakuya_wire_v2](https://crates.io/crates/sakuya_wire_v2), [sakuya_wire_version_negotiation](https://crates.io/crates/sakuya_wire_version_negotiation), [sakuya_wire_datagram](https://crates.io/crates/sakuya_wire_datagram), [sakuya_wire_reset_stream_at](https://crates.io/crates/sakuya_wire_reset_stream_at), [sakuya_wire_grease_quic_bit](https://crates.io/crates/sakuya_wire_grease_quic_bit), [sakuya_wire_multipath](https://crates.io/crates/sakuya_wire_multipath), [sakuya_wire_address_discovery](https://crates.io/crates/sakuya_wire_address_discovery).

### Packet protection

AEAD and header protection for QUIC v1, v2 (RFC 9369), and Multipath (RFC 10069 §2.4).

[sakuya_packet_protection_v1](https://crates.io/crates/sakuya_packet_protection_v1), [sakuya_packet_protection_v2](https://crates.io/crates/sakuya_packet_protection_v2), [sakuya_packet_protection_multipath](https://crates.io/crates/sakuya_packet_protection_multipath).

### Recovery & streams

Loss detection, NewReno/CUBIC/BBRv3 congestion control, DPLPMTUD, stream send/receive components, paged and fragmented receive buffers, stream sets, reliable reset.

[sakuya_recovery_v1](https://crates.io/crates/sakuya_recovery_v1), [sakuya_stream_v1](https://crates.io/crates/sakuya_stream_v1), [sakuya_receive_buffer_paged](https://crates.io/crates/sakuya_receive_buffer_paged), [sakuya_stream_receive_buffer_fragmented](https://crates.io/crates/sakuya_stream_receive_buffer_fragmented), [sakuya_stream_sets](https://crates.io/crates/sakuya_stream_sets), [sakuya_stream_reset_stream_at](https://crates.io/crates/sakuya_stream_reset_stream_at).

### Connection & extensions

`nitori_driver` connection state tree, `kasen` handshake integration, preferred-address migration, keep-alive PINGs, host-choices defaults, and modular extension `Part` crates.

[sakuya_connection](https://crates.io/crates/sakuya_connection), [sakuya_connection_handshake](https://crates.io/crates/sakuya_connection_handshake), [sakuya_connection_migration](https://crates.io/crates/sakuya_connection_migration), [sakuya_connection_keep_alive](https://crates.io/crates/sakuya_connection_keep_alive), [sakuya_connection_defaults](https://crates.io/crates/sakuya_connection_defaults), [sakuya_connection_version_negotiation](https://crates.io/crates/sakuya_connection_version_negotiation), [sakuya_connection_v2](https://crates.io/crates/sakuya_connection_v2), [sakuya_connection_datagram](https://crates.io/crates/sakuya_connection_datagram), [sakuya_connection_reset_stream_at](https://crates.io/crates/sakuya_connection_reset_stream_at), [sakuya_connection_grease_quic_bit](https://crates.io/crates/sakuya_connection_grease_quic_bit), [sakuya_connection_multipath](https://crates.io/crates/sakuya_connection_multipath), [sakuya_connection_address_discovery](https://crates.io/crates/sakuya_connection_address_discovery).

### Endpoints, links & OS UDP

Link abstractions, CID routing/claims, Retry/token endpoints, Tokio UDP drivers, macOS/Windows network/MTU bindings, `std` synchronization wrappers.

[sakuya_link](https://crates.io/crates/sakuya_link), [sakuya_datagram_routing_v1](https://crates.io/crates/sakuya_datagram_routing_v1), [sakuya_endpoint_v1](https://crates.io/crates/sakuya_endpoint_v1), [sakuya_udp_tokio](https://crates.io/crates/sakuya_udp_tokio), [sakuya_udp_macos](https://crates.io/crates/sakuya_udp_macos), [sakuya_udp_windows](https://crates.io/crates/sakuya_udp_windows), [sakuya_sync_std](https://crates.io/crates/sakuya_sync_std).

### Diagnostics and contract checks

Write JSON-SEQ qlog events or check connection ID strategies.

[sakuya_qlog_v1](https://crates.io/crates/sakuya_qlog_v1), [sakuya_connection_id_strategy_checks](https://crates.io/crates/sakuya_connection_id_strategy_checks).

The 5 unpublished members (`publish = false`) are `sakuya_test_support`, `sakuya_v1_test_compositions`, `sakuya_v1_test_client`, `sakuya_v1_test_server` and `sakuya_interop`.

## Shared HTTP semantics (`iku`)

[iku](https://github.com/opengensokyonet/iku) publishes 10 packages at `0.1.0-alpha.2`.

- [iku](https://crates.io/crates/iku) — Shared HTTP umbrella (`default = ["uri", "semantics", "pseudo-headers", "field-coding", "structured-fields"]`).
- [iku_capsule](https://crates.io/crates/iku_capsule) — RFC 9297 §3 Capsule Protocol with whole and bounded codecs ([sakuya_var_int](https://crates.io/crates/sakuya_var_int)).
- [iku_field_coding](https://crates.io/crates/iku_field_coding) — Prefixed integers and Huffman coding shared by HPACK and QPACK.
- [iku_pseudo_headers](https://crates.io/crates/iku_pseudo_headers) — Checked pseudo-header collection for HTTP/2 and HTTP/3.
- [iku_pseudo_headers_extended_connect](https://crates.io/crates/iku_pseudo_headers_extended_connect) — `:protocol` pseudo-header support for Extended CONNECT.
- [iku_semantics](https://crates.io/crates/iku_semantics) — Version-independent HTTP semantics value types (RFC 9110).
- [iku_semantics_extended_connect](https://crates.io/crates/iku_semantics_extended_connect) — Extended CONNECT request control data for HTTP/2 and HTTP/3.
- [iku_structured_fields](https://crates.io/crates/iku_structured_fields) — RFC 9651 Structured Field Values parser and serializer.
- [iku_uri](https://crates.io/crates/iku_uri) — Checked HTTP target URI components (RFC 3986).
- [iku_web_transport](https://crates.io/crates/iku_web_transport) — Shared WebTransport capsules and protocol negotiation fields ([sakuya_var_int](https://crates.io/crates/sakuya_var_int)).

## HTTP/1.1 (`kyouko`)

[kyouko](https://github.com/opengensokyonet/kyouko) publishes 3 packages at `0.1.0-alpha.2`.

- [kyouko](https://crates.io/crates/kyouko) — HTTP/1.x umbrella (`default = ["wire", "connection"]`).
- [kyouko_connection](https://crates.io/crates/kyouko_connection) — Duplex HTTP/1.x client and server connection state machines (`no_std`).
- [kyouko_wire](https://crates.io/crates/kyouko_wire) — Incremental HTTP/1.x syntax, framing, and chunked coding (`no_std`).

## HTTP/2 (`kosuzu`)

[kosuzu](https://github.com/opengensokyonet/kosuzu) publishes 4 packages at `0.1.0-alpha.2`.

- [kosuzu](https://crates.io/crates/kosuzu) — HTTP/2 umbrella with `std`, framing, HPACK and connection support enabled by default.
- [kosuzu_connection](https://crates.io/crates/kosuzu_connection) — Multiplexed HTTP/2 `nitori_driver` connection, Extended CONNECT, and `h2c` upgrades (`no_std`).
- [kosuzu_hpack](https://crates.io/crates/kosuzu_hpack) — RFC 7541 HPACK header compression (`no_std`).
- [kosuzu_wire](https://crates.io/crates/kosuzu_wire) — HTTP/2 frames, settings, and connection preface codecs (`no_std`).

## HTTP/3 and WebTransport (`hatate`)

[hatate](https://github.com/opengensokyonet/hatate) publishes 11 packages at `0.1.0-alpha.1`.

- [hatate_connection](https://crates.io/crates/hatate_connection) — QUIC-neutral HTTP/3 `nitori_driver` connection and stream handles (`no_std`).
- [hatate_connection_datagram](https://crates.io/crates/hatate_connection_datagram) — HTTP Datagrams connection part (`no_std`).
- [hatate_connection_extended_connect](https://crates.io/crates/hatate_connection_extended_connect) — Extended CONNECT negotiation and request forms (`no_std`).
- [hatate_connection_web_transport](https://crates.io/crates/hatate_connection_web_transport) — WebTransport over HTTP/3 (`draft-17`) connection part and session driver (`no_std`).
- [hatate_qpack](https://crates.io/crates/hatate_qpack) — RFC 9204 QPACK field-line coding and dynamic table (`no_std`).
- [hatate_quic_sakuya](https://crates.io/crates/hatate_quic_sakuya) — Adapter binding `hatate` to an established `sakuya` QUIC connection (`std`).
- [hatate_wire](https://crates.io/crates/hatate_wire) — Composable HTTP/3 frames, settings, and unidirectional stream types (`no_std`).
- [hatate_wire_datagram](https://crates.io/crates/hatate_wire_datagram) — RFC 9297 `SETTINGS_H3_DATAGRAM` and datagram framing (`no_std`).
- [hatate_wire_extended_connect](https://crates.io/crates/hatate_wire_extended_connect) — RFC 9220 `SETTINGS_ENABLE_CONNECT_PROTOCOL` (`no_std`).
- [hatate_wire_qpack](https://crates.io/crates/hatate_wire_qpack) — QPACK settings, stream types, and error codes (`no_std`).
- [hatate_wire_web_transport](https://crates.io/crates/hatate_wire_web_transport) — WebTransport over HTTP/3 (`draft-17`) settings, stream headers, and error codes (`no_std`).

## NAT traversal (`yukari`)

[yukari](https://github.com/opengensokyonet/yukari) publishes 5 packages at `0.1.0-alpha.1`.

- [yukari_address](https://crates.io/crates/yukari_address) — Three-layer local/external address observation table (`SharedAddressTable`, `std`).
- [yukari_address_discovery](https://crates.io/crates/yukari_address_discovery) — External address observations via QUIC Address Discovery (`QadAddressSource`, `std`).
- [yukari_connection](https://crates.io/crates/yukari_connection) — Multipath QUIC `nitori_driver` part (`yukari_connection::Part`) and capabilities (`std`).
- [yukari_hole_punching](https://crates.io/crates/yukari_hole_punching) — Client and entity candidate-publishing, probing, and orchestration drivers (`std`).
- [yukari_wire](https://crates.io/crates/yukari_wire) — `v = 0` NAT traversal frames, pairing requests, transport parameters, error codes (`std`).

The 3 unpublished members (`publish = false`) are `yukari_memory_network`, `yukari_test_support` and `yukari_udp_network`.

## Media over QUIC (`mystia`)

[mystia](https://github.com/opengensokyonet/mystia) publishes 7 packages at `0.1.0-alpha.2`.

- [mystia](https://crates.io/crates/mystia) — MOQT umbrella with `std`, `wire`, `transport` and `session` enabled by default.
- [mystia_session](https://crates.io/crates/mystia_session) — Endpoint MOQT session driver (`SETUP`, `SUBSCRIBE`, `PUBLISH`, `PUBLISH_NAMESPACE`, subgroups, datagrams; `no_std`).
- [mystia_transport](https://crates.io/crates/mystia_transport) — Protocol-neutral stream and datagram transport traits (`no_std`).
- [mystia_transport_hatate](https://crates.io/crates/mystia_transport_hatate) — WebTransport draft-17 adapter and driver for a running Hatate session.
- [mystia_transport_memory](https://crates.io/crates/mystia_transport_memory) — Deterministic in-memory `mystia_transport` implementation (`no_std`).
- [mystia_transport_sakuya](https://crates.io/crates/mystia_transport_sakuya) — Raw QUIC adapter for an established Sakuya connection.
- [mystia_wire](https://crates.io/crates/mystia_wire) — MOQT (`draft-ietf-moq-transport-23`) wire format, `VI64`, KVP, control & object messages (`no_std`).
