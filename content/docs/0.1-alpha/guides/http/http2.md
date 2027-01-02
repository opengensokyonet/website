---
title: "HTTP/2 & HPACK (kosuzu)"
linkTitle: "HTTP/2 & HPACK (kosuzu)"
weight: 30
toc: true
aliases:
  - /docs/guides/http/http2/
params:
  docsCrates:
    - kosuzu
    - iku
    - kasen
    - nitori
---

## What you will build

Compress repeated HTTP/2 headers via HPACK while protecting secrets with `FieldIndexing::Never`, then multiplex concurrent slow and fast streams over `kasen_record::TlsStream` while polling `ConnectionDriver`, handling `Control::Trailers`, and draining cleanly on `GOAWAY`.

## Requirements

- [kosuzu](https://github.com/opengensokyonet/kosuzu) `0.1.0-alpha.2` provides four packages. The `kosuzu` umbrella enables `std`, `wire`, `hpack` and `connection` by default.
- **Toolchain**: Nightly Rust (`nightly-2026-12-22`, Rust 2024 edition).
- `Connection` stores the duplex stream and protocol state. Its `DriverHost` allows one `ConnectionDriver`. Wrap the connection in `Rc<RefCell<_>>` or `Arc<Mutex<_>>`, claim the driver first, then create `ConnectionHandle` and poll the driver concurrently with application tasks.

## 1. HPACK dynamic table reuse and `Never` indexing

Keep one `Encoder` and one `Decoder` per HTTP/2 connection. Encoding the same business headers twice compresses the repeated non-sensitive header via the dynamic table (`second_block.len() < first_block.len()`) while preserving `FieldIndexing::Never` on `authorization`.

> **Runnable example** — Use the dependencies below and run `cargo run` from the project root to print the encoded block sizes.

```toml
[dependencies]
kosuzu = "0.1.0-alpha.2"
iku_semantics = "0.1.0-alpha.2"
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

## 2. Multiplexed streams, trailers, and `GOAWAY` draining

For this excerpt, also add `bytes = "1"`, `futures-util = "0.3"` and `kasen_record = "0.1.0-alpha.2"` to your dependencies.

Notice four API details in `kosuzu_connection`:

- **Concurrent driver polling**: `ConnectionDriver` must be polled concurrently with your application task (for example via `futures_util::future::join(driver, app_task)`).
- **Owned `Field<Bytes>` on `send_headers`**: `SendEnd::send_headers` takes `&[Field]` (which defaults to `Field<Bytes>`), whereas `Field::new` creates borrowed `Field<&[u8]>`.
- **Trailers arrive as `Event::Headers` with `Control::Trailers`**: `kosuzu_connection::Event` has only `Headers(Box<Headers>)` and `Data(Vec<u8>)`; trailers are distinguished by `Control::Trailers` ([`kosuzu_connection/src/state.rs`](https://github.com/opengensokyonet/kosuzu/blob/main/crates/kosuzu_connection/src/state.rs#L80-L85), [`message.rs`](https://github.com/opengensokyonet/kosuzu/blob/main/crates/kosuzu_connection/src/message.rs#L40-L49)).
- **Explicit `RequestControl` trait import**: Import `iku_semantics::head::RequestControl` to call `req.method()`.

> **Example type: Integration excerpt** — shows a fast stream completing ahead of a slow stream, a synchronizing `done` request that triggers server `GOAWAY`, `OpenRequestError::Draining` once the client observes `peer_goaway()`, and clean draining of `slow` over `kasen_record::TlsStream` (`tls`). Full client and server loopback test lives in [`kosuzu/crates/kosuzu_connection/tests/https2/exchange.rs`](https://github.com/opengensokyonet/kosuzu/blob/main/crates/kosuzu_connection/tests/https2/exchange.rs#L143-L205).

```rust
use bytes::Bytes;
use futures_util::future::join;
use iku_semantics::{field::FieldIndexing, head::RequestControl, method::Method};
use kosuzu::connection::{
    Connection, ConnectionDriver, ConnectionHandle, Control, Event, OpenRequestError,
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
let cell = Rc::new(RefCell::new(Connection::with_part(
    Role::Client,
    &mut tls,
    (),
)));
let driver = ConnectionDriver::new(cell.clone())?;
let client = ConnectionHandle::new(cell)?;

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

## Flow control, shutdown, and extensions

- **Bounded send queueing**: `SendEnd::send_data` commits each chunk into a bounded two-item output queue once space is available; slice large uploads into bounded chunks to cap local send memory.
- **Graceful draining**: Call `send_goaway()` to reject new streams (`OpenRequestError::Draining`) while letting active streams finish. Wait for `ConnectionDriver` to return `ConnectionEnd::Drained` (or `Eof`) before calling `tls.shutdown().await?`, and drain any peer reciprocal `GOAWAY` bytes before TLS EOF.
- **Extensions**: Supports opt-in RFC 8441 Extended CONNECT (`SETTINGS_ENABLE_CONNECT_PROTOCOL`) and legacy `h2c` upgrade (`kosuzu_connection::h2c`).

## Reference

- **Related guides**: [TLS 1.3 (`kasen`)](/docs/0.1-alpha/guides/tls/), [HTTP/3 & QPACK (`hatate`)](/docs/0.1-alpha/guides/http/http3/)
- **Source files**: [`kosuzu/crates/kosuzu_connection/tests/https2/exchange.rs`](https://github.com/opengensokyonet/kosuzu/blob/main/crates/kosuzu_connection/tests/https2/exchange.rs), [`state.rs`](https://github.com/opengensokyonet/kosuzu/blob/main/crates/kosuzu_connection/src/state.rs), & [`message.rs`](https://github.com/opengensokyonet/kosuzu/blob/main/crates/kosuzu_connection/src/message.rs)
