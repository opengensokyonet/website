---
title: "Media over QUIC (mystia)"
linkTitle: "Media over QUIC"
weight: 50
toc: true
aliases:
  - /docs/crates/media-over-quic/
  - /docs/guides/media-over-quic/
params:
  docsCrates:
    - mystia
    - sakuya
    - hatate
    - nitori
    - nitori_snafu
---

## What you will build

In this guide you will build and drive a bidirectional Media over QUIC Transport ([draft-ietf-moq-transport-23](https://datatracker.ietf.org/doc/draft-ietf-moq-transport/23/)) session with `mystia`:

1. Pair two peers over `mystia_transport_memory` and drive **both** `SessionDriver` futures concurrently with application tasks through `SETUP`, bidirectional `subscribe` / `publish`, subgroup object streaming, datagrams, and orderly `close`.
2. Distinguish `subscribe`, `publish`, `publish_namespace`, `open_subgroup`, and `send_datagram`, and manage multiple independent `PUBLISH_NAMESPACE` announcements for the same namespace prefix.
3. Control object lifecycle (`begin` / `write` / `object` / `finish`), partial reads with boundary recovery, delivery timeouts, and stream-credit / connection-window backpressure.

## Requirements

[Mystia](https://github.com/opengensokyonet/mystia) publishes seven packages at `0.1.0-alpha.2`. The umbrella enables `std`, `wire`, `transport` and `session` by default. Choose a transport explicitly. For the in-memory example, use `nightly-2026-12-22` and add these dependencies to a Rust 2024 project.

```toml
[dependencies]
mystia = { version = "0.1.0-alpha.2", features = ["transport-memory"] }
nitori_clock_tokio = "0.1.0-alpha.3"
bytes = "1"
tokio = { version = "1", features = ["macros", "rt", "time"] }
```

## Connection model

`Session::new::<RefCellSynchronization, _, _>(io, clock, cfg)` returns a `StartedSession` with a `driver` and a `handle`. Choose `RefCellSynchronization` for local use or `MutexSynchronization` for shared access with `std`. The driver uses `DriverHost` and intrusive queues for pending work. Keep polling it while the application uses the handle.

```mermaid
flowchart LR
    T["mystia_transport::Transport (e.g. mystia_transport_memory::pair)"]
    CD["Client SessionDriver (Output: SessionEnd)"]
    CH["Client SessionHandle (subscribe, publish, publish_namespace, accept_subgroup, receive_datagram, close)"]
    CR["Client Request (open_subgroup, send_datagram, update, cancel)"]
    SD["Server SessionDriver (Output: SessionEnd)"]
    SH["Server SessionHandle (accept_request, announcements, receive_datagram, close)"]
    SR["Server Request (accept, reject, open_subgroup, send_datagram, cancel)"]

    T <--> CD
    CD <--> CH
    CH --> CR
    T <--> SD
    SD <--> SH
    SH --> SR
```

- **Concurrent driver requirement**: Both `SessionDriver` futures **must be polled concurrently** with application tasks and the transport ([`mystia_session/src/lib.rs`](https://github.com/opengensokyonet/mystia/blob/main/crates/mystia_session/src/lib.rs#L1-L21)). Discarding the drivers (for example, `let _ = (client_driver, server_driver);`) prevents `SETUP`, requests, subgroups, datagrams, and close handshakes from ever advancing.
- **Explicit request admission & lifetime**: Incoming `subscribe`, `publish`, and `publish_namespace` requests arrive via `session.accept_request().await?` as a `Request` handle. Applications own authorization and explicitly call `req.accept()?` or `req.reject(code)?`. Keep the `Request` handle alive for the duration of the subscription, publication, or announcement—dropping it cancels the request.
- **No callbacks under session locks**: Every operation yields typed events or handles outside the internal session lock.

## Network transports

The two network adapters, [`mystia_transport_sakuya`](https://crates.io/crates/mystia_transport_sakuya) and [`mystia_transport_hatate`](https://crates.io/crates/mystia_transport_hatate), are available as standalone crates or as optional modules of `mystia`. Add one or both features to the previous dependency list. The raw QUIC excerpt also uses `nitori_sync`.

```toml
[dependencies]
mystia = { version = "0.1.0-alpha.2", features = ["transport-sakuya", "transport-hatate"] }
nitori_sync = "0.1.0-alpha.3"
```

### Raw QUIC

**Integration excerpt** — Configure [QUIC](/docs/0.1-alpha/guides/quic/) with `ApplicationCloseError` or a lossless wrapper and the DATAGRAM component. Negotiate `moqt-23` via ALPN. Given the established `layer`, a monotonic `clock` and a native QUIC `config`, start the client as follows.

```rust
use mystia::session::{RefCellSynchronization, Session};
use mystia::transport_sakuya::SakuyaTransport;
use nitori_sync::SyncShare;

let io = SakuyaTransport::<_, SyncShare>::new(layer)?;
let started = Session::new::<RefCellSynchronization, _, _>(io, clock, config)?;
```

The adapter returns `AlpnError` on a missing or mismatched selection. Keep the QUIC driver running through draining. Session startup checks datagram support.

### WebTransport

**Integration excerpt** — Keep the [WebTransport](/docs/0.1-alpha/guides/webtransport/) `RunningSession`, negotiated draft number and decoded `WT-Protocol` selection from the same CONNECT exchange. The adapter requires draft-17 and `moqt-23`. Given those values and a monotonic clock, start a client with WebTransport framing.

```rust
use mystia::session::{Config, RefCellSynchronization, Session};
use mystia::transport_hatate::HatateTransport;

let (io, adapter_driver) = HatateTransport::new(running, draft, Some(&selected))?;
let config = Config { web_transport: true, ..Config::default() };
let started = Session::new::<RefCellSynchronization, _, _>(io, clock, config)?;
```

Poll `adapter_driver` alongside `started.driver` and the HTTP/3 and QUIC drivers. `web_transport: true` omits native QUIC path and authority options from SETUP. If negotiation validation fails, the adapter drops the supplied session and driver.

## Working example

### Runnable test entry point

From a clean checkout of `mystia`, run the full bidirectional streaming, namespace, window-bound, and close tests directly:

```sh
# Duplex streaming, independent namespaces, and close completion
cargo test -p mystia_session --test session duplex_and_streaming
cargo test -p mystia_session --test session independent_namespace_announcements
cargo test -p mystia_session --test session peer_close_waits_for_driver_completion

# Sharp connection-window bounds and delivery-timeout enforcement (tests/session/windows.rs)
cargo test -p mystia_session --test session sharp_connection_bound_includes_unaccepted_and_reverse_halves
cargo test -p mystia_session --test session session_progress_under_saturated_credit
cargo test -p mystia_session --test session object_timer_covers_paused_application_and_blocked_payload
cargo test -p mystia_session --test session finish_waits_for_ack_and_uses_first_override_only
cargo test -p mystia_session --test session datagrams_expire_at_smaller_timeout
```

### Runnable example: Concurrent bidirectional MOQT session

**Runnable example** — Put the following code in `src/main.rs` and run `cargo run`. It exchanges subscriptions, objects and a datagram, then checks that the client closed locally and the server observed its peer closing.

```rust
use bytes::Bytes;
use mystia::session::{Config, Event, RefCellSynchronization, Role, Session, StartedSession, Track};
use mystia::transport::SessionEnd;
use mystia::transport_memory as mem;
use mystia::wire::{
    datagram::{Content, Datagram},
    error_code::SessionCode,
    kvp::{CoreProperties, PropertyIndex, Scope},
    message::Message,
    stream::{ObjectHead, ObjectStatus, SubgroupHeader, SubgroupId},
};
use nitori_clock_tokio::TokioClock;
use std::num::NonZeroUsize;

#[tokio::main(flavor = "current_thread")]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    let pair = mem::pair::<RefCellSynchronization>(mem::Config::default());
    let StartedSession { driver: client_driver, handle: client } = Session::new::<RefCellSynchronization, _, _>(pair.first, TokioClock, Config::default())?;
    let StartedSession { driver: server_driver, handle: server } = Session::new::<RefCellSynchronization, _, _>(
        pair.second,
        TokioClock,
        Config {
            role: Role::Server,
            ..Config::default()
        },
    )?;

    let track = Track {
        namespace: vec![Bytes::from_static(b"live")],
        name: Bytes::from_static(b"audio"),
    };

    // Drive BOTH session drivers concurrently with application operations and guaranteed shutdown.
    let (client_end, server_end, app_result) = tokio::join!(client_driver, server_driver, async {
        let result: Result<(), Box<dyn std::error::Error>> = async {
            let empty_obj_props = PropertyIndex::new::<CoreProperties>(vec![], Scope::Object)?;
            let empty_track_props = PropertyIndex::new::<CoreProperties>(vec![], Scope::Track)?;

            // 1. Wait for both sides to finish SETUP negotiation.
            let _ = tokio::try_join!(client.peer_setup(), server.peer_setup())?;

            // 2. Client subscribes and proactively publishes; server admits both explicitly.
            let mut sub = client.subscribe(track.clone(), vec![]).await?;
            let publisher = server.accept_request().await?;
            publisher.accept()?;
            assert!(matches!(
                sub.next().await?,
                Some(Event::Message(Message::SubscribeOk { .. }))
            ));

            let mut offer = client.publish(track.clone(), vec![], empty_track_props).await?;
            let accepted_offer = server.accept_request().await?;
            accepted_offer.accept()?;
            assert!(matches!(
                offer.next().await?,
                Some(Event::Message(Message::RequestOk { .. }))
            ));

            // 3. Server opens a subgroup and writes one staged object + one whole object.
            let alias = publisher.alias().ok_or("missing alias")?.get();
            let mut writer = publisher
                .open_subgroup(SubgroupHeader {
                    track_alias: alias,
                    group_id: 17,
                    subgroup_id: SubgroupId::FirstObject,
                    priority: Some(25),
                    properties: true,
                    end_of_group: false,
                    first_object: true,
                })
                .await?;

            {
                let mut sink = writer
                    .begin(ObjectHead {
                        object_id: 7,
                        length: 6,
                        properties: empty_obj_props.clone(),
                        status: ObjectStatus::Normal,
                    })
                    .await?;
                sink.write(Bytes::from_static(b"abc")).await?;
                sink.write(Bytes::from_static(b"def")).await?;
            }
            writer
                .object(
                    ObjectHead {
                        object_id: 12,
                        length: 3,
                        properties: empty_obj_props.clone(),
                        status: ObjectStatus::Normal,
                    },
                    Bytes::from_static(b"end"),
                )
                .await?;
            writer.finish()?;

            // 4. Client receives the subgroup: partially read object 7 (1 byte), drop to skip
            //    the remaining 5 bytes, then read object 12 cleanly at the next boundary.
            let mut reader = client.accept_subgroup().await?;
            assert_eq!(reader.track(), &track);
            assert_eq!(reader.header().group_id, 17);
            {
                let mut first = reader.next().await?.ok_or("missing object 7")?;
                assert_eq!(
                    first.read_chunk(NonZeroUsize::MIN).await?,
                    Some(Bytes::from_static(b"a"))
                );
                // Dropping `first` instructs `reader.next()` to drain the remaining 5 bytes.
            }
            let second = reader.next().await?.ok_or("missing object 12")?;
            assert_eq!(second.head.object_id, 12);
            assert_eq!(second.collect(3).await?, Bytes::from_static(b"end"));
            assert!(reader.next().await?.is_none());

            // 5. Client sends a datagram on its published track; wait until the server
            //    actually receives it before initiating session close.
            let dgram = Datagram::Object {
                track_alias: offer.alias().ok_or("missing alias")?.get(),
                group_id: 37,
                object_id: 4,
                priority: Some(2),
                properties: Ok(empty_obj_props),
                content: Content::Object {
                    payload: Bytes::from_static(b"frame"),
                    end_of_group: false,
                },
            };
            offer.send_datagram(dgram.clone()).await?;
            assert_eq!(server.receive_datagram().await?, dgram);

            drop((sub, offer, publisher, accepted_offer));
            Ok(())
        }
        .await;

        // Always close the session regardless of whether the application steps failed,
        // so neither `SessionDriver` can hang in `tokio::join!`.
        let code = if result.is_ok() {
            SessionCode::NO_ERROR
        } else {
            SessionCode::INTERNAL_ERROR
        };
        let close_result = client.close(code, Bytes::from_static(b"done")).await;
        result?;
        close_result?;
        Ok::<(), Box<dyn std::error::Error>>(())
    });

    app_result?;
    assert!(matches!(client_end, SessionEnd::Local));
    assert!(matches!(server_end, SessionEnd::Peer { .. }));
    Ok(())
}
```

### `PUBLISH_NAMESPACE` and request operations

`mystia_session` separates control-plane requests from data-plane delivery so applications can advertise namespace prefixes independently of individual track publications:

- `subscribe(track, params)` on `SessionHandle` — Requests delivery of a specific track (`namespace` + `name`).
- `publish(track, params, props)` on `SessionHandle` — Proactively offers a specific track for publication (early objects permitted unless paused).
- `publish_namespace(namespace, params)` on `SessionHandle` — Advertises a namespace prefix independently of earlier offers; multiple active announcements for the same prefix keep distinct request IDs and lifetimes.
- `open_subgroup(header)` on `Request` — Opens an ordered unidirectional subgroup stream on an established track request.
- `send_datagram(datagram)` on `Request` — Sends a single-object unreliable datagram associated with the track alias.

The same peer can issue multiple `publish_namespace` announcements for the same namespace prefix, cancel one without affecting the other, send `RequestUpdate` on the remaining one, and observe independent server `reject` handling.

**Integration excerpt** — assumes both `client` and `server` `SessionDriver` futures are being polled concurrently (for example inside `tokio::join!` as above). Always synchronize cancellation propagation by draining `srv_second.next().await?` to `None` before checking `server.announcements(&ns)` so single-threaded executors cannot race ahead of the driver. Full test in [`mystia/crates/mystia_session/tests/session.rs`](https://github.com/opengensokyonet/mystia/blob/main/crates/mystia_session/tests/session.rs#L393-L427):

```rust
use bytes::Bytes;
use mystia::session::{Event, ResponseError};
use mystia::wire::{error_code::RequestCode, message::Message, params::Parameter};

let ns = vec![Bytes::from_static(b"live")];

// 1. Client issues two independent announcements for the same namespace prefix.
let mut first_ann = client.publish_namespace(ns.clone(), vec![]).await?;
let second_ann = client.publish_namespace(ns.clone(), vec![]).await?;

// 2. Server accepts both independently (`accept()` updates server state immediately).
let mut srv_first = server.accept_request().await?;
let mut srv_second = server.accept_request().await?;
srv_first.accept()?;
srv_second.accept()?;
assert!(matches!(srv_first.accept(), Err(ResponseError::NoResponseDue { .. })));
assert_eq!(server.announcements(&ns), 2);

// 3. Cancel the second announcement and wait for the server stream to observe EOF (`None`)
//    before checking the server's active announcement count.
second_ann.cancel();
while srv_second.next().await?.is_some() {}
assert_eq!(server.announcements(&ns), 1);

// 4. Updating `first_ann` delivers RequestUpdate to `srv_first`; rejecting `srv_first`
//    withdraws `first_ann`. Responses arrive on `first_ann.next()` in wire order:
//    first `RequestOk` from step 2, then `RequestError(UNAUTHORIZED)` from `reject()`.
first_ann.update(vec![Parameter::AuthorizationToken(Bytes::from_static(&[3, 0, 7]))])?;
assert!(matches!(
    srv_first.next().await?,
    Some(Event::Message(Message::RequestUpdate { .. }))
));
srv_first.reject(RequestCode::UNAUTHORIZED)?;

assert_eq!(server.announcements(&ns), 0);
assert!(matches!(
    first_ann.next().await?,
    Some(Event::Message(Message::RequestOk { .. }))
));
assert!(matches!(
    first_ann.next().await?,
    Some(Event::Message(Message::RequestError {
        code: RequestCode::UNAUTHORIZED,
        ..
    }))
));
```

## How it works

### Object lifecycle, partial reads, and boundary recovery

- **Writing objects (`SubgroupWriter`)**:
  - `begin(head)` writes `ObjectHead` (including its declared `length`), starts the object's delivery timeout clock immediately, and returns `ObjectPayloadSink`. Dropping `ObjectPayloadSink` with unread/unwritten bytes remaining (`remaining != 0`) resets the subgroup with `StreamCode::CANCELLED` ([`subgroup/writer.rs`](https://github.com/opengensokyonet/mystia/blob/main/crates/mystia_session/src/subgroup/writer.rs#L315-L333)).
  - `object(head, payload)` checks `head.length == payload.remaining() as u64` upfront (returning `ObjectWriteError::PayloadLength` on mismatch), writes the head, streams all chunks, and closes the object cleanly.
  - `finish()` submits stream `FIN` and transfers ACK observation and subgroup delivery timeout enforcement to the session driver.
- **Reading objects (`SubgroupReader`)**:
  - `reader.next().await?` returns `Option<ObjectPayload<&mut SubgroupReader>>` (`None` on clean `FIN`).
  - `ObjectPayload::read_chunk(max)` never crosses the object's declared payload boundary; `collect(limit)` enforces an explicit application byte limit (`CollectError::PayloadLimit`).
  - Dropping an `ObjectPayload` after reading only part of its bytes does **not** corrupt stream framing: the next `reader.next().await?` drains any abandoned bytes before decoding the following `ObjectHead` ([`subgroup.rs`](https://github.com/opengensokyonet/mystia/blob/main/crates/mystia_session/src/subgroup.rs#L379-L432)).

### Stream credits, connection windows, and delivery timeouts

When configuring a transport beneath `mystia_session`, connection-level flow control must leave enough room so stalled data streams cannot starve control streams ([`mystia_session/src/lib.rs`](https://github.com/opengensokyonet/mystia/blob/main/crates/mystia_session/src/lib.rs#L4-L10), [`tests/session/windows.rs`](https://github.com/opengensokyonet/mystia/blob/main/crates/mystia_session/tests/session/windows.rs#L4-L145)):

- For per-stream window `W` and receive credits `U` (unidirectional streams—including control, queued subgroups, unresolved aliases, and unclassified streams), `B` (peer bidirectional requests), and `L` (local bidirectional requests):
  - **Conservative reservation per direction**: `(U + B + L) * W` bytes leaves one full window for every stream even if all others stall.
  - **Sharp minimum for guaranteed progress on one stream**: `(U + B + L - 1) * W + 1` bytes.
- **Delivery timeouts**: `ObjectDeliveryTimeout` and `SubgroupDeliveryTimeout` parameters (plus per-object overrides) are enforced by the driver even while an application is paused or blocked on backpressure, and after `writer.finish()` while awaiting peer transport acknowledgment (verified with `mem::Config { manual_ack: true, .. }` in [`tests/session/windows.rs`](https://github.com/opengensokyonet/mystia/blob/main/crates/mystia_session/tests/session/windows.rs#L147-L240)).

## Failure and shutdown

- **Cancelling individual requests**: Call `req.cancel()` or drop the `Request` handle (`Drop::drop` invokes `self.cancel()`), stopping associated data streams with `StreamCode::CANCELLED`.
- **Orderly session close**: Calling `session.close(code, reason).await?` drives transport closure and waits until the `SessionDriver` completes ([`tests/session.rs`](https://github.com/opengensokyonet/mystia/blob/main/crates/mystia_session/tests/session.rs#L520-L541)). Always await both `SessionDriver` futures (or your local `SessionDriver` on a single-peer endpoint) alongside `close` so teardown cannot hang waiting on an unpolled driver.
- Match errors by operation. `ResponseError` covers request admission responses, `CollectError` covers payload collection and `CloseError` covers shutdown. The API uses `!` for impossible failures. The session crate no longer uses the `type_alias_impl_trait` nightly feature.

## Extensions and limitations

- **Protocol version**: Implements MOQT `draft-ietf-moq-transport-23`.
- The two network adapters require `std`. The session core and memory transport also support `no_std` with `alloc` when defaults are disabled.
- **Application responsibilities**: Authorization policies, relay fanout scheduling, and matching shared track aliases to downstream subscriptions belong to the host application rather than `mystia_session`.

## Reference

- **Crate catalog & features**: [Package Index](/docs/0.1-alpha/crates/package-index/), [Feature Matrix](/docs/0.1-alpha/crates/feature-matrix/), [Platform & `no_std` Support](/docs/0.1-alpha/crates/platform-and-no-std/)
- **Shared primitives**: [Nitori Foundations](/docs/0.1-alpha/nitori/)
- **Related protocol guides**: [QUIC Transport (`sakuya`)](/docs/0.1-alpha/guides/quic/), [WebTransport (`hatate`)](/docs/0.1-alpha/guides/webtransport/)
- **Repository source files**:
  - [`mystia/crates/mystia_session/src/lib.rs`](https://github.com/opengensokyonet/mystia/blob/main/crates/mystia_session/src/lib.rs) — session contract, window bounds, and `Session::new`
  - [`mystia/crates/mystia_session/src/request/handle.rs`](https://github.com/opengensokyonet/mystia/blob/main/crates/mystia_session/src/request/handle.rs) — `subscribe`, `publish`, `publish_namespace`, and `Drop` cancellation
  - [`mystia/crates/mystia_session/src/subgroup.rs`](https://github.com/opengensokyonet/mystia/blob/main/crates/mystia_session/src/subgroup.rs) & [`subgroup/writer.rs`](https://github.com/opengensokyonet/mystia/blob/main/crates/mystia_session/src/subgroup/writer.rs) — `SubgroupReader`, `ObjectPayload`, `SubgroupWriter`, and `ObjectPayloadSink`
  - [`mystia/crates/mystia_session/tests/session.rs`](https://github.com/opengensokyonet/mystia/blob/main/crates/mystia_session/tests/session.rs) — duplex streaming, independent namespace announcements, and close completion
  - [`mystia/crates/mystia_session/tests/session/windows.rs`](https://github.com/opengensokyonet/mystia/blob/main/crates/mystia_session/tests/session/windows.rs) — sharp window bounds and delivery timeout enforcement
