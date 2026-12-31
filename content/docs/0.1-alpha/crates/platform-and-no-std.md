---
title: "Platform, Toolchain & no_std Support"
linkTitle: Platform & no_std
weight: 30
toc: true
aliases:
  - /docs/crates/platform-and-no-std/
params:
  docsCrates:
    - nitori
    - nitori_snafu
    - kasen
    - sakuya
    - iku
    - kyouko
    - kosuzu
    - hatate
    - yukari
    - mystia
---

Declaring `#![no_std]` in a crate's `src/lib.rs` does not by itself prove that its entire transitive dependency graph compiles on a bare-metal target, nor does avoiding nightly syntax in one leaf crate mean a consumer can compile it on stable Rust. This page separates those five facts empirically across all ten repositories.

## Toolchain & MSRV summary

| Scope | Minimum / tested Rust version | Notes |
| --- | --- | --- |
| `nitori_snafu` with `default-features = false` (no `rust_1_81`) | Stable Rust `1.65` (manifest MSRV, Rust 2018) | Does not use `core::error::Error`. |
| `nitori_snafu` with default features (`std`, `rust_1_81`) or explicit `rust_1_81` | **Stable Rust `1.81+`** | `rust_1_81` uses `core::error::Error`, stabilized in Rust 1.81. |
| All nine protocol repositories (`nitori` through `mystia`) | **Nightly Rust (`nightly-2026-12-22`)** | Rust 2024 edition, Cargo resolver `3`. Eight of nine repos pin `x86_64-unknown-none` in `rust-toolchain.toml`; **`yukari` does not**. |

{{< callout type="warning" >}}
**Transitive nightly requirement (`mystia_transport`):** Although `mystia_transport` itself declares no `#![feature(...)]` attributes, it depends on `nitori_call` and `nitori_io`, both of which require nightly features. Consumers cannot build `mystia_transport` on stable Rust.
{{< /callout >}}

---

## Empirical 5-column `no_std` and platform matrix

| Repository | Crate declares `no_std` | Requires `alloc` / atomics | Dependency graph supports bare metal | Verified target in CI (`scripts/check.sh`) | Host adapters (`std`) |
| --- | --- | --- | --- | --- | --- |
| **`snafu`** | `nitori_snafu` (`#![cfg_attr(not(feature = "std"), no_std)]`) | Optional (`alloc` feature) | Yes (`default-features = false`) | Tested via downstream `x86_64-unknown-none` checks (no `rust-toolchain.toml` pin in repo) | `nitori_snafu_derive` (proc-macro), `std` feature |
| **`nitori`** | 16 crates (`nitori`, `nitori_buffer`, `nitori_bytes`, `nitori_call`, `nitori_clock`, `nitori_codec`, `nitori_crypto`, `nitori_driver`, `nitori_driver_timer`, `nitori_hetero`, `nitori_id`, `nitori_io`, `nitori_iter`, `nitori_runtime`, `nitori_sync`, `nitori_tlv`) | `core`-only, no `alloc` or atomics (5): `nitori` (`default = []`), `nitori_clock`, `nitori_hetero`, `nitori_iter`, `nitori_runtime` (`--no-default-features`). `core` + target atomics, no `alloc` (1): `nitori_id`. `no_std + alloc` (10): `nitori_buffer` (+ atomics for `byte_quota`), `nitori_bytes`, `nitori_call` (+ atomics), `nitori_codec`, `nitori_crypto` (via `smallvec`), `nitori_driver` (+ atomics), `nitori_driver_timer` (+ atomics via `nitori_driver`), `nitori_io`, `nitori_sync`, `nitori_tlv` (via `nitori_call`/`nitori_io`/`nitori_codec`). | Yes for all 16 crates with `--no-default-features` (and `nitori --features core`) | `x86_64-unknown-none`: `cargo clippy --no-default-features` on all 16 crates, `nitori --features core`, `nitori_call --features bytes`, plus `cargo build` of `nitori_tlv` | `nitori_clock_tokio`, `nitori_runtime_tokio`, `nitori_crypto_ring`, `nitori_crypto_aws_lc`, plus proc-macros `nitori_call_macros`, `nitori_driver_macros` |
| **`kasen`** | `kasen`, `kasen_handshake`, `kasen_record` | `alloc` | Yes (`--no-default-features`, plus `kasen --features record`) | `x86_64-unknown-none`: `cargo clippy --no-default-features` on all 3 crates + `kasen --no-default-features --features record` | `kasen_platform_verifier` (OS trust stores: Linux/macOS/Windows) |
| **`sakuya`** | `sakuya_var_int` (plus `sakuya_connection_defaults`, `sakuya_connection_handshake`, `sakuya_connection_migration` declare `no_std` in source) | `sakuya_var_int` uses `alloc` only when codec/error formatting needs it; connection crates depend on `std` sibling crates | **Only `sakuya_var_int` is verified bare-metal.** Declaring `no_std` in the three connection crates does not imply their transitive `sakuya_*` dependencies support bare metal. | `x86_64-unknown-none`: `cargo build` and `cargo clippy --no-default-features` on **`sakuya_var_int` only** (`sakuya/scripts/check.sh:384–385`) | All other `sakuya_*` crates (`sakuya_udp_tokio`, `sakuya_udp_macos`, `sakuya_udp_windows`, `sakuya_sync_std`, `sakuya_endpoint_v1`, etc.) |
| **`iku`** | All 10 crates (`iku` + 9 subcrates) | `alloc` | Yes (`--no-default-features`, default, and `--all-features`) | `x86_64-unknown-none`: `cargo build` on all 10 crates + `iku --no-default-features` and `iku --all-features` | None (pure `no_std + alloc`) |
| **`kyouko`** | All 3 crates (`kyouko`, `kyouko_wire`, `kyouko_connection`) | `alloc` | Yes | `x86_64-unknown-none`: `cargo build` on all 3 + `cargo clippy --no-default-features` on each + `kyouko` default | None (tests use `std`) |
| **`kosuzu`** | All 4 crates (`kosuzu`, `kosuzu_wire`, `kosuzu_hpack`, `kosuzu_connection`) | `alloc` + atomics (via `nitori_driver`) | Yes | `x86_64-unknown-none`: `cargo build` on all 4 + `cargo clippy --no-default-features` on each + `kosuzu` default | `kosuzu_connection/std` optional feature |
| **`hatate`** | 10 crates (`hatate_qpack`, `hatate_wire*`, `hatate_connection*`) | `alloc` + atomics (via `nitori_driver`) | Yes for all 10 `no_std` crates | `x86_64-unknown-none`: `cargo build` on all 10 + `cargo clippy --no-default-features` on each | `hatate_quic_sakuya` (`std`, bridges to `sakuya`) |
| **`yukari`** | None (`std`-only across all 8 crates) | `std` | No | **None** (`yukari/rust-toolchain.toml` omits `x86_64-unknown-none`; `yukari/scripts/check.sh:13` has no `no_std` step) | All 8 `yukari_*` crates |
| **`mystia`** | All 5 crates (`mystia`, `mystia_wire`, `mystia_transport`, `mystia_transport_memory`, `mystia_session`) | `alloc` + atomics (via `nitori_driver`) | Yes (nightly Rust still required transitively) | `x86_64-unknown-none`: `cargo build` on all 5 + `cargo clippy --no-default-features` on each + `mystia --features transport-memory` | Optional `std` feature on umbrella and subcrates |
