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

This page summarizes Cargo feature flags across all nine protocol umbrella crates. Six umbrellas (`nitori`, `kasen`, `iku`, `kyouko`, `kosuzu`, `mystia`) correspond to checked-in umbrella manifests; the remaining three (`sakuya`, `hatate`, `yukari`) are **planned public contracts** whose umbrella manifests are not yet landed on `main`.

## Summary of default features

| Umbrella | Status | `default` features |
| --- | --- | --- |
| **`nitori`** | Published (`0.1.0-alpha.2`) | `[]` *(empty — opt in to every module or bundle)* |
| **`kasen`** | Pre-release (`0.1.0-alpha.1`) | `["std", "handshake", "record"]` |
| **`iku`** | Pre-release (`0.1.0-alpha.1`) | `["uri", "semantics", "pseudo-headers", "field-coding", "structured-fields"]` |
| **`kyouko`** | Pre-release (`0.1.0-alpha.1`) | `["wire", "connection"]` |
| **`kosuzu`** | Pre-release (`0.1.0-alpha.1`) | `["wire", "hpack", "connection"]` |
| **`mystia`** | Pre-release (`0.1.0-alpha.1`) | `["wire", "transport", "session"]` |
| **`sakuya`** | *Planned public contract* | `[]` *(planned empty default)* |
| **`hatate`** | *Planned public contract* | `[]` *(planned empty default)* |
| **`yukari`** | *Planned public contract* | `[]` *(planned empty default)* |

---

## Verified umbrella manifests

### `nitori` (`0.1.0-alpha.2`, crates.io)

- **Individual `no_std` module features** (re-exported as `nitori::<name>`): `buffer`, `bytes`, `call`, `clock`, `codec`, `crypto`, `driver`, `driver_timer`, `hetero`, `id`, `io`, `iter`, `runtime`, `sync`, `tlv`.
- **Bundle and host features:**
  - `core`: enables all 15 `no_std` modules above.
  - `std`: enables `std` support on whichever selected modules support it (`call`, `codec`, `driver`, `driver_timer`, `io`, `runtime`, `sync`); adds no modules on its own.
  - `tokio`: enables `std`, `clock`, `runtime`, `clock_tokio`, and `runtime_tokio`.
  - `aws-lc`: enables `std`, `crypto`, and `crypto_aws_lc` (requires C compiler and CMake).
  - `ring`: enables `std`, `crypto`, and `crypto_ring`.
  - `full`: enables `core`, `tokio`, `aws-lc`, and `ring`.

### `kasen` (`0.1.0-alpha.1` pre-release)

| Feature | Default? | Effect |
| --- | --- | --- |
| `std` | Yes | Enables `kasen_handshake?/std`. |
| `handshake` | Yes | Re-exports `kasen_handshake`. |
| `record` | Yes | Enables `handshake` + re-exports `kasen_record`. |
| `platform-verifier` | No | Enables `std`, `handshake`, and re-exports `kasen_platform_verifier`. |

### `iku` (`0.1.0-alpha.1` pre-release)

| Feature | Default? | Implies / re-exports |
| --- | --- | --- |
| `uri` | Yes | `iku_uri` |
| `semantics` | Yes | `uri`, `iku_semantics` |
| `pseudo-headers` | Yes | `semantics`, `iku_pseudo_headers` |
| `field-coding` | Yes | `iku_field_coding` |
| `structured-fields` | Yes | `semantics`, `iku_structured_fields` |
| `semantics-extended-connect` | No | `semantics`, `iku_semantics_extended_connect` |
| `pseudo-headers-extended-connect` | No | `pseudo-headers`, `semantics-extended-connect`, `iku_pseudo_headers_extended_connect` |
| `extended-connect` | No | `semantics-extended-connect`, `pseudo-headers-extended-connect` |
| `capsule` | No | `structured-fields`, `iku_capsule` |
| `web-transport` | No | `capsule`, `iku_web_transport` |
| `full` | No | All features above |

### `kyouko` (`0.1.0-alpha.1` pre-release)

| Feature | Default? | Implies / re-exports |
| --- | --- | --- |
| `wire` | Yes | `kyouko_wire` |
| `connection` | Yes | `wire`, `kyouko_connection` |

### `kosuzu` (`0.1.0-alpha.1` pre-release)

| Feature | Default? | Implies / re-exports |
| --- | --- | --- |
| `wire` | Yes | `kosuzu_wire` |
| `hpack` | Yes | `kosuzu_hpack` |
| `connection` | Yes | `wire`, `hpack`, `kosuzu_connection` |
| `std` | No | Enables `kosuzu_connection?/std` |

### `mystia` (`0.1.0-alpha.1` pre-release)

| Feature | Default? | Implies / re-exports |
| --- | --- | --- |
| `wire` | Yes | `mystia_wire` |
| `transport` | Yes | `mystia_transport` |
| `session` | Yes | `wire`, `transport`, `mystia_session` |
| `transport-memory` | No | `transport`, `mystia_transport_memory` |
| `std` | No | Enables `std` on whichever `mystia_*` modules are selected |

---

## Planned umbrella contracts (not yet landed on Git `main`)

{{< callout type="info" >}}
The `sakuya`, `hatate`, and `yukari` umbrella manifests are planned for the `0.1.0-alpha.1` release rollout and are not yet present in their Git `main` checkouts. Until published, depend directly on the fine-grained subcrates listed in the [Package Index](/docs/0.1-alpha/crates/package-index/).
{{< /callout >}}

### `sakuya` *(planned, `default = []`)*

- **Planned fine-grained module features:** `var_int`, `wire`, `wire_v1`, `wire_v2`, `wire_version_negotiation`, `wire_datagram`, `wire_reset_stream_at`, `wire_grease_quic_bit`, `wire_multipath`, `wire_address_discovery`, `packet_protection_v1`, `packet_protection_v2`, `packet_protection_multipath`, `recovery_v1`, `stream_v1`, `receive_buffer_paged`, `stream_receive_buffer_fragmented`, `stream_sets`, `stream_reset_stream_at`, `connection`, `connection_handshake`, `connection_migration`, `connection_keep_alive`, `connection_defaults`, `connection_version_negotiation`, `connection_v2`, `connection_datagram`, `connection_reset_stream_at`, `connection_grease_quic_bit`, `connection_multipath`, `connection_address_discovery`, `link`, `datagram_routing_v1`, `endpoint_v1`, `udp_tokio`, `sync_std`, `qlog_v1`.
- **Planned bundles:** `v1`, `v2`, `datagram`, `reset_stream_at`, `grease_quic_bit`, `multipath`, `address_discovery`, `qlog`, `full`.

### `hatate` *(planned, `default = []`)*

- **Planned fine-grained module features:** `qpack`, `wire`, `wire_qpack`, `wire_datagram`, `wire_extended_connect`, `wire_web_transport`, `connection`, `connection_datagram`, `connection_extended_connect`, `connection_web_transport`, `quic_sakuya`.
- **Planned bundles / runtime toggles:** `core` (`qpack`, `wire`, `wire_qpack`, `connection`), `std` (`hatate_connection?/std`), `datagram`, `extended_connect`, `web_transport` (`extended_connect`, `datagram`, `wire_web_transport`, `connection_web_transport`), `quic_sakuya` (`std`, `connection`, `hatate_quic_sakuya`), `full`.

### `yukari` *(planned, `default = []`)*

- **Planned module features:** `wire`, `address`, `address_discovery` (implies `address`), `connection` (implies `wire`, `address`), `hole_punching` (implies `connection`), `full`.
