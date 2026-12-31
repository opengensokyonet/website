---
title: "Cryptography (nitori_crypto)"
linkTitle: Cryptography
weight: 80
toc: true
sidebar:
  open: false
aliases:
  - /docs/nitori/crypto/
params:
  docsCrates:
    - nitori
---

`nitori_crypto` (`#![no_std]`, depending on `smallvec`, `nitori_snafu`, and `zeroize`) defines TLS and QUIC algorithm code points (`AeadAlgorithm`, `HashAlgorithm`, `NamedGroup`, `SignatureScheme`) separately from its cryptographic capability traits (`Hash`, `Hmac`, `Hkdf`, `KeyExchange`, `SignatureVerify`, `Random`, `Aead`, `HeaderProtection`, and credential-side `SigningKey`).

{{< cards >}}
  {{< card link="backends" title="Crypto Backends (Ring & AWS-LC)" subtitle="Feature selection, algorithm & signing-key differences, CMake/toolchain requirements, and RingBackend / AwsLcBackend wiring." >}}
{{< /cards >}}

---

## 1. Type-branded algorithm support (`Issuer` and `Supported<C, A>`)

When a protocol asks a backend whether it supports an algorithm (such as `NamedGroup::X25519MLKEM768`), the backend does not return a bare `bool`—it returns `Option<Supported<Self, NamedGroup>>`:

- **`Issuer::Token`** is an associated type on `Issuer` required by `Supported::new(token, algorithm)`. Rust's trait syntax itself does not enforce visibility on `Token`; keeping `Token` private and unconstructible outside the backend crate is an **implementor contract** ([`nitori_crypto/src/supported.rs:3–24`](https://github.com/opengensokyonet/nitori/blob/main/crates/nitori_crypto/src/supported.rs#L3-L24)) that each real backend maintains so external crates cannot forge `Supported<C, A>`.
- Operations taking `Supported<C, A>` cannot fail for "unsupported algorithm" at runtime.
- Because `Supported<C, A>` carries no runtime instance of `C` (only `PhantomData<fn() -> C>`), `Issuer` requires every instance of `C` to support the exact same algorithm set. A `Supported` value issued by one backend type is rejected by the compiler if passed to another (the snippet below uses `type Token = ();` solely to demonstrate cross-backend type branding):

> **Example type: Compile-fail example** — from [`nitori/crates/nitori_crypto/src/lib.rs:49–63`](https://github.com/opengensokyonet/nitori/blob/main/crates/nitori_crypto/src/lib.rs).

```rust
use nitori_crypto::{Issuer, Supported};

struct First;
struct Second;
impl Issuer for First { type Token = (); }
impl Issuer for Second { type Token = (); }

fn main() {
    let first: Supported<First, u8> = Supported::new((), 0);
    // Rejected: mismatched types (`Supported<Second, u8>` vs `Supported<First, u8>`)
    let _: Supported<Second, u8> = first;
}
```

---

## 2. How protocol layers compose crypto capabilities

Each protocol layer requests only the exact capability traits it uses:

1. **TLS 1.3 handshake (`kasen_handshake::crypto::TlsCrypto`):** requires `Hash + Hmac + Hkdf + KeyExchange + SignatureVerify + Random` ([`kasen_handshake/src/crypto.rs:14–19`](https://github.com/opengensokyonet/kasen/blob/main/crates/kasen_handshake/src/crypto.rs)). **Signing is intentionally excluded from `TlsCrypto`:** private-key signing belongs to the credential (`SigningKey`), allowing HSMs, external signers, or software keys to pair with any backend.
2. **TLS 1.3 record streams (`kasen_record`):** adds `Aead` (`B: TlsCrypto + Aead + Clone`, [`kasen_record/src/handshake/entry.rs:92`](https://github.com/opengensokyonet/kasen/blob/main/crates/kasen_record/src/handshake/entry.rs)) to encrypt and authenticate records.
3. **QUIC transport (`sakuya`):** uses `TlsCrypto` for QUIC-TLS handshakes plus `Aead` and `HeaderProtection` for QUIC packet and header protection (RFC 9001).

---

## Subsection

- [Crypto Backends (`nitori_crypto_ring`, `nitori_crypto_aws_lc`)](/docs/0.1-alpha/nitori/crypto/backends/) — Comparing `RingBackend` and `AwsLcBackend`, Cargo feature flags, key-format boundaries, and initialization examples.
