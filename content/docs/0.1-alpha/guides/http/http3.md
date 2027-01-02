---
title: "HTTP/3 & QPACK (hatate)"
linkTitle: "HTTP/3 & QPACK (hatate)"
weight: 40
toc: true
aliases:
  - /docs/guides/http/http3/
params:
  docsCrates:
    - hatate
    - iku
    - sakuya
    - kasen
    - nitori
---

## What you will build

Understand how QPACK's out-of-band dynamic table differs from HPACK, round-trip a QPACK static field line, compose HTTP/3 extensions statically with `hatate_connection::composition!`, and run an HTTP/3 request/response server loop over an established `sakuya` QUIC layer.

## Requirements

- [hatate](https://github.com/opengensokyonet/hatate) `0.1.0-alpha.1` provides eleven packages. Ten support `no_std + alloc` with defaults off. The `hatate_quic_sakuya` adapter requires `std`.
- **Toolchain**: Nightly Rust (`nightly-2026-12-22`, Rust 2024 edition).
- **Runtime model**: `hatate_quic_sakuya::LayerAdapter` wraps an established `sakuya` layer; `hatate_connection::ConnectionDriver` **must be polled concurrently** with request tasks (as well as the underlying `sakuya` connection and `kasen_handshake` tasks).

## 1. How QPACK differs from HPACK

Because HTTP/3 runs over independent QUIC streams that can arrive out of order, QPACK (RFC 9204) cannot update a shared dynamic table synchronously inside request streams the way HPACK does in HTTP/2:

- **Out-of-band table updates:** HPACK mutates its table inline inside `HEADERS` blocks in strict TCP order. QPACK sends table mutations out-of-band on two critical unidirectional streams—the encoder stream (`0x02`) and decoder stream (`0x03`).
- **Stream-independent resolution:** HPACK relies on implicit FIFO ordering across one byte stream. Every QPACK field section begins with a `SectionPrefix` carrying `Required Insert Count` and `Base` so dynamic indices resolve independently of stream arrival order.
- **Blocked streams:** A QPACK field section whose `Required Insert Count` exceeds the decoder's current insert count is **blocked** until encoder instructions arrive (if the encoder stream fails or closes, blocked requests terminate with `QPACK_ENCODER_STREAM_ERROR` or `H3_CLOSED_CRITICAL_STREAM`).
- **Non-blocking encoder policy in `hatate`:** Unlike HPACK (which indexes eligible literals on block 1 and immediately references them on block 2), `hatate`'s QPACK encoder **only references dynamic entries already acknowledged** by the peer on the decoder stream, preventing blocked streams on peer decoders ([`qpack_encoder_outstanding.rs`](https://github.com/opengensokyonet/hatate/blob/main/crates/hatate_connection/tests/qpack_encoder_outstanding.rs#L233-L247)). On `:method: GET`, `x-custom-header`, and `authorization` (`Never`), QPACK emits static index `0xd1` for `:method: GET`, sends a literal on request 1 while writing an insert instruction on the encoder stream, and switches request 2 to a dynamic reference (`Required Insert Count > 0`) only after decoder acknowledgement—never indexing `authorization`.

### Runnable example: QPACK static field-line round-trip

> **Example type: Runnable example** — decoding and re-encoding a QPACK static-table field line while preserving exact wire representation ([source: `hatate_qpack/src/lib.rs`](https://github.com/opengensokyonet/hatate/blob/main/crates/hatate_qpack/src/lib.rs#L10-L24)). Uses `hatate_qpack` from crates.io. Run with `cargo run` (exits 0 and prints `qpack static roundtrip ok`).

```toml
[dependencies]
bytes = "1"
hatate_qpack = "0.1.0-alpha.1"
```

```rust
use bytes::BytesMut;
use hatate_qpack::field_line::{FieldLine, TableIndex, read_field_line, write_field_line};

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let mut input = &[0xd1, 0x10][..];
    let line: FieldLine<&[u8], BytesMut> = read_field_line(&mut input, 4096)?;
    assert_eq!(input, &[0x10]);
    if let FieldLine::Indexed { index: TableIndex::Static { index } } = &line {
        let entry = index.value().entry();
        assert_eq!(entry.name, b":method");
        assert_eq!(entry.value, b"GET");
    }
    let mut output = Vec::new();
    write_field_line(&mut output, line)?;
    assert_eq!(output, [0xd1]);
    println!("qpack static roundtrip ok");
    Ok(())
}
```

## 2. HTTP/3 server loop and standard request construction

The HTTP/3 state lives in `ConnectionCore`. Its `DriverHost` allows one polling claim. Call `ConnectionDriver::new` before `ConnectionHandle::new`. The [interop results](/docs/0.1-alpha/interop-and-verification/#hatate-peer-results) cover exchanges with `quic-go`, `aioquic` and `curl`.

Add the connection and adapter packages for the following integration excerpt. The host also supplies its QUIC composition and Tokio runtime.

```toml
[dependencies]
hatate_connection = "0.1.0-alpha.1"
hatate_connection_extended_connect = "0.1.0-alpha.1"
hatate_connection_datagram = "0.1.0-alpha.1"
hatate_connection_web_transport = "0.1.0-alpha.1"
hatate_quic_sakuya = "0.1.0-alpha.1"
hatate_wire = "0.1.0-alpha.1"
iku_pseudo_headers = "0.1.0-alpha.2"
iku_semantics = "0.1.0-alpha.2"
iku_uri = "0.1.0-alpha.2"
sakuya_connection = "0.1.0-alpha.2"
nitori_hetero = "0.1.0-alpha.3"
```

Compose HTTP/3 extensions statically via `hatate_connection::composition!` and poll `ConnectionDriver` concurrently with `http.accept_request()` and per-request tasks inside `tokio::select!`.

On the client side, `RequestPseudoHeaders::Standard` takes `path: WithIndexing<PathAndQuery<_>>` directly—define a **generic helper function** `fn allow<T>(value: T) -> WithIndexing<T>` (not a closure, which would lock onto the first field's type) and pass `allow(path_and_query)` without an extra wrapper enum ([`hatate/verification/h3-interop/src/client/fetch.rs`](https://github.com/opengensokyonet/hatate/blob/main/verification/h3-interop/src/client/fetch.rs#L132-L144)).

> **Example type: Integration excerpt** — assumes an established `sakuya` layer `layer` (with QUIC `max_datagram_frame_size` advertised and, for `draft-ietf-webtrans-http3-17`, `sakuya_connection_reset_stream_at` enabled), a `tokio::task::LocalSet` (required by `JoinSet::spawn_local`), the server listener `port` (used by Origin validation in `request`), a shutdown channel `stop`, and the host's per-request handler `async fn request(http: Handle<HttpServer>, mut stream: Request, port: u16) -> Result<(), Box<dyn std::error::Error>>`. Host type aliases and full implementations live in [`browser_interop/quic.rs:244-247`](https://github.com/opengensokyonet/hatate/blob/main/crates/hatate_quic_sakuya/examples/browser_interop/quic.rs#L244-L247) and [`browser_interop/http.rs:30-110,146-235`](https://github.com/opengensokyonet/hatate/blob/main/crates/hatate_quic_sakuya/examples/browser_interop/http.rs#L30-L110).

```rust
use hatate_connection::{
    ConnectionConfig, ConnectionCore, ConnectionDriver, ConnectionHandle, Http, LayerChoices, PseudoHeaders,
    ReceiveEnd, SendEnd, Server, protocol::PartLocals,
    quic::BidirectionalStream,
};
use hatate_quic_sakuya::{DatagramHandles, LayerAdapter};
use hatate_wire::{Role, error_code::ErrorCode};
use iku_pseudo_headers::RequestPseudoHeaders;
use iku_semantics::{
    field::{FieldIndexing, FieldSection, WithIndexing},
    method::Method,
};
use iku_uri::{Authority, PathAndQuery, Scheme};
use sakuya_connection::{
    connection_driver::Connection as QuicConnection,
    v1::application_handles::established_layer::EstablishedLayerHandle,
};
use std::{sync::{Arc, Mutex}, time::Duration};
use tokio::{sync::watch, task::JoinSet, time::timeout};

// Host type aliases from `browser_interop/{quic.rs:244-247, http.rs:30-74}`:
// `ServerComposition` is the host's `sakuya_connection::composition!` server type.
type SharedQuic<C> = Arc<Mutex<QuicConnection<C>>>;
pub type Established<C> = EstablishedLayerHandle<SharedQuic<C>>;
type Layer<C> = LayerAdapter<Established<C>, DatagramHandles<Established<C>>>;
pub type Shared<C> = Arc<Mutex<ConnectionCore<C>>>;
pub type Handle<C> = ConnectionHandle<Shared<C>>;
type Request = BidirectionalStream<
    ReceiveEnd<Shared<HttpServer>, Server>,
    SendEnd<Shared<HttpServer>, Server>,
>;

pub struct HttpServer;
hatate_connection::composition!(
    impl for HttpServer: LayerChoices<Layer<ServerComposition>>, [
        Http,
        hatate_connection_extended_connect::Part,
        hatate_connection_datagram::Part,
        hatate_connection_web_transport::Part,
    ]
);

// Generic helper (a closure would fix its parameter type on first call and fail to compile).
fn allow<T>(value: T) -> WithIndexing<T> {
    WithIndexing {
        value,
        indexing: FieldIndexing::Allow,
    }
}

// Client request head: `path` takes `WithIndexing<PathAndQuery>` directly.
fn build_h3_get(authority: Authority, path: PathAndQuery) -> hatate_connection::Headers {
    hatate_connection::Headers {
        pseudo: PseudoHeaders::Request(RequestPseudoHeaders::Standard {
            method: allow(Method::GET),
            scheme: allow(Scheme::HTTPS),
            authority: Some(allow(authority)),
            path: allow(path),
        }),
        fields: FieldSection::new(),
    }
}

fn report_task(
    scope: &str,
    outcome: Result<Result<(), Box<dyn std::error::Error>>, tokio::task::JoinError>,
) {
    match outcome {
        Ok(Ok(())) => {}
        Ok(Err(error)) => eprintln!("[{scope}] error={error:?}"),
        Err(join_err) => eprintln!("[{scope}] task failed: {join_err}"),
    }
}

// Host-provided per-request handler (full implementation in `browser_interop/http.rs:146-238`,
// using `port` to verify the browser Origin for WebTransport Extended CONNECT).
// async fn request(
//     http: Handle<HttpServer>,
//     mut stream: Request,
//     port: u16,
// ) -> Result<(), Box<dyn std::error::Error>> { ... }

// Server loop: poll HTTP/3 ConnectionDriver concurrently with request tasks.
async fn serve_h3(
    layer: Established<ServerComposition>,
    port: u16,
    mut stop: watch::Receiver<bool>,
) -> Result<(), Box<dyn std::error::Error>> {
    let shared = Arc::new(Mutex::new(ConnectionCore::<HttpServer>::with_settings(
        LayerAdapter::try_with_datagrams(layer)?,
        Role::Server,
        ConnectionConfig::default(),
        PartLocals(nitori_hetero::list![
            (),
            hatate_connection_extended_connect::Settings::enabled(),
            hatate_connection_datagram::Config::enabled(),
            hatate_connection_web_transport::Config::enabled(),
        ]),
    )?));
    let driver = ConnectionDriver::new(shared.clone())?;
    let http = ConnectionHandle::new(shared)?;
    let mut tasks = JoinSet::new();
    tokio::pin!(driver);

    loop {
        tokio::select! {
            end = &mut driver => {
                println!("[h3] ended: {end:?}");
                break;
            }
            _ = stop.changed() => {
                http.close(ErrorCode::H3_NO_ERROR)?;
                match timeout(Duration::from_secs(1), driver).await {
                    Ok(end) => println!("[h3] closed cleanly: {end:?}"),
                    Err(_) => return Err("HTTP/3 driver timed out after close".into()),
                }
                break;
            }
            Some(result) = tasks.join_next() => report_task("request", result),
            next = http.accept_request(), if tasks.len() < 16 => {
                tasks.spawn_local(request(http.clone(), next?, port));
            }
        }
    }
    Ok(())
}
```

## Critical streams, shutdown, and extensions

- **Critical streams & staged framing**: HTTP/3 control, QPACK encoder, and QPACK decoder streams are critical unidirectional streams. HTTP/3 frames and capsules use [`nitori_codec`](/docs/0.1-alpha/nitori/codecs/) staged decoding so headers can be validated before reading or skipping bounded payloads.
- **Graceful draining vs. immediate close**: `hatate_connection::ConnectionHandle` separates the two ([`hatate_connection/src/handle.rs`](https://github.com/opengensokyonet/hatate/blob/main/crates/hatate_connection/src/handle.rs#L345-L388)):
  - Call **`http.send_goaway(id)?`** to send an HTTP/3 `GOAWAY` frame on the control stream, turning away new requests at or above `id` with `H3_REQUEST_REJECTED` while allowing already-dispatched requests to drain.
  - Call **`http.close(ErrorCode::H3_NO_ERROR)?`** to close the underlying connection layer immediately with the application error code (`ConnectionEnd::Closed`) and give `ConnectionDriver` a bounded timeout to finish teardown.
- **Extensions and omissions**: Supports optional 0-RTT requests, RFC 9220 Extended CONNECT, and RFC 9297 HTTP Datagrams. HTTP/3 server push is intentionally omitted.

## Reference

- **Next layer**: [WebTransport over HTTP/3 (`hatate`)](/docs/0.1-alpha/guides/webtransport/)
- **Underlying transport**: [QUIC Transport (`sakuya`)](/docs/0.1-alpha/guides/quic/)
- **Source files**: [`hatate/crates/hatate_qpack/src/lib.rs`](https://github.com/opengensokyonet/hatate/blob/main/crates/hatate_qpack/src/lib.rs), [`hatate_connection/tests/qpack.rs`](https://github.com/opengensokyonet/hatate/blob/main/crates/hatate_connection/tests/qpack.rs), & [`browser_interop/http.rs`](https://github.com/opengensokyonet/hatate/blob/main/crates/hatate_quic_sakuya/examples/browser_interop/http.rs)
