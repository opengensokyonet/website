---
title: "HTTP & WebTransport (iku, kyouko, kosuzu, hatate)"
linkTitle: "HTTP & WebTransport"
weight: 40
toc: true
aliases:
  - /docs/crates/http-stack/
  - /docs/guides/http-and-webtransport/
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

## What you will build

This guide walks through the full HTTP stack—one version-independent foundation plus three protocol engines—using real, observable exchanges at every layer:

1. **Shared HTTP semantics & capsules (`iku`)**: Validate a request URI, canonicalize repeated `Content-Length` headers, update an RFC 9218 `Priority` dictionary, and forward an RFC 9297 capsule verbatim without altering its wire encoding width.
2. **HTTP/1.1 (`kyouko`)**: Run a persistent HTTP/1.1 exchange with `Expect: 100-continue`, `103 Early Hints`, chunked trailers, connection reuse, and HTTPS over `kasen_record`.
3. **HTTP/2 & HPACK (`kosuzu`)**: Compress repeated headers with `Never`-indexed secrets, multiplex slow and fast streams concurrently over `kasen_record` while polling `SharedConnectionDriver`, handle `Control::Trailers`, and drain cleanly on `GOAWAY`.
4. **HTTP/3 & QPACK (`hatate`)**: Understand how QPACK differs from HPACK (Required Insert Count, Base, blocked streams, critical instruction streams, and non-blocking acknowledged-entry encoding) and run an HTTP/3 request/response server over `sakuya`.
5. **WebTransport over HTTP/3 (`hatate_connection_web_transport`)**: Complete the full nine-step WebTransport integration—QUIC DATAGRAM & `RESET_STREAM_AT` prerequisites, HTTP/3 settings, Extended CONNECT admission, concurrent HTTP/3 + `SessionDriver` polling, bidirectional/unidirectional streams, datagrams, session capsules, and graceful close.

## Requirements

All protocol cores are `#![forbid(unsafe_code)]` and build with `no_std + alloc` on Nightly Rust (`nightly-2026-12-22`, Rust 2024 edition).

| Layer | Repository | Package layout | Availability & defaults |
| --- | --- | --- | --- |
| **Shared semantics** | [github.com/opengensokyonet/iku](https://github.com/opengensokyonet/iku) | Nine protocol subcrates on Git `main` (`no_std + alloc`); upcoming `iku` umbrella crate | Subcrates on Git `main`; `iku 0.1.0-alpha.1` upcoming (`default = ["uri", "semantics", "pseudo-headers", "field-coding", "structured-fields"]`; opt-in `extended-connect`, `capsule`, `web-transport`, `full`) |
| **HTTP/1.0 & HTTP/1.1** | [github.com/opengensokyonet/kyouko](https://github.com/opengensokyonet/kyouko) | Two protocol subcrates on Git `main` (`kyouko_wire`, `kyouko_connection`, `no_std + alloc`); upcoming `kyouko` umbrella crate | Subcrates on Git `main`; `kyouko 0.1.0-alpha.1` upcoming (`default = ["wire", "connection"]`) |
| **HTTP/2 & HPACK** | [github.com/opengensokyonet/kosuzu](https://github.com/opengensokyonet/kosuzu) | Three protocol subcrates on Git `main` (`kosuzu_wire`, `kosuzu_hpack`, `kosuzu_connection`, `no_std + alloc`, opt-in `std`); upcoming `kosuzu` umbrella crate | Subcrates on Git `main`; `kosuzu 0.1.0-alpha.1` upcoming (`default = ["wire", "hpack", "connection"]`) |
| **HTTP/3, QPACK & WebTransport** | [github.com/opengensokyonet/hatate](https://github.com/opengensokyonet/hatate) | Ten `no_std + alloc` protocol subcrates and the `std` `hatate_quic_sakuya` adapter on Git `main`; planned `hatate` umbrella crate | Subcrates on Git `main`; `hatate 0.1.0-alpha.1` planned |

## Connection model

Every HTTP version shares the checked value types from `iku`, while their runtime task ownership matches the underlying transport:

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

- **HTTP/1.1 (`kyouko`)**: One request/response exchange at a time; `ClientConnection` / `ServerConnection` owns the `nitori_io` stream directly and requires no separate background driver task.
- **HTTP/2 (`kosuzu`)**: One `SharedConnectionDriver` owns the duplex stream (borrowing `&mut TlsStream` or owning it) and **must be polled concurrently** with `ConnectionHandle` stream tasks.
- **HTTP/3 (`hatate`)**: `hatate_quic_sakuya::LayerAdapter` wraps an established `sakuya` layer; `hatate_connection::SharedConnectionDriver` **must be polled concurrently** with request tasks (and the underlying `sakuya` connection and `kasen_handshake` tasks).
- **WebTransport (`hatate_connection_web_transport`)**: Declaring and establishing a session returns `RunningSession { session, driver, reader, writer }`. You **must continuously poll `SessionDriver`** alongside the HTTP/3 connection driver, capsule `reader`, and stream/datagram tasks—even when neither application direction currently needs to read or write.

## Working example

### 1. Shared HTTP semantics, Priority update, and verbatim Capsule forwarding (`iku`)

Here one request flows through URI validation, duplicate `Content-Length` canonicalization, RFC 9218 `Priority` modification (`u=3, i` → `u=1, i`), and RFC 9297 capsule forwarding that preserves non-shortest VarInt widths while leaving the next capsule header (`[6, 0]`) untouched in the input slice.

**Runnable example** — adapted from [`iku/crates/iku_semantics/README.md`](https://github.com/opengensokyonet/iku) and [`iku/crates/iku_capsule/src/lib.rs`](https://github.com/opengensokyonet/iku/blob/main/crates/iku_capsule/src/lib.rs#L47-L63). The `Cargo.toml` below targets the upcoming `iku 0.1.0-alpha.1` umbrella release (not yet published on `crates.io` or merged to Git `main`); on current Git `main`, depend on `iku_uri`, `iku_semantics`, `iku_structured_fields`, and `iku_capsule` from `https://github.com/opengensokyonet/iku` (with `nitori_codec` aligned to the same Git revision) and replace `iku::<mod>` with `iku_<mod>`. Run with `cargo run` (exits 0 and prints `iku checks passed`):

```toml
[dependencies]
# Upcoming 0.1.0-alpha.1 umbrella crate (see note above for Git `main` subcrates).
iku = { version = "0.1.0-alpha.1", features = ["capsule"] }
nitori_codec = "0.1.0-alpha.2"
```

```rust
use iku::capsule::{Capsule, CapsuleType};
use iku::semantics::{
    content_length::{ContentLength, ContentLengthKey},
    field::{FieldIndexing, FieldLine, FieldName, FieldSection, FieldValue, ReadField, SetField},
};
use iku::structured_fields::{BareItem, Dictionary, Integer, Item, Key};
use iku::uri::{Authority, PathAndQuery, Scheme};
use nitori_codec::prelude::*;

fn main() -> Result<(), Box<dyn std::error::Error>> {
    // 1. Validate URI components (case-normalizes scheme, rejects userinfo).
    let scheme = Scheme::from_static("HtTpS")?;
    let authority = Authority::new(b"Example.ORG:443")?;
    let implicit = Authority::new(b"example.org")?;
    let target = PathAndQuery::from_static("/v1/upload?part=1")?;
    assert!(authority.eq_normalized(&implicit, &scheme));
    assert!(Authority::new(b"user@example.org").is_err());
    assert_eq!(target.path(), b"/v1/upload");

    // 2. Validate repeated Content-Length and preserve Never indexing on Authorization.
    let mut fields: FieldSection = FieldSection::new();
    fields.append(FieldLine::with_default_indexing(
        FieldName::CONTENT_LENGTH,
        FieldValue::from_static("42, 42")?,
    ));
    fields.append(FieldLine::with_default_indexing(
        FieldName::AUTHORIZATION,
        FieldValue::from_static("Bearer opaque")?,
    ));
    assert_eq!(fields.read_field(ContentLengthKey)?, Some(ContentLength::new(42)));
    assert_eq!(FieldIndexing::default_for(&FieldName::AUTHORIZATION), FieldIndexing::Never);
    // Replace duplicate Content-Length values with one canonical line before forwarding:
    let Ok(()) = fields.set_field(ContentLengthKey, ContentLength::new(42));

    // 3. Parse RFC 9218 Priority (u=3, i) and raise urgency to u=1.
    let raw_priority = FieldValue::from_static("u=3, i")?;
    let mut priority = Dictionary::from_field_value(&raw_priority)?;
    priority.insert(
        Key::from_static("u")?,
        Item::new(BareItem::Integer(Integer::new(1)?)).into(),
    );
    assert_eq!(priority.to_field_value().expect("non-empty").as_bytes(), b"u=1, i");

    // 4. Decode one RFC 9297 capsule with non-shortest widths, leaving the next header [6, 0] intact.
    let wire: &[u8] = &[0x40, 5, 0x40, 2, 8, 9, 6, 0];
    let mut input = wire;
    let capsule = input.sync_decode_unpin::<Capsule<CapsuleType, [u8; 2]>>()?;
    assert_eq!(capsule.payload, [8, 9]);
    assert_eq!(input, &[6, 0]);

    // Forwarding verbatim keeps original widths; constructing fresh uses shortest widths.
    let mut forwarded = Vec::new();
    forwarded.sync_encode_unpin(capsule)?;
    assert_eq!(forwarded, &wire[..6]);

    let mut shortest = Vec::new();
    let fresh = Capsule::new(capsule.header.capsule_type(), capsule.payload)?;
    shortest.sync_encode_unpin(fresh)?;
    assert_eq!(shortest, [5, 2, 8, 9]);

    println!("iku checks passed");
    Ok(())
}
```

### 2. HTTP/1.1 with `103`, `100-continue`, chunked trailers, and reuse (`kyouko`)

Generic HTTP/1.1 helpers over `nitori_io` must bound the associated I/O error types (`Read::Error`, `Write::Error`, `Flush::Error`) with `std::error::Error + 'static` when converting into `Box<dyn std::error::Error>`, and client and server tasks must run concurrently on any bounded transport.

**Integration excerpt** — requires `iku_semantics`, `kyouko`, `nitori_call`, and `nitori_io`. Run `run_http1_client` and `run_http1_server` concurrently (e.g., via `tokio::try_join!`) over a TCP stream or `kasen_record::TlsStream`. Full tests live in [`kyouko/crates/kyouko_connection/tests/exchanges.rs`](https://github.com/opengensokyonet/kyouko/blob/main/crates/kyouko_connection/tests/exchanges.rs#L128-L181) and [`kyouko/crates/kyouko_connection/tests/https.rs`](https://github.com/opengensokyonet/kyouko/blob/main/crates/kyouko_connection/tests/https.rs#L364-L442):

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

### 3. HTTP/2 & HPACK (`kosuzu`)

#### HPACK dynamic table reuse and `Never` indexing

Keep one `Encoder` and one `Decoder` per HTTP/2 connection. Encoding the same business headers twice compresses the repeated non-sensitive header via the dynamic table (`second_block.len() < first_block.len()`) while preserving `FieldIndexing::Never` on `authorization`.

**Runnable example** — targets the upcoming `kosuzu 0.1.0-alpha.1` umbrella release (not yet published on `crates.io` or merged to Git `main`); on current Git `main`, depend on `kosuzu_hpack` from `https://github.com/opengensokyonet/kosuzu` and pin `iku_semantics` to the exact revision locked in `kosuzu/Cargo.toml` (`rev = "767abe5cab29cdad329afb52e24634ff0c9be139"`) so both crates share one `FieldIndexing` type, replacing `kosuzu::hpack` with `kosuzu_hpack`. Run with `cargo run` (exits 0 and prints the encoded block sizes):

```toml
[dependencies]
# Upcoming 0.1.0-alpha.1 umbrella crate (see note above for Git `main` subcrates).
kosuzu = "0.1.0-alpha.1"
iku_semantics = "0.1.0-alpha.1"
```

```rust
use iku_semantics::field::FieldIndexing;
use kosuzu::hpack::{Decoder, Encoder, Field};

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let mut encoder = Encoder::new(4096);
    let mut decoder = Decoder::new(4096, 8192);
    let fields = [
        Field::new(b":method", b"GET", FieldIndexing::Allow),
        Field::new(b"x-custom-header", b"repeated-header-value-0123456789", FieldIndexing::Allow),
        Field::new(b"authorization", b"opaque", FieldIndexing::Never),
    ];

    let mut first_block = Vec::new();
    encoder.encode(&fields, &mut first_block)?;
    let mut second_block = Vec::new();
    encoder.encode(&fields, &mut second_block)?;
    assert!(second_block.len() < first_block.len());

    // Consume decoded fields in wire order across both blocks.
    for block in [first_block.as_slice(), second_block.as_slice()] {
        for field in decoder.decode(block) {
            let field = field?;
            if field.name == "authorization" {
                assert_eq!(field.indexing, FieldIndexing::Never);
            }
        }
    }

    println!("hpack ok: first={} bytes, second={} bytes", first_block.len(), second_block.len());
    Ok(())
}
```

#### Multiplexed HTTP/2 streams, trailers, and `GOAWAY` draining

Notice four API details in `kosuzu_connection`:

- **Concurrent driver polling**: `SharedConnectionDriver` must be polled concurrently with your application task (e.g., `futures_util::future::join(driver, app_task)`).
- **Owned `Field<Bytes>` on `send_headers`**: `SendEnd::send_headers` takes `&[Field]` (which defaults to `Field<Bytes>`), whereas `Field::new` creates borrowed `Field<&[u8]>`.
- **Trailers arrive as `Event::Headers` with `Control::Trailers`**: `kosuzu_connection::Event` has only `Headers(Box<Headers>)` and `Data(Vec<u8>)`; trailers are distinguished by `Control::Trailers` ([`kosuzu_connection/src/state.rs`](https://github.com/opengensokyonet/kosuzu/blob/main/crates/kosuzu_connection/src/state.rs#L80-L85), [`message.rs`](https://github.com/opengensokyonet/kosuzu/blob/main/crates/kosuzu_connection/src/message.rs#L40-L49)).
- **Explicit `RequestControl` trait import**: Import `iku_semantics::head::RequestControl` to call `req.method()`.

**Integration excerpt** — shows a fast stream completing ahead of a slow stream, a synchronizing `done` request that triggers server `GOAWAY`, `OpenRequestError::Draining` once the client observes `peer_goaway()`, and clean draining of `slow` over `kasen_record::TlsStream` (`tls`). Full client and server loopback test lives in [`kosuzu/crates/kosuzu_connection/tests/https2/exchange.rs`](https://github.com/opengensokyonet/kosuzu/blob/main/crates/kosuzu_connection/tests/https2/exchange.rs#L143-L205):

```rust
use bytes::Bytes;
use futures_util::future::join;
use iku_semantics::{field::FieldIndexing, head::RequestControl, method::Method};
use kosuzu::connection::{
    ConnectionDriver, ConnectionHandle, Control, Event, OpenRequestError, SharedConnectionDriver,
};
use kosuzu::hpack::Field;
use kosuzu::wire::Role;
use std::{cell::RefCell, rc::Rc};

fn owned_field(name: &'static [u8], value: &'static [u8]) -> Field {
    Field {
        name: Bytes::from_static(name),
        value: Bytes::from_static(value),
        indexing: FieldIndexing::Allow,
    }
}

fn request_fields(method: &'static [u8]) -> [Field; 4] {
    [
        owned_field(b":method", method),
        owned_field(b":scheme", b"https"),
        owned_field(b":authority", b"localhost"),
        owned_field(b":path", b"/"),
    ]
}

// Client side: borrow `&mut tls` until the HTTP/2 driver finishes, then send TLS close_notify.
let cell = Rc::new(RefCell::new(ConnectionDriver::with_part(
    Role::Client,
    &mut tls,
    (),
)));
let driver = SharedConnectionDriver::new(cell.clone())?;
let client = ConnectionHandle::new(cell);

let client_work = async {
    let result: Result<(), Box<dyn std::error::Error>> = async {
        let post = request_fields(b"POST");

        // 1. Start a slow 100 KB upload and a fast 90 KB upload concurrently.
        let mut slow = client.open_request().await?;
        slow.send.send_headers(&post, false).await?;
        slow.send.send_data(&vec![3; 100_000], true).await?;

        let mut fast = client.open_request().await?;
        fast.send.send_headers(&post, false).await?;
        fast.send.send_data(&vec![4; 90_000], true).await?;

        // 2. Fast stream finishes first; check final (non-1xx) status and handle trailers.
        let mut fast_status = None;
        while let Some(event) = fast.receive.receive().await? {
            match event {
                Event::Headers(head) => match &head.control {
                    Control::Response(status) if status.value.get() >= 200 => {
                        fast_status = Some(status.value.get());
                    }
                    Control::Response(_) => {}
                    Control::Trailers => { /* inspect head.fields trailers */ }
                    _ => {}
                },
                Event::Data(_chunk) => {}
            }
        }
        assert_eq!(fast_status, Some(200));

        // 3. Send a synchronizing `done` request. The server accepts `done`, calls
        //    `server.send_goaway()?`, and replies 200 on `done`, guaranteeing the client
        //    has observed GOAWAY before asserting `OpenRequestError::Draining`.
        let mut done = client.open_request().await?;
        done.send.send_headers(&request_fields(b"GET"), true).await?;
        while let Some(_event) = done.receive.receive().await? {}
        assert_eq!(
            client.peer_goaway().ok_or("missing peer GOAWAY")?.last_stream_id,
            done.receive.id()
        );

        // 4. New requests now fail with Draining while in-flight `slow` completes cleanly.
        assert!(matches!(client.open_request().await, Err(OpenRequestError::Draining)));
        while let Some(_event) = slow.receive.receive().await? {}
        Ok(())
    }
    .await;

    // On early error, streams dropped above are abandoned; initiate GOAWAY so `driver`
    // drains and exits rather than leaving `join(driver, client_work)` hung.
    if result.is_err() {
        let _ = client.send_goaway();
    }
    result
};

// Matching server sequence (`kosuzu_connection/tests/https2/exchange.rs:182-205`):
//   1. Accept `slow` and `fast`, inspecting `Control::Request(req)` via `RequestControl` (`req.method() == &Method::POST`).
//   2. Drain and answer `fast` completely before reading `slow`.
//   3. Accept `done` (`GET`), call `server.send_goaway()?`, then reply 200 on `done`.
//   4. Drain `slow` and send its final response so both drivers finish draining cleanly.

let (driver_end, app_res) = join(driver, client_work).await;
app_res?;
driver_end?;
drop(client);
tls.shutdown().await?;
```

### 4. HTTP/3 & QPACK (`hatate`)

#### QPACK vs. HPACK

Because HTTP/3 runs over independent QUIC streams that can arrive out of order, QPACK (RFC 9204) cannot update a shared dynamic table synchronously inside request streams the way HPACK does in HTTP/2:

| Mechanism | HPACK (`kosuzu_hpack`, HTTP/2) | QPACK (`hatate_qpack`, HTTP/3) |
| --- | --- | --- |
| **Table updates** | Inline inside `HEADERS` blocks in strict TCP order. | Sent out-of-band on two critical unidirectional streams: encoder stream (`0x02`) and decoder stream (`0x03`). |
| **Ordering & synchronization** | Implicit FIFO ordering across the single byte stream. | Every field section starts with a `SectionPrefix` carrying `Required Insert Count` and `Base` to resolve dynamic indices independently of stream arrival order. |
| **Blocked streams** | Not applicable (TCP head-of-line blocks all frames). | A field section whose `Required Insert Count` exceeds the decoder's current table count is **blocked** until encoder instructions arrive (or the encoder stream fails, which terminates all blocked requests with `QPACK_ENCODER_STREAM_ERROR` or `H3_CLOSED_CRITICAL_STREAM`). |
| **Encoder blocking policy in this stack** | Immediately indexes eligible literals into the dynamic table on the first block. | `hatate`'s encoder **only references dynamic entries already acknowledged** by the peer on the decoder stream, avoiding blocked streams on peer decoders ([`qpack_encoder_outstanding.rs`](https://github.com/opengensokyonet/hatate/blob/main/crates/hatate_connection/tests/qpack_encoder_outstanding.rs#L233-L247)). |

On the same business headers (`:method: GET`, `x-custom-header`, `authorization` with `Never`):
- **HPACK** emits a literal + dynamic insert on request 1 and immediately shrinks request 2 on the very next frame.
- **QPACK** emits static-table index `0xd1` for `:method: GET`, sends a literal on request 1 while writing an insert instruction on the encoder stream, and switches request 2 to a dynamic reference (`Required Insert Count > 0`) **only after** the peer's decoder stream acknowledges that insertion—never indexing `authorization` (`Never`).

**Runnable example** — decoding and re-encoding a QPACK static-table field line while preserving exact wire representation ([source: `hatate_qpack/src/lib.rs`](https://github.com/opengensokyonet/hatate/blob/main/crates/hatate_qpack/src/lib.rs#L10-L24)). Uses `hatate_qpack` directly from Git `main` (the `hatate` `0.1.0-alpha.1` umbrella crate is planned). Run with `cargo run` (exits 0 and prints `qpack static roundtrip ok`):

```toml
[dependencies]
bytes = "1"
hatate_qpack = { git = "https://github.com/opengensokyonet/hatate" }
```

```rust
use bytes::BytesMut;
use hatate_qpack::field_line::{FieldLine, TableIndex, read_field_line, write_field_line};

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let mut input = &[0xd1, 0x10][..];
    let line: FieldLine<&[u8], BytesMut> = read_field_line(&mut input, 4096)?;
    assert_eq!(input, &[0x10]);
    if let FieldLine::Indexed { index: TableIndex::Static { index } } = &line {
        assert_eq!(index.value().entry(), (&b":method"[..], &b"GET"[..]));
    }
    let mut output = Vec::new();
    write_field_line(&mut output, line)?;
    assert_eq!(output, [0xd1]);
    println!("qpack static roundtrip ok");
    Ok(())
}
```

#### HTTP/3 server loop and standard request construction

Compose HTTP/3 extensions statically via `hatate_connection::composition!` and poll `SharedConnectionDriver` concurrently with `http.accept_request()` and per-request tasks inside `tokio::select!`.

On the client side, `RequestPseudoHeaders::Standard` takes `path: WithIndexing<PathAndQuery<_>>` directly—define a **generic helper function** `fn allow<T>(value: T) -> WithIndexing<T>` (not a closure, which would lock onto the first field's type) and pass `allow(path_and_query)` without an extra wrapper enum ([`hatate/verification/h3-interop/src/client/fetch.rs`](https://github.com/opengensokyonet/hatate/blob/main/verification/h3-interop/src/client/fetch.rs#L132-L144)).

**Integration excerpt** — assumes an established `sakuya` layer `layer` (with QUIC `max_datagram_frame_size` advertised and, for `draft-ietf-webtrans-http3-17`, `sakuya_connection_reset_stream_at` enabled), a `tokio::task::LocalSet` (required by `JoinSet::spawn_local`), the server listener `port` (used by Origin validation in `request`), a shutdown channel `stop`, and the host's per-request handler `async fn request(http: Handle<HttpServer>, mut stream: Request, port: u16) -> Result<(), Box<dyn std::error::Error>>`. Host type aliases and full implementations live in [`browser_interop/quic.rs:244-247`](https://github.com/opengensokyonet/hatate/blob/main/crates/hatate_quic_sakuya/examples/browser_interop/quic.rs#L244-L247) and [`browser_interop/http.rs:30-110,146-235`](https://github.com/opengensokyonet/hatate/blob/main/crates/hatate_quic_sakuya/examples/browser_interop/http.rs#L30-L110):

```rust
use hatate_connection::{
    ConnectionConfig, ConnectionDriver, ConnectionHandle, Http, LayerChoices, PseudoHeaders,
    ReceiveEnd, SendEnd, Server, SharedConnectionDriver, protocol::PartLocals,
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
    connection_driver::ConnectionDriver as QuicConnectionDriver,
    v1::application_handles::established_layer::EstablishedLayerHandle,
};
use std::{sync::{Arc, Mutex}, time::Duration};
use tokio::{sync::watch, task::JoinSet, time::timeout};

// Host type aliases from `browser_interop/{quic.rs:244-247, http.rs:30-74}`:
// `ServerComposition` is the host's `sakuya_connection::composition!` server type.
type SharedQuic<C> = Arc<Mutex<QuicConnectionDriver<C>>>;
pub type Established<C> = EstablishedLayerHandle<SharedQuic<C>>;
type Layer<C> = LayerAdapter<Established<C>, DatagramHandles<Established<C>>>;
pub type Shared<C> = Arc<Mutex<ConnectionDriver<C>>>;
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

// Server loop: poll HTTP/3 SharedConnectionDriver concurrently with request tasks.
async fn serve_h3(
    layer: Established<ServerComposition>,
    port: u16,
    mut stop: watch::Receiver<bool>,
) -> Result<(), Box<dyn std::error::Error>> {
    let shared = Arc::new(Mutex::new(ConnectionDriver::<HttpServer>::with_settings(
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
    let http = ConnectionHandle::new(shared.clone());
    let driver = SharedConnectionDriver::new(shared);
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

### 5. WebTransport over HTTP/3 (`hatate_connection_web_transport`)

A working WebTransport over HTTP/3 (`draft-ietf-webtrans-http3-17`) integration requires all **nine steps** in order:

1. **QUIC DATAGRAM advertisement**: Advertise a non-zero `max_datagram_frame_size` on the `sakuya` connection (`LayerAdapter::try_with_datagrams` returns `LocalTransportError::DatagramsDisabled` if omitted).
2. **`RESET_STREAM_AT` transport parameter**: Enable `sakuya_connection_reset_stream_at` for `draft-ietf-webtrans-http3-17` so stream resets preserve WebTransport stream headers. (For older browsers speaking draft-02/07, `Session::declare_draft02` provides a server-only fallback using plain resets.)
3. **HTTP/3 settings**: Enable `hatate_connection_extended_connect::Settings::enabled()`, `hatate_connection_datagram::Config::enabled()`, and `hatate_connection_web_transport::Config::enabled()` in `PartLocals` (all default to off).
4. **Receive Extended CONNECT**: Match `PseudoHeaders::Request(Sum2::V1(connect))` on an accepted HTTP/3 request stream.
5. **Check admission conditions**: Validate `:path`, `:protocol` (`webtransport-h3` or `webtransport`), and `Origin` header, and wait for `http.peer_settings(|_| ()).await?`.
6. **Declare the session**: Call `Session::declare(stream)?` (or `Session::declare_draft02(stream)?`) before sending the response, handing exclusive ownership of the CONNECT stream and its datagram context to WebTransport.
7. **Establish the session**: Send a `200` response via `session.write_response(ok).await?` and unpack `Handshake::Established(RunningSession { session, driver, reader, writer })`.
8. **Poll BOTH drivers concurrently**: Keep the HTTP/3 `SharedConnectionDriver` AND the WebTransport `SessionDriver` polled continuously—even when no application read or write is pending ([`session/running.rs`](https://github.com/opengensokyonet/hatate/blob/main/crates/hatate_connection_web_transport/src/session/running.rs#L35-L67)).
9. **Drive streams, datagrams, capsules, and shutdown**: Handle bidirectional/unidirectional streams, unreliable datagrams (binding `mut tx = session.datagram_sender().clone()`), session capsules (importing the **`FinishCapsule`** trait so `capsule.finish()` returns the payload to the driver instead of dropping it), and graceful `CloseSession` shutdown with a bounded drain timeout on `driver`.

**Integration excerpt** — full WebTransport session loop with bounded 4 MiB stream reads, 30 s per-stream timeouts, and explicit task/timeout reporting, adapted directly from [`hatate/crates/hatate_quic_sakuya/examples/browser_interop/wt.rs`](https://github.com/opengensokyonet/hatate/blob/main/crates/hatate_quic_sakuya/examples/browser_interop/wt.rs#L24-L191). Uses `HttpServer`, `Shared`, and `report_task` defined above, and runs inside a `tokio::task::LocalSet` request task while `serve_h3` continues polling the HTTP/3 `SharedConnectionDriver`:

```rust
use bytes::{Buf, Bytes};
use hatate_connection::{Server, quic::BidirectionalStream};
use hatate_connection_web_transport::{
    FinishCapsule, Receive, RunningSession, Send, SessionEvent, SharedSession,
};
use hatate_wire_web_transport::StreamErrorCode;
use iku_web_transport::{ApplicationErrorMessage, CloseSession};
use nitori_io::{
    ReadChunkHostExt, ReceiveItemHostExt,
    calls::{SendHostExt, WriteAllHostExt},
};
use nitori_sync::RefCellSynchronization;
use std::{num::NonZeroUsize, time::Duration};
use tokio::{task::JoinSet, time::timeout};

// Host type aliases & bounds from `browser_interop/wt.rs:24-99`.
const LIMIT: usize = 4 << 20; // 4 MiB per-stream upload cap
type Running = RunningSession<Shared<HttpServer>, Server, RefCellSynchronization>;
type Business = SharedSession<Shared<HttpServer>>;
type Incoming = Receive<Shared<HttpServer>>;

async fn collect(mut stream: Incoming) -> Result<Bytes, Box<dyn std::error::Error>> {
    let mut data = Vec::new();
    while let Some(segment) = stream
        .read_chunk_unpin(NonZeroUsize::new(8192).unwrap())
        .await?
    {
        let mut chunk = segment.chunk;
        if chunk.remaining() > LIMIT - data.len() {
            stream.stop_sending(StreamErrorCode::new(0x18))?;
            return Err("stream exceeds 4 MiB".into());
        }
        data.extend_from_slice(&chunk.copy_to_bytes(chunk.remaining()));
    }
    Ok(data.into())
}

async fn limited(
    task: impl std::future::Future<Output = Result<(), Box<dyn std::error::Error>>>,
) -> Result<(), Box<dyn std::error::Error>> {
    timeout(Duration::from_secs(30), task).await?
}

async fn echo_bidi(
    mut stream: BidirectionalStream<Incoming, Send<Shared<HttpServer>>>,
) -> Result<(), Box<dyn std::error::Error>> {
    let data = collect(stream.receive).await?;
    stream.send.write_all_unpin(&data[..], ()).await?;
    stream.send.finish()?;
    Ok(())
}

async fn echo_uni(session: Business, stream: Incoming) -> Result<(), Box<dyn std::error::Error>> {
    let data = collect(stream).await?;
    let mut out = session.open_unidirectional().await?;
    out.write_all_unpin(&b"uni-echo:"[..], ()).await?;
    out.write_all_unpin(&data[..], ()).await?;
    out.finish()?;
    Ok(())
}

async fn run_webtransport_session(
    running: Running,
) -> Result<(), Box<dyn std::error::Error>> {
    let RunningSession {
        session,
        driver,
        mut reader,
        mut writer,
    } = running;

    // 1. Capsule event loop: MUST call `capsule.finish()` (via imported FinishCapsule trait).
    let incoming_capsules = async {
        loop {
            match reader.next_event().await? {
                SessionEvent::Closed(close) => {
                    println!("peer closed: code={:#x}", close.application_error_code());
                    return Ok::<(), Box<dyn std::error::Error>>(());
                }
                SessionEvent::DrainRequested(_) => println!("peer requested drain"),
                SessionEvent::UninterpretedCapsuleReceived(capsule) => capsule.finish(),
            }
        }
    };

    // 2. Concurrent stream & datagram exchange (note `mut tx` for `sync_send_unpin`).
    let exchange = async {
        let mut tasks = JoinSet::new();
        let mut rx = session.datagram_receiver().clone();
        let mut tx = session.datagram_sender().clone();
        loop {
            let space = tasks.len() < 8;
            tokio::select! {
                Some(end) = tasks.join_next() => report_task("stream", end),
                stream = session.accept_bidirectional(), if space => {
                    tasks.spawn_local(limited(echo_bidi(stream?)));
                }
                stream = session.accept_unidirectional(), if space => {
                    tasks.spawn_local(limited(echo_uni(session.clone(), stream?)));
                }
                datagram = rx.receive_item_unpin() => {
                    let Some(item) = datagram? else { return std::future::pending().await };
                    let echo = Bytes::from([&b"echo:"[..], &item.value[..]].concat());
                    if let Err(error) = tx.sync_send_unpin(echo, ()) {
                        eprintln!("[wt] datagram echo dropped: {error:?}");
                    }
                    if &item.value[..] == b"close-me" {
                        return Ok::<(), Box<dyn std::error::Error>>(());
                    }
                }
            }
        }
    };

    // 3. Poll SessionDriver concurrently with capsule + stream/datagram work.
    tokio::pin!(driver);
    let application = async {
        tokio::select! {
            biased;
            event = incoming_capsules => event,
            result = exchange => {
                result?;
                let reason = ApplicationErrorMessage::new("done".to_owned())?;
                writer.close(&CloseSession::new(0x0, reason)).await?;
                Ok(())
            }
        }
    };
    tokio::pin!(application);

    let end = tokio::select! {
        result = &mut application => {
            result?;
            timeout(Duration::from_secs(3), driver).await?
        }
        end = &mut driver => {
            match timeout(Duration::from_secs(1), application).await {
                Ok(app_res) => app_res?,
                Err(_) => return Err("WebTransport application task timed out after driver exit".into()),
            }
            end
        }
    };
    println!("session ended: {end:?}");
    Ok(())
}
```

## How it works

1. **Request-smuggling defenses (`kyouko`)**: Requires CRLF line endings, rejects leading empty lines, obs-fold continuations, whitespace before colons, conflicting `Content-Length` values, and combined `Transfer-Encoding` + `Content-Length`. Default `Limits` cap lines at 8 KiB, head/trailer sections at 64 KiB, field lines at 100 per section, and chunk extensions at 4 KiB.
2. **Stream windows & send queueing (`kosuzu`)**: `SendEnd::send_data` commits each chunk into a bounded two-item output queue once space is available; chunk writes into bounded slices to cap local send memory. Single-threaded hosts use `Rc<RefCell<_>>`; multi-threaded hosts enable `kosuzu`'s `std` feature for `Arc<Mutex<_>>`.
3. **QPACK critical streams & staged framing (`hatate`)**: HTTP/3 control, QPACK encoder, and QPACK decoder streams are critical unidirectional streams. HTTP/3 frames and capsules use `nitori_codec` staged decoding so headers can be validated before reading or skipping bounded payloads.

## Failure and shutdown

- **HTTP/1.1 (`kyouko`)**: Check `is_reusable()` before issuing another request. For `CONNECT` tunnels or `101 Switching Protocols`, call `into_upgraded()` (`UpgradedIo`) to preserve prefetched bytes; for clean TLS teardown, recover the stream with `into_parts().io` and call `tls.shutdown().await?`.
- **HTTP/2 (`kosuzu`)**: Call `send_goaway()` to reject new streams (`OpenRequestError::Draining`) while letting active streams finish. Wait for `SharedConnectionDriver` to return `ConnectionEnd::Drained` (or `Eof`) before calling `tls.shutdown().await?`, and drain any peer reciprocal `GOAWAY` bytes before TLS EOF.
- **HTTP/3 (`hatate`)**: `hatate_connection::ConnectionHandle` separates graceful draining from immediate closure ([`hatate_connection/src/handle.rs`](https://github.com/opengensokyonet/hatate/blob/main/crates/hatate_connection/src/handle.rs#L345-L388)):
  - Call **`http.send_goaway(id)?`** to send an HTTP/3 `GOAWAY` frame on the control stream, turning away new requests at or above `id` with `H3_REQUEST_REJECTED` while allowing already-dispatched requests to drain.
  - Call **`http.close(ErrorCode::H3_NO_ERROR)?`** to close the underlying connection layer immediately with the application error code (`ConnectionEnd::Closed`) and give `SharedConnectionDriver` a bounded timeout to finish teardown.
- **WebTransport (`hatate_connection_web_transport`)**: Calling `writer.close(&CloseSession::new(...))` writes `WT_CLOSE_SESSION` on the CONNECT stream. Keep polling `SessionDriver` with a bounded timeout until the peer closes its side; dropping `SessionDriver` early aborts the wait and sends `WT_SESSION_GONE`. Dropping an `UninterpretedCapsuleReceived` payload without calling `capsule.finish()` cancels the read and terminates the session.

## Extensions and limitations

- **HTTP/1.1 (`kyouko`)**: HTTP/1.0 can be disabled via `http11_only()` / `ServerConfig::allow_http10`. `continue_after_timeout()` handles servers that never reply to `Expect: 100-continue` while still retaining late `100 Continue` responses.
- **HTTP/2 (`kosuzu`)**: Supports opt-in RFC 8441 Extended CONNECT (`SETTINGS_ENABLE_CONNECT_PROTOCOL`) and legacy `h2c` upgrade (`kosuzu_connection::h2c`).
- **HTTP/3 (`hatate`)**: Supports optional 0-RTT requests, RFC 9220 Extended CONNECT, and RFC 9297 HTTP Datagrams. HTTP/3 server push is intentionally omitted.
- **WebTransport (`hatate_connection_web_transport`)**: Admits **one active session per HTTP/3 connection**; WebTransport session-level flow control (`WT_MAX_DATA`, `WT_MAX_STREAMS`) and multi-session multiplexing are not yet implemented.

## Reference

- **Crate catalog & features**: [Package Index](/docs/0.1-alpha/crates/package-index/), [Feature Matrix](/docs/0.1-alpha/crates/feature-matrix/), [Platform & `no_std` Support](/docs/0.1-alpha/crates/platform-and-no-std/)
- **Shared primitives**: [Nitori Foundations](/docs/0.1-alpha/nitori/)
- **Related protocol guides**: [TLS 1.3 (`kasen`)](/docs/0.1-alpha/guides/tls/), [QUIC Transport (`sakuya`)](/docs/0.1-alpha/guides/quic/)
- **Repository source files**:
  - [`iku/crates/iku_capsule/src/lib.rs`](https://github.com/opengensokyonet/iku/blob/main/crates/iku_capsule/src/lib.rs) — RFC 9297 capsule codecs and width preservation
  - [`kyouko/crates/kyouko_connection/tests/exchanges.rs`](https://github.com/opengensokyonet/kyouko/blob/main/crates/kyouko_connection/tests/exchanges.rs) & [`https.rs`](https://github.com/opengensokyonet/kyouko/blob/main/crates/kyouko_connection/tests/https.rs) — HTTP/1.1 `103`/`100-continue`/trailers and HTTPS/1.1
  - [`kosuzu/crates/kosuzu_connection/tests/https2/exchange.rs`](https://github.com/opengensokyonet/kosuzu/blob/main/crates/kosuzu_connection/tests/https2/exchange.rs) — multiplexed HTTP/2 slow/fast streams and `GOAWAY` draining
  - [`kosuzu/crates/kosuzu_connection/src/state.rs`](https://github.com/opengensokyonet/kosuzu/blob/main/crates/kosuzu_connection/src/state.rs) & [`message.rs`](https://github.com/opengensokyonet/kosuzu/blob/main/crates/kosuzu_connection/src/message.rs) — `Event` and `Control::Trailers`
  - [`hatate/crates/hatate_qpack/src/lib.rs`](https://github.com/opengensokyonet/hatate/blob/main/crates/hatate_qpack/src/lib.rs) & [`hatate_connection/tests/qpack.rs`](https://github.com/opengensokyonet/hatate/blob/main/crates/hatate_connection/tests/qpack.rs) — QPACK field sections and critical streams
  - [`hatate/crates/hatate_quic_sakuya/examples/browser_interop/http.rs`](https://github.com/opengensokyonet/hatate/blob/main/crates/hatate_quic_sakuya/examples/browser_interop/http.rs) & [`wt.rs`](https://github.com/opengensokyonet/hatate/blob/main/crates/hatate_quic_sakuya/examples/browser_interop/wt.rs) — complete HTTP/3 and WebTransport server
  - [`hatate/crates/hatate_connection_web_transport/src/session/running.rs`](https://github.com/opengensokyonet/hatate/blob/main/crates/hatate_connection_web_transport/src/session/running.rs) & [`event.rs`](https://github.com/opengensokyonet/hatate/blob/main/crates/hatate_connection_web_transport/src/session/event.rs) — `RunningSession`, `SessionDriver`, and `FinishCapsule`
