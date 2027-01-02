---
title: "Protocol Guides"
linkTitle: "Protocol Guides"
weight: 40
sidebar:
  open: false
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

## Installation

The nine Rust workspaces publish [106 library packages](/docs/0.1-alpha/crates/package-index/) on crates.io. Use individual packages for `sakuya`, `hatate` and `yukari`. The other six workspaces also publish [umbrella crates](/docs/0.1-alpha/crates/feature-matrix/). See [Getting Started](/docs/0.1-alpha/getting-started/) for the toolchain and dependency versions.

## Guide overview

{{< cards >}}
  {{< card link="tls" title="TLS 1.3 (kasen)" subtitle="Separate record-stream and QUIC-TLS profiles, certificate verification, ALPN handoff, and post-handshake lifecycle." >}}
  {{< card link="quic" title="QUIC Transport (sakuya)" subtitle="Loopback v1/v2 negotiation, explicit task ownership, server admission, opt-in extensions, and per-path recovery." >}}
  {{< card link="nat-traversal" title="NAT Traversal (yukari)" subtitle="Multipath QUIC hole punching, QAD observation, direct-path probing, and fallback to a retained forwarder path." >}}
  {{< card link="http" title="HTTP (iku, kyouko, kosuzu, hatate)" subtitle="Version-independent semantics & capsules, persistent HTTP/1.1, multiplexed HTTP/2 + HPACK, and HTTP/3 + QPACK." >}}
  {{< card link="webtransport" title="WebTransport (hatate)" subtitle="WebTransport over HTTP/3 sessions, Extended CONNECT admission, dual-driver polling, streams, datagrams, and capsules." >}}
  {{< card link="media-over-quic" title="Media over QUIC (mystia)" subtitle="MOQT draft-23 over raw QUIC, WebTransport and memory, with staged object I/O and credit limits." >}}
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
