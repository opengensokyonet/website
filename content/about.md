---
title: About
toc: true
---

Open Gensokyo Network is a project developing modular networking protocols and Rust implementations that aim to make services reachable across the existing Internet while staying open, compatible, and private.

## Principles

- **Open.** Protocols and implementations are developed in the open; anyone can implement them and operate services and infrastructure independently.
- **Compatible.** Built on standard transports and application protocols—TLS 1.3, QUIC, HTTP/1.1, HTTP/2, HTTP/3, and WebTransport. New capabilities are layered through negotiated extensions or explicit transport interfaces so connections with ordinary peers continue to work normally.
- **Private.** Higher-level protocols are being designed to reveal as little information as possible to networks and intermediaries, down to which service a client is reaching.

## What exists today vs. what is in design

To keep implementation progress distinct from long-term design goals, work across the project falls into three stages:

### Available today

The core Rust networking stack is implemented and testable today across ten public repositories under [github.com/opengensokyonet](https://github.com/opengensokyonet):

- **Published on crates.io (`0.1.0-alpha.2` / `0.1.0-alpha.1`):**
  - `nitori_snafu` (`0.1.0-alpha.2`) and `nitori_snafu_derive` (`0.1.0-alpha.1`) — SNAFU `0.9.2` fork adding conditional diagnostic bounds.
  - `nitori` and its twenty-one subcrates (`0.1.0-alpha.2`, 22 packages total) — resource-lending async calls, connection drivers, byte/item I/O, staged codecs, TLV envelopes, buffers, clocks, runtime traits, and crypto capability traits.
- **Pre-release (`0.1.0-alpha.1`, preparing for crates.io rollout):**
  - `kasen` (TLS 1.3 handshake for QUIC and record streams, authenticated record streams, OS-native X.509 verifier), `iku` (version-independent HTTP semantics, URIs, structured fields, pseudo-headers, field coding, capsules, WebTransport primitives), `kyouko` (HTTP/1.0 and HTTP/1.1), `kosuzu` (HTTP/2 and HPACK), and `mystia` (Media over QUIC Transport `draft-23` wire format, transport traits, in-memory transport, and session layer).
- **Runnable on Git `main` (targeting `0.1.0-alpha.1`):**
  - `sakuya` (QUIC v1/v2 transport, packet protection, recovery, streams, endpoints, UDP adapters, DATAGRAM, `RESET_STREAM_AT`, Multipath, Address Discovery, qlog) and `hatate` (HTTP/3, QPACK, Extended CONNECT, HTTP Datagrams, WebTransport `draft-17`, and `sakuya` QUIC adapter).

All protocol APIs remain experimental and require nightly Rust (tested with `nightly-2026-12-22`).

### Experimental integrations

- **Multipath QUIC NAT traversal (`yukari`, Git `main`):** Implemented and tested across in-memory NAT simulations, a rootless Linux nftables NAT lab, and real-UDP field tools. Using it requires statically composing `sakuya` Multipath QUIC with `yukari_connection::Part`, supplying an initial forwarder path, and running external address-discovery, candidate-publishing, and hole-punching tasks.
- **Media over QUIC transports (`mystia`):** The MOQT session engine (`mystia_session`) currently runs over its deterministic in-memory transport (`mystia_transport_memory`). Adapters binding `mystia_transport` to `sakuya` (Raw QUIC) and `hatate` (WebTransport) are planned and not yet included.

### Protocol design (not yet implemented in the Rust crates)

#### Self-certifying identity

A core goal of the Open Gensokyo Network protocol design is allowing a service to hold an identity that does not depend on certificate authorities. Under this planned design, a service's identifier would be derived from the identity's own origin, and subsequent changes—such as key rotation—would be signed updates verified directly by clients without a certificate authority or domain registrar in the trust chain.

The design targets three properties:

- A misissued certificate or tampered DNS answer would not be able to impersonate a service using a self-certifying identity.
- A service would rotate keys independently, with revoked or unendorsed keys expiring within a bounded window.
- The service's identity would remain stable across domain, host, or hosting changes.

Services identified only by a domain name continue to use ordinary X.509 certificates (supported today via `kasen` and `kasen_platform_verifier`). **Self-certifying identity and higher-level privacy protocols are still in the design phase and are not yet provided by the current Rust crates.**

## Where to go next

- [Developer Documentation](/docs/0.1-alpha/) for quickstart instructions, protocol guides, architecture, and crate reference.
- [QUIC Interop Results](https://opengensokyo.net/interop/) for daily runs of `sakuya` against other QUIC implementations.
- [Blog](/blog/) for design write-ups and engineering notes.
- [GitHub](https://github.com/opengensokyonet) for source code, issues, and examples.

## Support

[Starspun Works](https://starspunworks.com/) provides administrative support for the project.

## License

Unless stated otherwise, text on this site is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Code snippets are dual-licensed under the MIT and Apache 2.0 licenses. The site source is on [GitHub](https://github.com/opengensokyonet/website).

## Privacy

This site sets no cookies and runs no analytics. Your light/dark theme choice is kept in your browser's local storage. The site is hosted on Cloudflare, which processes request data such as IP addresses to serve and protect the site.

## Contact

Questions, corrections, and design feedback are welcome on [GitHub](https://github.com/opengensokyonet).
