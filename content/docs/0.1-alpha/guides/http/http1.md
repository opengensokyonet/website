---
title: "HTTP/1.1 (kyouko)"
linkTitle: "HTTP/1.1 (kyouko)"
weight: 20
toc: true
aliases:
  - /docs/guides/http/http1/
params:
  docsCrates:
    - kyouko
    - iku
    - kasen
    - nitori
---

## What you will build

Run a persistent HTTP/1.1 exchange with `Expect: 100-continue`, `103 Early Hints`, chunked trailers, connection reuse, and clean transport recovery over a TCP stream or `kasen_record::TlsStream`.

## Requirements

- **Repository**: [github.com/opengensokyonet/kyouko](https://github.com/opengensokyonet/kyouko) (`kyouko_wire`, `kyouko_connection`, `no_std + alloc`; `kyouko 0.1.0-alpha.2` umbrella crate with `default = ["wire", "connection"]`).
- **Toolchain**: Nightly Rust (`nightly-2026-12-22`, Rust 2024 edition).
- **Runtime model**: Sequential ownership—`ClientConnection` and `ServerConnection` own the underlying `nitori_io` stream directly and require **no separate background driver task**.

Servers reject HTTP/1.0 requests by default. Set `ServerConfig::allow_http10` to `true` only when the server should accept legacy requests.

```toml
[dependencies]
kyouko = "0.1.0-alpha.2"
iku_semantics = "0.1.0-alpha.2"
nitori_call = "0.1.0-alpha.3"
nitori_io = "0.1.0-alpha.3"
```

## Working example: `103`, `100-continue`, chunked trailers, and reuse

Generic HTTP/1.1 helpers over `nitori_io` must bound the associated I/O error types (`Read::Error`, `Write::Error`, `Flush::Error`) with `std::error::Error + 'static` when converting into `Box<dyn std::error::Error>`, and client and server tasks must run concurrently on any bounded transport.

> **Example type: Integration excerpt** — requires `iku_semantics`, `kyouko`, `nitori_call`, and `nitori_io`. Run `run_http1_client` and `run_http1_server` concurrently (e.g., via `tokio::try_join!`) over a TCP stream or `kasen_record::TlsStream`. Full tests live in [`kyouko/crates/kyouko_connection/tests/exchanges.rs`](https://github.com/opengensokyonet/kyouko/blob/main/crates/kyouko_connection/tests/exchanges.rs#L128-L181) and [`kyouko/crates/kyouko_connection/tests/https.rs`](https://github.com/opengensokyonet/kyouko/blob/main/crates/kyouko_connection/tests/https.rs#L364-L442).

```rust
use iku_semantics::{head::ResponseHead, status::StatusCode};
use kyouko::connection::{ClientConnection, ServerConnection, body::BodyEvent};
use kyouko::wire::{
    fields::{Fields, parse_field},
    framing::Body,
    head::Http1,
    line::RequestLine,
};
use nitori_call::Receiver;
use nitori_io::{Flush, Read, Write};

async fn run_http1_client<Io>(io: Io) -> Result<Io, Box<dyn std::error::Error>>
where
    Io: Receiver + Unpin,
    Io::Family: Read<Metadata = ()> + Write<(), Report = ()> + Flush,
    <Io::Family as Read>::Error: std::error::Error + 'static,
    <Io::Family as Write<()>>::Error: std::error::Error + 'static,
    <Io::Family as Flush>::Error: std::error::Error + 'static,
{
    let mut client = ClientConnection::new(io);

    // Exchange 1: POST with Expect: 100-continue and chunked body + trailer.
    let mut headers = Fields::new();
    for raw in [b"host: example".as_slice(), b"expect: 100-Continue", b"transfer-encoding: chunked"] {
        headers.append(parse_field(raw)?);
    }
    client.send_head(&RequestLine::parse(b"POST /upload HTTP/1.1")?, &headers).await?;

    // Receive interim responses (103 Early Hints, then 100 Continue) before writing body.
    let early = client.read_response().await?;
    assert!(early.is_interim() && early.head.line.status.get() == 103);
    assert_eq!(client.read_response().await?.head.line.status.get(), 100);

    let mut trailer = Fields::new();
    trailer.append(parse_field(b"x-check: yes")?);
    client.write_body(b"abc").await?;
    client.finish_body(&trailer).await?;

    let resp = client.read_response().await?;
    assert_eq!(resp.head.line.status.get(), 200);
    while !matches!(client.read_body().await?, BodyEvent::End) {}
    assert!(client.is_reusable());

    // Exchange 2: Reuse the same persistent connection for a GET.
    let mut get_headers = Fields::new();
    get_headers.append(parse_field(b"host: example")?);
    client.send_head(&RequestLine::parse(b"GET /next HTTP/1.1")?, &get_headers).await?;
    let resp2 = client.read_response().await?;
    assert_eq!(resp2.head.line.status.get(), 200);
    while !matches!(client.read_body().await?, BodyEvent::End) {}

    // Reclaim the underlying transport (e.g. TlsStream) to send TLS close_notify.
    Ok(client.into_parts().io)
}

async fn run_http1_server<Io>(io: Io) -> Result<Io, Box<dyn std::error::Error>>
where
    Io: Receiver + Unpin,
    Io::Family: Read<Metadata = ()> + Write<(), Report = ()> + Flush,
    <Io::Family as Read>::Error: std::error::Error + 'static,
    <Io::Family as Write<()>>::Error: std::error::Error + 'static,
    <Io::Family as Flush>::Error: std::error::Error + 'static,
{
    let mut server = ServerConnection::new(io);

    // Exchange 1: Send 103 Early Hints, then 100 Continue, drain chunked body + trailers.
    let req = server.read_request().await?.ok_or("unexpected EOF")?;
    assert!(req.expect_continue && req.body == Body::Chunked);

    let mut hints = Fields::new();
    hints.append(parse_field(b"link: </main>")?);
    server.send_response(ResponseHead::<Http1> { control: StatusCode::new(103)?, fields: hints }).await?;
    server.send_continue().await?;

    while !matches!(server.read_body().await?, BodyEvent::End) {}

    let mut resp_fields = Fields::new();
    resp_fields.append(parse_field(b"transfer-encoding: chunked")?);
    let mut trailer = Fields::new();
    trailer.append(parse_field(b"x-check: yes")?);
    server.send_response(ResponseHead::<Http1> { control: StatusCode::new(200)?, fields: resp_fields }).await?;
    server.write_body(b"def").await?;
    server.finish_body(&trailer).await?;
    assert!(server.is_reusable());

    // Exchange 2: Fixed Content-Length reply on the reused connection.
    let _req2 = server.read_request().await?.ok_or("unexpected EOF")?;
    let mut ok_fields = Fields::new();
    ok_fields.append(parse_field(b"content-length: 2")?);
    server.send_response(ResponseHead::<Http1> { control: StatusCode::new(200)?, fields: ok_fields }).await?;
    server.write_body(b"ok").await?;
    server.finish_body(&Fields::new()).await?;

    Ok(server.into_parts().io)
}
```

## Request-smuggling defenses and limits

`kyouko` rejects ambiguous HTTP/1.x framing by default:

- Requires CRLF line endings;
- Rejects leading empty lines, `obs-fold` line continuations, whitespace before colons, conflicting `Content-Length` values, and combined `Transfer-Encoding` + `Content-Length`;
- Default `Limits` cap individual lines at **8 KiB**, head/trailer sections at **64 KiB**, field lines at **100** per section, and chunk extensions at **4 KiB**.

## Failure, upgrades, and shutdown

- **Connection reuse**: Always check `is_reusable()` before issuing another request on the same connection.
- **Upgrades and tunnels**: For `CONNECT` tunnels or `101 Switching Protocols`, call `into_upgraded()` (`UpgradedIo`) so any already-prefetched bytes after the HTTP head are preserved for the upgraded protocol.
- **Clean TLS teardown**: Recover the underlying stream with `into_parts().io` and call `tls.shutdown().await?` to send TLS `close_notify`.
- **HTTP/1.0 and `Expect` timeouts**: Use `continue_after_timeout()` when talking to servers that never send `100 Continue`, while still handling late `100 Continue` responses cleanly.

## Reference

- **Related guides**: [TLS 1.3 (`kasen`)](/docs/0.1-alpha/guides/tls/), [HTTP/2 & HPACK (`kosuzu`)](/docs/0.1-alpha/guides/http/http2/)
- **Source files**: [`kyouko/crates/kyouko_connection/tests/exchanges.rs`](https://github.com/opengensokyonet/kyouko/blob/main/crates/kyouko_connection/tests/exchanges.rs) & [`https.rs`](https://github.com/opengensokyonet/kyouko/blob/main/crates/kyouko_connection/tests/https.rs)
