---
title: "WebTransport (hatate)"
linkTitle: "WebTransport (hatate)"
weight: 45
toc: true
aliases:
  - /docs/guides/webtransport/
params:
  docsCrates:
    - hatate
    - iku
    - sakuya
    - nitori
---

## What you will build

Complete the full nine-step WebTransport over HTTP/3 (`draft-ietf-webtrans-http3-17`) integration—QUIC DATAGRAM & `RESET_STREAM_AT` prerequisites, HTTP/3 settings, Extended CONNECT admission, concurrent HTTP/3 + `SessionDriver` polling, bidirectional/unidirectional streams, datagrams, session capsules, and graceful `CloseSession` teardown.

## Requirements

- **Repositories**: [github.com/opengensokyonet/hatate](https://github.com/opengensokyonet/hatate) (`hatate_connection_web_transport`, `hatate_wire_web_transport`, `hatate_quic_sakuya`) and [github.com/opengensokyonet/iku](https://github.com/opengensokyonet/iku) (`iku_web_transport`, `iku_capsule`, `iku_semantics_extended_connect`).
- **Toolchain**: Nightly Rust (`nightly-2026-12-22`, Rust 2024 edition).
- **HTTP/3 composition prerequisite**: Build on the `HttpServer`, `Shared`, and `report_task` definitions from [HTTP/3 & QPACK (`hatate`)](/docs/0.1-alpha/guides/http/http3/).

Merge these dependencies with the HTTP/3 example. The Tokio host needs the `macros`, `rt`, `sync` and `time` features.

```toml
[dependencies]
hatate_connection_web_transport = "0.1.0-alpha.1"
hatate_wire_web_transport = "0.1.0-alpha.1"
iku_web_transport = "0.1.0-alpha.2"
nitori_io = "0.1.0-alpha.3"
bytes = "1"
tokio = { version = "1", features = ["macros", "rt", "sync", "time"] }
```

## Nine-step integration checklist

A working WebTransport over HTTP/3 (`draft-ietf-webtrans-http3-17`) integration requires all **nine steps** in order:

1. **QUIC DATAGRAM advertisement**: Advertise a non-zero `max_datagram_frame_size` on the `sakuya` connection (`LayerAdapter::try_with_datagrams` returns `LocalTransportError::DatagramsDisabled` if omitted).
2. **`RESET_STREAM_AT` transport parameter**: Enable `sakuya_connection_reset_stream_at` for `draft-ietf-webtrans-http3-17` so stream resets preserve WebTransport stream headers. (For older browsers speaking draft-02/07, `Session::declare_draft02` provides a server-only fallback using plain resets.)
3. **HTTP/3 settings**: Enable `hatate_connection_extended_connect::Settings::enabled()`, `hatate_connection_datagram::Config::enabled()`, and `hatate_connection_web_transport::Config::enabled()` in `PartLocals` (all default to off).
4. **Receive Extended CONNECT**: Match `PseudoHeaders::Request(Sum2::V1(connect))` on an accepted HTTP/3 request stream.
5. **Check admission conditions**: Validate `:path`, `:protocol` (`webtransport-h3` or `webtransport`), and `Origin` header, and wait for `http.peer_settings(|_| ()).await?`.
6. **Declare the session**: Call `Session::declare(stream)?` (or `Session::declare_draft02(stream)?`) before sending the response, handing exclusive ownership of the CONNECT stream and its datagram context to WebTransport.
7. **Establish the session** — Send a `200` response with `session.write_response(ok).await?`. Match `Handshake::Established(running)` and call `running.run_local()` to obtain the `RunningSession` used below.
8. **Poll BOTH drivers concurrently**: Keep the HTTP/3 `ConnectionDriver` AND the WebTransport `SessionDriver` polled continuously—even when no application read or write is pending ([`session/running.rs`](https://github.com/opengensokyonet/hatate/blob/main/crates/hatate_connection_web_transport/src/session/running.rs#L35-L67)).
9. **Drive streams, datagrams, capsules, and shutdown**: Handle bidirectional/unidirectional streams, unreliable datagrams (binding `mut tx = session.datagram_sender().clone()`), session capsules, and graceful `CloseSession` shutdown with a bounded drain timeout on `driver`.

## Working example: WebTransport session loop

> **Example type: Integration excerpt** — full WebTransport session loop with bounded 4 MiB stream reads, 30 s per-stream timeouts, and explicit task/timeout reporting, adapted directly from [`hatate/crates/hatate_quic_sakuya/examples/browser_interop/wt.rs`](https://github.com/opengensokyonet/hatate/blob/main/crates/hatate_quic_sakuya/examples/browser_interop/wt.rs#L24-L191). Uses `HttpServer`, `Shared`, and `report_task` defined in [HTTP/3 & QPACK (`hatate`)](/docs/0.1-alpha/guides/http/http3/), and runs inside a `tokio::task::LocalSet` request task while `serve_h3` continues polling the HTTP/3 `ConnectionDriver`.

```rust
use bytes::{Buf, Bytes};
use hatate_connection::{Server, quic::BidirectionalStream};
use hatate_connection_web_transport::{
    LocalSession, Receive, RunningSession, Send, SessionEvent, SharedSession,
};
use hatate_wire_web_transport::StreamErrorCode;
use iku_web_transport::{ApplicationErrorMessage, CloseSession};
use nitori_io::{
    ReadChunkHostExt, ReceiveItemHostExt,
    calls::{SendHostExt, WriteAllHostExt},
};
use std::{num::NonZeroUsize, time::Duration};
use tokio::{task::JoinSet, time::timeout};

// Host type aliases & bounds from `browser_interop/wt.rs:24-99`.
const LIMIT: usize = 4 << 20; // 4 MiB per-stream upload cap
type Running = RunningSession<Shared<HttpServer>, Server, LocalSession<Shared<HttpServer>, Server>>;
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

    // 1. Capsule event loop: discard unhandled capsules.
    let incoming_capsules = async {
        loop {
            match reader.next_event().await? {
                SessionEvent::Closed(close) => {
                    println!("peer closed: code={:#x}", close.application_error_code());
                    return Ok::<(), Box<dyn std::error::Error>>(());
                }
                SessionEvent::DrainRequested(_) => println!("peer requested drain"),
                SessionEvent::UninterpretedCapsuleReceived(capsule) => drop(capsule),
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

## Failure, shutdown, and current limitations

- **Graceful close (`CloseSession`)**: Calling `writer.close(&CloseSession::new(...))` writes `WT_CLOSE_SESSION` on the CONNECT stream. Keep polling `SessionDriver` with a bounded timeout until the peer closes its side; dropping `SessionDriver` early aborts the wait and sends `WT_SESSION_GONE`.
- Drop an uninterpreted capsule to discard it. Continue polling `reader.next_event()` so the session can process subsequent events.
- Hatate supports one active session per HTTP/3 connection. Multiple simultaneous sessions and their interaction with `GOAWAY` remain unsupported.

## Session flow control in draft-17

`Config::enabled()` advertises WebTransport support and leaves the optional flow-control limits unset. Both endpoints must advertise at least one nonzero initial limit to activate session flow control. Otherwise, only QUIC flow control applies. Set `initial_max_data`, `initial_max_streams_uni` and `initial_max_streams_bidi` in `hatate_connection_web_transport::Settings`. Once enabled, an omitted or zero window stays at zero. For example, a peer with stream credit and no byte credit can open a stream but cannot send its body.

Keep the byte window below the QUIC connection receive limit to leave room for CONNECT. Poll the event reader alongside writes so `WT_MAX_DATA` and `WT_MAX_STREAMS` credit can advance. Read to EOF or drop the receive half, and finish or reset the send half of each bidirectional stream to return its slot.

[Peer tests](/docs/0.1-alpha/interop-and-verification/#hatate-peer-results) passed 14 of 14 draft-17 cases with `ngtcp2` across both directions and 6 of 6 browser cases with Firefox.

## Reference

- **Prerequisite guide**: [HTTP/3 & QPACK (`hatate`)](/docs/0.1-alpha/guides/http/http3/), [QUIC Transport (`sakuya`)](/docs/0.1-alpha/guides/quic/)
- **Source files**:
  - [`hatate/crates/hatate_quic_sakuya/examples/browser_interop/wt.rs`](https://github.com/opengensokyonet/hatate/blob/main/crates/hatate_quic_sakuya/examples/browser_interop/wt.rs) — complete browser-interop WebTransport server
  - [`hatate/crates/hatate_connection_web_transport/src/session/running.rs`](https://github.com/opengensokyonet/hatate/blob/main/crates/hatate_connection_web_transport/src/session/running.rs) & [`event.rs`](https://github.com/opengensokyonet/hatate/blob/main/crates/hatate_connection_web_transport/src/session/event.rs) — `RunningSession`, `SessionDriver`, and `SessionEvent`
