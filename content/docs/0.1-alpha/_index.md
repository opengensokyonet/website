---
title: Developer Documentation
linkTitle: "0.1-alpha"
toc: true
cascade:
  type: docs
  params:
    docsVersion: "0.1-alpha"
params:
  docsCrates:
    - nitori
    - nitori_snafu
    - kasen
    - iku
    - kyouko
    - kosuzu
    - mystia
    - sakuya
    - hatate
    - yukari
---

Open Gensokyo Network develops a modular networking stack in Rust spanning TLS 1.3, QUIC v1/v2, HTTP/1.1, HTTP/2, HTTP/3, and WebTransport, together with Multipath QUIC NAT traversal (`yukari`) and an independent Media over QUIC Transport session layer (`mystia`).

{{< callout type="info" >}}
**Release status:** Foundation crates (`nitori` and `nitori_snafu`) are published on crates.io at `0.1.0-alpha.2` (`nitori_snafu_derive` at `0.1.0-alpha.1`). Downstream protocol layers (`kasen`, `iku`, `kyouko`, `kosuzu`, `mystia`, and Git `main` repositories `sakuya`, `hatate`, `yukari`) are rolling out toward `0.1.0-alpha.1`. Protocol crates require nightly Rust (`nightly-2026-12-22`); APIs remain experimental.
{{< /callout >}}

## Choose your starting point

You do not need to read the internal driver model before running code or integrating a protocol. Pick the track that matches what you want to do:

### 1. Try the stack

Install published foundation crates from crates.io or run an in-memory QUIC, HTTP/3, or WebTransport exchange from a repository checkout in a few commands.

{{< cards >}}
  {{< card link="getting-started" title="Getting Started" subtitle="Toolchain and MSRV breakdown, crates.io vs. Git main setup, first runnable examples, and repository entry points." >}}
{{< /cards >}}

### 2. Integrate a protocol

Task-oriented guides covering dependencies, task ownership, connection lifecycles, shutdown, and protocol limitations.

{{< cards >}}
  {{< card link="guides" title="Protocol Guides" subtitle="Step-by-step integration guides for TLS 1.3, QUIC, NAT traversal, HTTP semantics, HTTP/1.1, HTTP/2, HTTP/3, WebTransport, and MOQT." >}}
{{< /cards >}}

### 3. Understand or extend the foundations

Architectural boundaries, runtime composition, and the shared Nitori mechanisms powering codecs, I/O, connection drivers, buffers, cryptography, and error types.

{{< cards >}}
  {{< card link="architecture" title="Architecture & Composition" subtitle="Compile-time Cargo dependency graph, runtime composition (available vs. planned), and umbrella crate selection." >}}
  {{< card link="nitori" title="Nitori Foundations" subtitle="Resource-lending calls, byte/item I/O, staged codecs and TLV, connection drivers and timers, buffers, crypto, and nitori_snafu." >}}
{{< /cards >}}

## Reference & verification

{{< cards >}}
  {{< card link="crates" title="Crate Reference" subtitle="Complete package index across all ten repositories, umbrella feature matrix, and empirical no_std/platform support." >}}
  {{< card link="interop-and-verification" title="Interoperability & Verification" subtitle="Local loopback checks, 21-case QUIC Interop Runner, H3/WT self-tests, OpenSSL/curl checks, NAT lab, and scripts/check.sh matrix." >}}
{{< /cards >}}

All ten repositories live under [github.com/opengensokyonet](https://github.com/opengensokyonet). Software and code examples are dual-licensed under `Apache-2.0 OR MIT`; explanatory documentation is licensed under `CC BY 4.0`.
