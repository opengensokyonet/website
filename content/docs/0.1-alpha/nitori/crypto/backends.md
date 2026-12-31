---
title: "Crypto Backends (nitori_crypto_ring, nitori_crypto_aws_lc)"
linkTitle: Backends
weight: 10
toc: true
aliases:
  - /docs/nitori/crypto/backends/
params:
  docsCrates:
    - nitori
---

Nitori ships two `std` cryptographic backends implementing all [`nitori_crypto`](/docs/0.1-alpha/nitori/crypto/) capability traits (`#![forbid(unsafe_code)]`, both building on stable Rust): **`nitori_crypto_ring`** (`RingBackend`) and **`nitori_crypto_aws_lc`** (`AwsLcBackend`). Both backend types are zero-sized, stateless, `Copy` unit structs whose `Issuer::Token` is private inside each crate so `Supported<Backend, _>` values cannot be forged externally.

---

## 1. Selecting a backend via Cargo features

Choose a backend either through the `nitori` umbrella crate ([`nitori/Cargo.toml:45–46`](https://github.com/opengensokyonet/nitori/blob/main/crates/nitori/Cargo.toml#L45-L46)) or directly by subcrate:

```toml
# Via the umbrella crate:
nitori = { version = "0.1.0-alpha.2", features = ["ring"] }   # enables std + crypto + nitori_crypto_ring
# or:
nitori = { version = "0.1.0-alpha.2", features = ["aws-lc"] } # enables std + crypto + nitori_crypto_aws_lc

# Or directly (useful when opting into `fixed-x25519` for deterministic RFC 8448 tests):
nitori_crypto_aws_lc = { version = "0.1.0-alpha.2", features = ["fixed-x25519"] }
```

---

## 2. Backend comparison: capabilities, build requirements, and key formats

Verified directly against [`nitori_crypto_ring/README.md`](https://github.com/opengensokyonet/nitori/blob/main/crates/nitori_crypto_ring/README.md) and [`nitori_crypto_aws_lc/README.md`](https://github.com/opengensokyonet/nitori/blob/main/crates/nitori_crypto_aws_lc/README.md):

| Dimension | `nitori_crypto_ring` (`RingBackend`) | `nitori_crypto_aws_lc` (`AwsLcBackend`) |
| --- | --- | --- |
| **Underlying library** | `ring` 0.17 | `aws-lc-rs` 1.19 (compiles AWS-LC C sources) |
| **Build requirements** | C compiler only (no CMake required) | C compiler **and CMake** |
| **`Hash`, `Hmac`, `Hkdf`** | SHA-256, SHA-384 | SHA-256, SHA-384 |
| **`Aead`, `HeaderProtection`** | AES-128-GCM, AES-256-GCM, ChaCha20-Poly1305 | AES-128-GCM, AES-256-GCM, ChaCha20-Poly1305 |
| **`KeyExchange` groups** | `X25519`, `secp256r1`, `secp384r1` | `X25519MLKEM768` (RFC 10024), `X25519`, `secp256r1`, `secp384r1`, `secp521r1`, `MLKEM768` |
| **`SignatureVerify`** | ECDSA P-256/P-384, Ed25519, RSA-PSS (`rsae` SHA-256/384/512), RSA PKCS#1 v1.5 (cert verification; 2048–8192-bit RSA) | Adds **`ecdsa_secp521r1_sha512`** alongside all `ring` verification schemes (2048–8192-bit RSA) |
| **Local `RsaSigningKey`** | RSA-PSS only; **2048–4096 bits**, requires public exponent `e >= 65537` | RSA-PSS only; **2048–8192 bits**, no `e >= 65537` restriction |
| **Local `EcdsaSigningKey`** | **P-256 and P-384 only**; `PrivateKeyDer::Sec1` strictly enforces RFC 5915 `ECPrivateKey` (rejects missing `publicKey`, explicit curve params, or PKCS#8 bytes in `Sec1`) | **P-256, P-384, and P-521**; `PrivateKeyDer::Sec1` accepts missing `publicKey`, explicit curve params, and PKCS#8 bytes |
| **Local `Ed25519SigningKey`** | PKCS#8 (`from_der` rejects other formats with `UnsupportedFormat`) | PKCS#8 (`from_der` rejects other formats with `UnsupportedFormat`) |
| **Deterministic X25519 testing** | Not provided | Opt-in **`fixed-x25519`** feature exposes `FixedX25519` (implements `KeyExchange` only, e.g. RFC 8448 trace reproduction) |

---

## 3. Wiring `RingBackend` and `AwsLcBackend`

Because both backends are unit structs, wiring requires no global initialization—instantiate `RingBackend` or `AwsLcBackend`, query `Supported` tokens once, and pass them to key exchange, AEAD, or protocol configuration:

> **Example type: Integration excerpt** — key exchange and in-place AEAD from [`nitori/crates/nitori_crypto_ring/README.md:41–72`](https://github.com/opengensokyonet/nitori/blob/main/crates/nitori_crypto_ring/README.md) (executed by `cargo test --locked -p nitori_crypto_ring --doc`).

```rust
use nitori_crypto::{Aead, AeadAlgorithm, AeadKey, KeyExchange, NamedGroup, StartedExchange};
use nitori_crypto_ring::RingBackend;

let backend = RingBackend;

// 1. Query supported NamedGroup; unsupported post-quantum groups return None on RingBackend.
let group = backend.named_group(NamedGroup::X25519).unwrap();
assert!(backend.named_group(NamedGroup::X25519MLKEM768).is_none());

let client = KeyExchange::start(&backend, group).unwrap();
let (server_share, server_secret) = backend.server_share(group, client.share().as_bytes()).unwrap();
let client_secret = client.complete(server_share.as_bytes()).unwrap();
assert_eq!(client_secret.as_bytes(), server_secret.as_bytes());

// 2. In-place AEAD seal and open.
let alg = backend.aead_algorithm(AeadAlgorithm::Aes128Gcm).unwrap();
let key = backend.aead_key(alg, &[0x42; 16]).unwrap();
let nonce = [7u8; 12];
let aad = b"header";
let mut buf = b"the quick brown fox".to_vec();
let tag = key.seal_in_place(&nonce, aad, &mut buf).unwrap();
key.open_in_place(&nonce, aad, &mut buf, &tag).unwrap();
assert_eq!(buf, b"the quick brown fox");
```

With `AwsLcBackend`, post-quantum hybrid `X25519MLKEM768` (RFC 10024) negotiates through the exact same `KeyExchange` trait:

> **Example type: Integration excerpt** — hybrid `X25519MLKEM768` exchange from [`nitori/crates/nitori_crypto_aws_lc/README.md:49–61`](https://github.com/opengensokyonet/nitori/blob/main/crates/nitori_crypto_aws_lc/README.md) (executed by `cargo test --locked -p nitori_crypto_aws_lc --doc`).

```rust
use nitori_crypto::{KeyExchange, NamedGroup, StartedExchange};
use nitori_crypto_aws_lc::AwsLcBackend;

let backend = AwsLcBackend;
let group = backend.named_group(NamedGroup::X25519MLKEM768).unwrap();
let client = KeyExchange::start(&backend, group).unwrap();
assert_eq!(client.share().as_bytes().len(), 1216);
let (server_share, server_secret) = backend.server_share(group, client.share().as_bytes()).unwrap();
assert_eq!(server_share.as_bytes().len(), 1120);
let client_secret = client.complete(server_share.as_bytes()).unwrap();
assert_eq!(client_secret.as_bytes(), server_secret.as_bytes());
```
