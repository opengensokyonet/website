---
title: "HTTP (iku, kyouko, kosuzu, hatate)"
linkTitle: "HTTP"
weight: 40
toc: true
sidebar:
  open: false
aliases:
  - /docs/crates/http-stack/
  - /docs/guides/http-and-webtransport/
  - /docs/0.1-alpha/guides/http-and-webtransport/
  - /docs/guides/http/
params:
  docsCrates:
    - iku
    - kyouko
    - kosuzu
    - hatate
    - sakuya
    - kasen
    - nitori
---

The Open Gensokyo Network HTTP stack separates version-independent HTTP semantics from three transport-specific wire and connection engines. Every HTTP version shares the checked value types from `iku`, while its task ownership matches the underlying transport.

{{< cards >}}
  {{< card link="semantics" title="1. Shared Semantics & Capsules (iku)" subtitle="Checked URI components, FieldSection/ContentLength canonicalization, RFC 9218 Priority structured fields, and RFC 9297 width-preserving capsules." >}}
  {{< card link="http1" title="2. HTTP/1.1 (kyouko)" subtitle="Sequential persistent connections over TCP or kasen_record, 103 Early Hints, Expect: 100-continue, chunked trailers, and request-smuggling limits." >}}
  {{< card link="http2" title="3. HTTP/2 & HPACK (kosuzu)" subtitle="HPACK dynamic tables with Never-indexed secrets, concurrent SharedConnectionDriver multiplexing, Control::Trailers, and graceful GOAWAY draining." >}}
  {{< card link="http3" title="4. HTTP/3 & QPACK (hatate)" subtitle="Out-of-band QPACK critical streams, non-blocking acknowledged dynamic indexing, hatate_connection::composition! over sakuya, and GOAWAY vs. close." >}}
{{< /cards >}}

For bidirectional streams, unreliable datagrams, and session capsules layered on top of HTTP/3 Extended CONNECT, continue to the dedicated [WebTransport (`hatate`)](/docs/0.1-alpha/guides/webtransport/) guide.

---

## Architecture and runtime ownership

```mermaid
flowchart TD
    IKU["iku (URI, Semantics, Pseudo-Headers, Structured Fields, Field Coding, Capsules, WT Capsules)"]
    TLS["kasen_record::TlsStream (TCP + TLS 1.3)"]
    QUIC["sakuya Established Layer (UDP + QUIC + kasen_handshake)"]

    H1["kyouko ClientConnection / ServerConnection (Sequential ownership of TlsStream)"]
    H2["kosuzu SharedConnectionDriver + ConnectionHandle (Concurrent driver + multiplexed streams)"]
    H3["hatate SharedConnectionDriver + ConnectionHandle (Concurrent H3 driver over LayerAdapter)"]
    WT["WebTransport RunningSession (Concurrent SessionDriver + SessionReader + SessionWriter + SharedSession)"]

    IKU --> H1
    IKU --> H2
    IKU --> H3
    TLS -->|ALPN http/1.1| H1
    TLS -->|ALPN h2| H2
    QUIC -->|ALPN h3 via hatate_quic_sakuya| H3
    H3 -->|Extended CONNECT webtransport-h3| WT
```

- **Shared semantics (`iku`)**: Pure data types, parsers, and codecs (`no_std + alloc`, `#![forbid(unsafe_code)]`) with no runtime or driver task.
- **HTTP/1.1 (`kyouko`)**: Processes one request/response exchange at a time; `ClientConnection` / `ServerConnection` owns the `nitori_io` stream directly and needs no background driver task.
- **HTTP/2 (`kosuzu`)**: One `SharedConnectionDriver` owns or borrows the duplex stream (such as `&mut TlsStream`) and **must be polled concurrently** with `ConnectionHandle` stream tasks.
- **HTTP/3 (`hatate`)**: `hatate_quic_sakuya::LayerAdapter` adapts an established `sakuya` layer; `hatate_connection::SharedConnectionDriver` **must be polled concurrently** with request tasks (as well as the underlying `sakuya` connection and `kasen_handshake` tasks).
- **WebTransport (`hatate_connection_web_transport`)**: Layered over HTTP/3 Extended CONNECT; see [WebTransport (`/docs/0.1-alpha/guides/webtransport/`)](/docs/0.1-alpha/guides/webtransport/) for dual-driver polling (`SharedConnectionDriver` + `SessionDriver`).

---

## Subsections

- [Shared Semantics & Capsules (`iku`)](/docs/0.1-alpha/guides/http/semantics/)
- [HTTP/1.1 (`kyouko`)](/docs/0.1-alpha/guides/http/http1/)
- [HTTP/2 & HPACK (`kosuzu`)](/docs/0.1-alpha/guides/http/http2/)
- [HTTP/3 & QPACK (`hatate`)](/docs/0.1-alpha/guides/http/http3/)
