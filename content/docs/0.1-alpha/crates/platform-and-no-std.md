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

## Toolchain

The nine workspaces use Rust 2024, Cargo resolver 3 and `nightly-2026-12-22`. A crate without its own nightly attributes can still require nightly through dependencies such as `nitori_call` and `nitori_io`.

The separate `nitori_snafu` `0.1.0-alpha.2` package declares Rust 1.65 as its minimum. Its default features include `rust_1_81`, which requires Rust 1.81 or later for `core::error::Error`.

## Workspace lints

All nine workspaces set `unsafe_code = "forbid"` in `[workspace.lints.rust]`. Some packages define their own lint policies for low-level code such as intrusive lists or native platform bindings. Check a package’s `[lints]` section when you need to know whether it inherits the baseline.

## Choosing a target

A crate can declare `#![no_std]` unconditionally and still link `std` when a feature or dependency enables it. Disable defaults on every relevant dependency and check the resolved graph for your target. Many cores require `alloc` and some also require atomic operations.

The following checks use `x86_64-unknown-none`. Each repository defines its own scope in `scripts/check.sh`.

### Foundations

Sixteen Nitori crates declare `#![no_std]` unconditionally. The umbrella defaults to `["std"]` and forwards `std` to selected modules. From the Nitori repository root, check the complete core bundle with the pinned toolchain and target installed.

```sh
cargo clippy --locked -p nitori --no-default-features --features core --target x86_64-unknown-none
```

- `nitori_clock`, `nitori_hetero`, `nitori_iter` and `nitori_runtime` can use `core` alone with defaults off. `nitori_id` requires 64-bit atomics.
- Buffers, codecs, calls, synchronization and drivers need allocation. Drivers also require atomics.
- The two macro crates run on the build host. Tokio adapters and the Ring and AWS-LC backends require `std`.

### TLS and QUIC

- Kasen checks `kasen`, `kasen_handshake` and `kasen_record` without defaults. The optional `kasen_platform_verifier` requires Linux, macOS or Windows.
- Sakuya checks only `sakuya_var_int` on bare metal. The QUIC connection, endpoint and UDP packages require `std`.
- All five Yukari libraries require `std`. Yukari has no bare-metal target in its check script.

### HTTP and WebTransport

- All ten Iku packages declare `#![no_std]`, including `iku_capsule`. The umbrella checks include both empty and full feature sets.
- All three Kyouko packages support `no_std` with `alloc`.
- All four Kosuzu packages support bare-metal builds with defaults off. Both `kosuzu` and `kosuzu_connection` enable `std` by default.
- Hatate checks ten core packages without defaults. The QPACK, wire and connection crates declare `#![no_std]` and default to `std`. The eleventh package, `hatate_quic_sakuya`, needs the host QUIC stack.

### Media over QUIC

Five of seven packages support bare metal with defaults off. These are `mystia`, `mystia_wire`, `mystia_transport`, `mystia_transport_memory` and `mystia_session`. The `transport-memory` option works without `std`. Both `transport-sakuya` and `transport-hatate` enable `std`.
