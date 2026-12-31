---
title: "Protocol Guides"
linkTitle: "Protocol Guides"
weight: 40
sidebar:
  open: true
aliases:
  - /docs/guides/
params:
  docsCrates:
    - kasen
    - sakuya
    - yukari
    - iku
    - kyouko
    - kosuzu
    - hatate
    - mystia
---

These guides walk through integrating each protocol layer in the Open Gensokyo Network stack—covering dependencies, task ownership, connection lifecycles, failure handling, and extension boundaries. For package catalogs, Cargo feature flags, and `no_std` support matrices, see the [Crate Reference](/docs/0.1-alpha/crates/package-index/). For shared borrow-lending, codec, buffer, and driver primitives, see [Nitori Foundations](/docs/0.1-alpha/nitori/).

## Installation channels

Protocol crates in this stack currently sit across three distinct distribution channels—do not mix `crates.io` releases with Git `main` checkouts that still pin an earlier `nitori` revision:

1. **Published on `crates.io` today (foundation layer)**: `nitori` / `nitori_*` and `nitori_snafu` (`0.1.0-alpha.2`).
2. **Current Git `main` checkouts (protocol subcrates)**: Existing protocol subcrates in each repository's `main` branch (`kasen_*`, `iku_*`, `kyouko_*`, `kosuzu_*`, `mystia_*`, `sakuya_*`, `yukari_*`, and `hatate_*`). Keep all workspace/consumer dependencies aligned on the same Git source revision to avoid duplicate-crate trait mismatches.
3. **Upcoming `0.1.0-alpha.1` protocol umbrella crates (not yet merged to Git `main` or published to `crates.io`)**: First-wave umbrella crates (`kasen`, `iku`, `kyouko`, `kosuzu`, `mystia`, currently in release preparation) and planned second-wave umbrella crates (`sakuya`, `yukari`, `hatate`). Examples that import umbrella paths (such as `kasen::...`, `iku::...`, `kosuzu::...`, or `mystia::...`) target those upcoming `0.1.0-alpha.1` releases; see each guide's requirements for the equivalent Git `main` subcrates.

## Guide overview

| Guide | Primary repositories | What you build | Availability |
| --- | --- | --- | --- |
| [TLS 1.3](/docs/0.1-alpha/guides/tls/) | `kasen` | Authenticated TLS 1.3 record streams with OS or custom trust, HTTP/1.1 & HTTP/2 handoff, and QUIC-TLS integration. | Subcrates on Git `main`; `kasen 0.1.0-alpha.1` umbrella upcoming |
| [QUIC Transport](/docs/0.1-alpha/guides/quic/) | `sakuya` | Local v1 and v1-to-v2 compatible negotiation loopback transfer, endpoint/admission wiring, streams, datagrams, and per-path recovery. | Subcrates on Git `main`; `sakuya 0.1.0-alpha.1` umbrella planned |
| [NAT Traversal](/docs/0.1-alpha/guides/nat-traversal/) | `yukari` | Multipath QUIC UDP hole punching with QAD external address discovery and verified fallback to a retained forwarder path. | Subcrates on Git `main`; `yukari 0.1.0-alpha.1` umbrella planned |
| [HTTP](/docs/0.1-alpha/guides/http/) | `iku`, `kyouko`, `kosuzu`, `hatate` | Shared HTTP semantics and capsules, persistent HTTP/1.1, multiplexed HTTP/2 with HPACK, and HTTP/3 with QPACK. | Subcrates on Git `main`; `iku`/`kyouko`/`kosuzu` `0.1.0-alpha.1` upcoming, `hatate` planned |
| [WebTransport](/docs/0.1-alpha/guides/webtransport/) | `hatate`, `iku` | Nine-step WebTransport over HTTP/3 (`draft-ietf-webtrans-http3-17`) integration with streams, datagrams, capsules, and dual-driver polling. | Subcrates on Git `main`; `hatate` `0.1.0-alpha.1` planned |
| [Media over QUIC](/docs/0.1-alpha/guides/media-over-quic/) | `mystia` | Bidirectional MOQT `draft-23` session over in-memory transport with subgroups, datagrams, independent `PUBLISH_NAMESPACE` offers, and window backpressure. | Subcrates on Git `main`; `mystia 0.1.0-alpha.1` umbrella upcoming (Raw QUIC & WT adapters planned) |

{{< cards >}}
  {{< card link="tls" title="TLS 1.3 (kasen)" subtitle="Separate record-stream and QUIC-TLS profiles, certificate verification, ALPN handoff, and post-handshake lifecycle." >}}
  {{< card link="quic" title="QUIC Transport (sakuya)" subtitle="Loopback v1/v2 negotiation, explicit task ownership, server admission, opt-in extensions, and per-path recovery." >}}
  {{< card link="nat-traversal" title="NAT Traversal (yukari)" subtitle="Multipath QUIC hole punching, QAD observation, direct-path probing, and fallback to a retained forwarder path." >}}
  {{< card link="http" title="HTTP (iku, kyouko, kosuzu, hatate)" subtitle="Version-independent semantics & capsules, persistent HTTP/1.1, multiplexed HTTP/2 + HPACK, and HTTP/3 + QPACK." >}}
  {{< card link="webtransport" title="WebTransport (hatate)" subtitle="WebTransport over HTTP/3 sessions, Extended CONNECT admission, dual-driver polling, streams, datagrams, and capsules." >}}
  {{< card link="media-over-quic" title="Media over QUIC (mystia)" subtitle="Transport-neutral MOQT draft-23 sessions, PUBLISH_NAMESPACE, staged object I/O, and credit bounds." >}}
{{< /cards >}}

## Example classification contract

Every Rust code block across these guides is labeled with one of four categories so you know exactly what it promises before copying it:

| Category | What it promises |
| --- | --- |
| **Runnable example** | Lists the required dependencies, features, imports, command to run, and observable output or assertions. |
| **Integration excerpt** | Shows a focused slice of a real integration flow, explicitly stating the preconditions, input variables, surrounding async tasks, and a direct link to the full source file in GitHub. |
| **Conceptual example** | Illustrates type relationships or protocol structure only; not claimed to compile or execute standalone. |
| **Compile-fail example** | Demonstrates an intentional type or borrow rejection and explains the exact compiler invariant being enforced. |

## Concurrent driver and task ownership

Several layers in this stack (`sakuya`, `kosuzu`, `hatate`, `yukari`, and `mystia`) split a protocol instance into a **driver future** and one or more **application handles**. A driver future makes no progress unless an executor actively polls it alongside your application tasks. Discarding a driver (for example, `let _ = driver;`) leaves the connection frozen or silently terminates it.

Every driver-based guide in this section makes seven ownership decisions explicit:

1. **Who owns the driver** — which task or `JoinSet` holds the driver future.
2. **How it is polled concurrently** — e.g. `tokio::spawn`, `tokio::task::spawn_local`, `tokio::select!`, or `futures_util::future::join`.
3. **When application work begins** — e.g. after `handle.established().await`, `handshake_completed().await`, or `peer_setup().await`.
4. **How results and errors propagate** — returning both driver and application outcomes rather than ignoring background failures.
5. **Who initiates shutdown** — calling `close`, `send_goaway`, or `shutdown` on the appropriate handle.
6. **Which tasks are awaited to completion** — waiting for draining periods (such as 3×PTO in QUIC or reciprocal `GOAWAY` in HTTP/2) with bounded timeouts.
7. **How remaining tasks are reclaimed on early exit** — cancelling or aborting remaining tasks when an application operation fails early so no detached background loop leaks resources.
