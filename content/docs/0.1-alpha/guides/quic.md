---
title: "QUIC Transport (sakuya)"
linkTitle: "QUIC Transport"
weight: 20
toc: true
aliases:
  - /docs/crates/quic/
  - /docs/guides/quic/
params:
  docsCrates:
    - sakuya
    - kasen
    - nitori
---

## What you will build

In this guide you will:

1. Run a real QUIC v1 and QUIC v1-to-v2 compatible negotiation file transfer locally over `sakuya`'s in-memory loopback network, inspecting packet header versions and qlog output.
2. Understand the explicit task topology of a `sakuya` endpoint—UDP binding drivers, stateless Version Negotiation, bounded server admission, per-connection drivers, concurrent `kasen_handshake` tasks, and application handles.
3. Exchange data over bidirectional streams and unreliable `DATAGRAM` frames with queue-full backoff and receive deadlines.
4. Configure opt-in QUIC extensions across four layers, set up full QUIC v2 compatible negotiation, and understand `sakuya_recovery_v1`'s per-path loss recovery and path management model.

## Requirements

- [sakuya](https://github.com/opengensokyonet/sakuya) `0.1.0-alpha.2` provides 40 QUIC packages. Use individual crates for each part of your connection.
- **Toolchain**: Nightly Rust (`nightly-2026-12-22`, Rust 2024 edition).
- **Local loopback test prerequisites**: A cloned `sakuya` repository plus `bash` and `openssl` in `PATH` (used by `verification/interop/certs.sh` to generate ephemeral test certificates).
- **Subcrate dependencies for custom compositions**: Declarative macros `sakuya_connection::composition!` and `sakuya_connection_defaults::{host_choices!, extension_choices!}` expand into paths under the `sakuya_*` subcrates, so applications defining custom connection compositions depend directly on the required `sakuya_*` subcrates.
- **Note on consumer scope**: The runnable loopback test below lives inside `sakuya_interop` and uses workspace-internal test support (`sakuya_test_support::network::MemoryNetwork`). It is an in-repository walkthrough rather than a standalone `crates.io` consumer binary.

For a UDP endpoint, start with these packages and add the [connection parts](/docs/0.1-alpha/crates/package-index/#quic-transport-sakuya) used in your composition.

```toml
[dependencies]
sakuya_connection = "0.1.0-alpha.2"
sakuya_connection_handshake = "0.1.0-alpha.2"
sakuya_endpoint_v1 = "0.1.0-alpha.2"
sakuya_link = "0.1.0-alpha.2"
sakuya_udp_tokio = "0.1.0-alpha.2"
kasen_handshake = "0.1.0-alpha.2"
nitori_io = "0.1.0-alpha.3"
```

## Connection model

The default UDP binding accepts traffic only from specified peers. Use `UdpBindingConfig::server()` to accept new peers. Dropping the last `LinkBinding` handle stops admission and releases the backlog. Existing links stay usable. Call `LinkBinding::end` to terminate them too.

Stream readers implement `nitori_io::Read`, `ReadChunk`, `AtEnd` and `ExactLen`. Writers implement `Write` and `Flush`. Flushing hands bytes to the transport. It does not confirm peer receipt.


`sakuya` keeps socket loops, stateless replies, TLS handshakes, and connection state machines as explicit async tasks owned by the host rather than hidden background threads. That makes scheduling, memory quotas, cancellation, and shutdown directly observable:

```mermaid
flowchart TD
    UDP["UDP Socket (sakuya_udp_tokio) or MemoryBinding"]
    EP["Endpoint&lt;E&gt; + BindingDriver Task (DCID routing &amp; unmatched queues)"]
    VN["serve_versions Task (Stateless Version Negotiation)"]
    ADM["Admission Task (Waiting Initials, 0-RTT Semaphore, Bounded Stateless Replies)"]
    START["Started { connection, handshake }"]
    SCD["ConnectionDriver Task (Packets, Timers, Recovery, 3xPTO Drain)"]
    TLS["SharedHandshakeIo Task (kasen_handshake over CRYPTO frames + Tickets)"]
    APP["ConnectionHandle (handle.established().await -> Streams / Datagrams / Close)"]

    UDP --> EP
    EP -->|Unmatched Version| VN
    EP -->|Server Initials| ADM
    EP -->|Client connect_link| START
    ADM -->|initial_arrived -> start| START
    START -->|Arc&lt;Mutex&lt;driver&gt;&gt;| SCD
    START -->|started.handshake| TLS
    START -->|handle| APP
```

- **Endpoint & bindings**: `Endpoint::new(config, routing_config, receiver)` creates a shared routing domain. Each socket added via `add_connect_only_binding` (client) or `add_accepting_binding` (server) returns a `BindingDriver` task that must be polled concurrently.
- **Server admission**: Incoming unmatched Initial packets flow through `InitialQueue` into a host-owned admission task that enforces incoming connection capacity, separate 0-RTT early-attempt quotas, and bounded stateless reply sending (`Retry` / `INVALID_TOKEN`) before handing ready attempts to the application.
- **Per-connection cooperation**: Starting a connection returns `Started { connection, handshake }`. Wrap `started.connection` in `Arc<Mutex<_>>` (or single-threaded `Rc<RefCell<_>>`) to claim the `ConnectionDriver` before constructing a `ConnectionHandle`, wrap `started.handshake` in `SharedHandshakeIo`, and run the connection driver, `kasen_handshake`, and optional preferred-address migration concurrently until the connection closes. Application code awaits `handle.established().await` to obtain the established layer.

## Working example

### Runnable example: QUIC v1 and v1→v2 compatible negotiation loopback

From a clean checkout of `sakuya`, run the in-memory loopback tests:

```sh
cargo test -p sakuya_interop --lib loopback -- --nocapture
```

Both tests (`ordinary_transfer_stays_on_v1` and `v2_negotiates_from_v1_and_transfers_a_file`) run the full `hq-interop` client and server over `MemoryNetwork` without requiring root privileges or host routing rules. They verify:

- Ephemeral certificate generation and TLS 1.3 handshake completion within a 10-second timeout.
- Byte-for-byte download of a 1,024-byte file (`[0x5a; 1024]`).
- Long-header packet versions on the wire (`Initial 0x00000001` followed by `Handshake 0x00000001` for v1, or `Initial 0x00000001` upgrading to `Handshake 0x6b3343cf` for v2).
- `quic:parameters_set` qlog entries on both client and server confirming that disabled opt-in extensions (`max_datagram_frame_size`, `reset_stream_at`, `grease_quic_bit`) are omitted on the wire, and that the `v2` run records `version_information` choosing `6b3343cf`.

**Integration excerpt** — core loopback orchestration from [`sakuya/crates/sakuya_interop/src/loopback.rs`](https://github.com/opengensokyonet/sakuya/blob/main/crates/sakuya_interop/src/loopback.rs#L80-L190):

```rust
let serve = server::run(
    server,
    ServerTestCase::from_name(name).unwrap(),
    Some(server_log.clone()),
    &www,
);
let fetch = client::run(
    client,
    ClientTestCase::from_name(name).unwrap(),
    vec![vec![Url::parse("https://localhost:443/file").unwrap()]],
    Some(client_log.clone()),
    &downloads,
);
let result = tokio::time::timeout(
    Duration::from_secs(10),
    select(Box::pin(serve), Box::pin(fetch)),
)
.await
.unwrap();
match result {
    Either::Left(_) => panic!("server stopped before the client"),
    Either::Right((code, _)) => assert_eq!(code, ExitCode::SUCCESS),
}
assert_eq!(fs::read(downloads.join("file")).unwrap(), content);
check_packets(&network, server_addr, 1, version);
check_packets(&network, client_addr, version, version);
```

### Integration excerpt: Endpoint setup and client task ownership

`Endpoint::new` takes three arguments: `EndpointConfig<E>`, `RoutingConfig`, and the unmatched-datagram receiver (`queues.receiver`). A connect-only client pauses the unmatched queue so unsolicited packets are never retained, spawns the `BindingDriver` future directly, and establishes task reclamation **before** any fallible `connect_link`, `start`, or stream I/O call—registering every spawned connection task in a `closing` list so closing periods, handshake/migration failures, and binding shutdown are always observed and reclaimed even on early error.

**Integration excerpt** — requires `EndpointChoices` (`protocol::Udp`), client composition (`protocol::Client`), `ServerTarget`, and TLS configuration `tls_config`. Because this excerpt uses `tokio::task::spawn_local`, it **must run inside a `tokio::task::LocalSet`** (for example via `LocalSet::new().run_until(...)`, not a bare multi-threaded Tokio runtime). Full implementation in [`sakuya/crates/sakuya_interop/src/client.rs`](https://github.com/opengensokyonet/sakuya/blob/main/crates/sakuya_interop/src/client.rs#L247-L377) and [`sakuya/crates/sakuya_endpoint_v1/src/endpoint.rs`](https://github.com/opengensokyonet/sakuya/blob/main/crates/sakuya_endpoint_v1/src/endpoint.rs#L62-L83):

```rust
use bytes::Bytes;
use futures_util::future::{join3, join_all};
use nitori_io::calls::WriteAllHostExt as _;
use sakuya_connection::{
    prelude::*,
    connection_driver::ConnectionDriver,
    v1::application_handles::connection::ConnectionHandle,
};
use sakuya_connection_handshake::connection_io::{HandshakeIo, SharedHandshakeIo};
use sakuya_endpoint_v1::{
    binding::BindingStopReason,
    config::BindingDeclarations,
    endpoint::Endpoint,
    unmatched::{RoutingConfig, queue::queued},
};
use std::{num::NonZeroUsize, sync::{Arc, Mutex}, time::Duration};

// 1. Create the endpoint with explicit config, routing config, and unmatched receiver.
let queues = queued::<protocol::Udp>(NonZeroUsize::MIN);
queues.control.pause();
let endpoint = Endpoint::<protocol::Udp>::new(
    protocol::endpoint_config(),
    RoutingConfig::default(),
    queues.receiver,
)?;
let (binding, binding_driver) =
    endpoint.add_connect_only_binding(socket, BindingDeclarations::default())?;
// `binding_driver` is a Future<Output = BindingStopReason<_>>; requires a Tokio `LocalSet`.
let mut binding_task = tokio::task::spawn_local(binding_driver);

// 2. Register every connection teardown future BEFORE any early-exit operation.
let mut closing = Vec::new();
let run_result: Result<(), Box<dyn std::error::Error>> = async {
    let link = binding.connect_link(server_addr).await?;
    let started = link.configure::<protocol::Client>(client_config, target).start()?;

    let handshake_deadline = tokio::time::Instant::now() + Duration::from_secs(30);
    let shared = Arc::new(Mutex::new(started.connection));
    let conn_driver = ConnectionDriver::new(shared.clone())?;
    let handle = ConnectionHandle::new(shared)?;
    let migration = sakuya_connection_migration::migrate_to_preferred_address(handle.clone());
    let io = SharedHandshakeIo::new(HandshakeIo::new(started.handshake), handle.clone());
    let handshake = async move {
        // Extract diagnostics immediately and drop `RunHandshakeError`: on
        // `Configuration` error, `kasen_handshake` returns `io`, so retaining
        // the error inside `join3` would keep the handshake stream open.
        kasen_handshake::client::handshake(io, tls_config)
            .await
            .err()
            .map(|err| err.to_string())
    };

    // 3. Spawn and register the cooperating connection tasks BEFORE awaiting application work.
    let mut conn_task = tokio::task::spawn_local(async move {
        let (conn_end, tls_failure, migration_res) =
            join3(conn_driver, handshake, migration).await;
        (conn_end, tls_failure, migration_res)
    });
    closing.push(async move {
        match tokio::time::timeout(Duration::from_secs(30), &mut conn_task).await {
            Ok(Ok((conn_end, tls_failure, migration_res))) => {
                if let Some(failure) = tls_failure {
                    return Err(format!(
                        "TLS task failed (connection close reason: {conn_end:?}): {failure}"
                    )
                    .into());
                }
                migration_res?;
                Ok::<(), Box<dyn std::error::Error>>(())
            }
            Ok(Err(join_err)) => Err(join_err.into()),
            Err(_) => {
                conn_task.abort();
                let _ = conn_task.await;
                Err("QUIC connection did not finish closing within 30s".into())
            }
        }
    });

    // 4. Bound 1-RTT establishment with `handshake_deadline`, run streams, and always close.
    let app_result: Result<(), Box<dyn std::error::Error>> = async {
        let layer = tokio::time::timeout_at(handshake_deadline, handle.established())
            .await
            .map_err(|_| "QUIC handshake timed out")??;
        let (mut writer, mut reader) = layer.open_bi().await?;
        writer.write_all_unpin(Bytes::from_static(b"GET /file\r\n"), ()).await?;
        writer.close()?;
        // ... read response chunks with reader.read_chunk_unpin(...) ...
        let _ = &mut reader;
        Ok(())
    }
    .await;
    handle.close(AppClose(0));
    app_result
}
.await;

// 5. Always reclaim registered connections, close the endpoint, and verify the binding driver.
let mut teardown_error: Option<Box<dyn std::error::Error>> = None;
for result in join_all(closing).await {
    if let Err(err) = result {
        teardown_error.get_or_insert(err);
    }
}
drop(binding);
endpoint.close();
let binding_result: Result<(), Box<dyn std::error::Error>> =
    match tokio::time::timeout(Duration::from_secs(10), &mut binding_task).await {
        Ok(Ok(BindingStopReason::EndpointStopped)) => Ok(()),
        Ok(Ok(BindingStopReason::BindingEnded(err))) => Err(err.into()),
        Ok(Err(join_err)) => Err(join_err.into()),
        Err(_) => {
            binding_task.abort();
            let _ = binding_task.await;
            Err("UDP binding driver did not stop within 10s".into())
        }
    };

// Surface TLS/teardown, binding, and application diagnostics without masking any failure.
let mut errors: Vec<String> = Vec::new();
if let Some(err) = teardown_error {
    errors.push(format!("connection teardown: {err}"));
}
if let Err(err) = binding_result {
    errors.push(format!("binding driver: {err}"));
}
if let Err(err) = run_result {
    errors.push(format!("application: {err}"));
}
if !errors.is_empty() {
    return Err(errors.join("; ").into());
}
```

### Integration excerpt: Server admission and stateless replies

A server endpoint must keep consuming `InitialQueue` even at full capacity because a newly arriving Initial packet may belong to an already-registered receiver waiting for its first Initial. [`sakuya/crates/sakuya_interop/src/server/admission.rs`](https://github.com/opengensokyonet/sakuya/blob/main/crates/sakuya_interop/src/server/admission.rs#L88-L184) separates four concerns inside one admission loop:

1. **Active incoming capacity (`waiting` + unread `ready` channel slots)**: Passed as `ServerLoad` to `admission.check(input, &retry, load)`. When at capacity, new connections are not registered, yet `admission.check` still runs so waiting receivers get their Initial.
2. **Separate 0-RTT incoming quota**: Attempts with `checked.facts().born_from_zero_rtt` acquire a permit from a dedicated `Semaphore` (`quotas.zero_rtt_incoming_limit`) held until the application accepts the attempt.
3. **Bounded stateless replies (`sending`)**: `Retry` and `INVALID_TOKEN` responses draw from a bounded `FuturesUnordered` capped at `quotas.retry_send_set_capacity`, preventing unbounded send backlogs under spoofed traffic.
4. **Independent Version Negotiation**: `serve_versions(queues.versions, AwsLcBackend, quotas.version_negotiation_send_set_capacity)` runs in its own task on the server `JoinSet`.

**Integration excerpt** — core admission loop structure from [`sakuya_interop/src/server/admission.rs`](https://github.com/opengensokyonet/sakuya/blob/main/crates/sakuya_interop/src/server/admission.rs#L125-L184) (full helper functions `wait` and `send` live in that file):

```rust
let load = ServerLoad {
    waiting: waiting.len() + (capacity.get() - ready.capacity()),
    capacity,
};
match admission.check(*input, &retry, load) {
    Ok(InitialDisposition::Offered | InitialDisposition::Released(_)) => continue,
    Ok(InitialDisposition::Reply(reply)) => {
        if sending.len() < quotas.retry_send_set_capacity.get() {
            sending.push(send(reply));
        }
    }
    Ok(InitialDisposition::Continue(checked)) => {
        if load.waiting >= capacity.get() {
            continue;
        }
        let permit = if checked.facts().born_from_zero_rtt {
            let Ok(permit) = early.clone().try_acquire_owned() else { continue };
            Some(permit)
        } else {
            None
        };
        if let Ok(Some(registered)) = checked.register() {
            waiting.push(wait(registered, permit));
        }
    }
    Err(error) => eprintln!("admission failed: {error}"),
}
```

### Integration excerpt: Unreliable DATAGRAM exchange

Unreliable QUIC datagrams (RFC 9221) require checking negotiated `datagram_limits()`, binding the writer as **`mut`** (because `sync_send_unpin` takes `&mut self`), handling `SendDatagramError::QueueFull` with backoff, and bounding receive waits with an explicit deadline so lost datagrams do not stall the task forever.

**Integration excerpt** — assumes an established `layer` whose composition includes `sakuya_connection_datagram::Part` and where both peers negotiated `max_datagram_frame_size`. Full retry loop lives in [`sakuya_interop/src/client.rs`](https://github.com/opengensokyonet/sakuya/blob/main/crates/sakuya_interop/src/client.rs#L69-L105) and [`sakuya_interop/src/client/datagrams.rs`](https://github.com/opengensokyonet/sakuya/blob/main/crates/sakuya_interop/src/client/datagrams.rs#L46-L115):

```rust
use bytes::Bytes;
use nitori_io::{
    ReceiveItemHostExt as _,
    calls::{SendError, SendHostExt as _},
};
use sakuya_connection_datagram::application::{Datagrams as _, SendDatagramError};
use std::time::Duration;

// Propagate `LayerEndedError` from `datagram_limits()`; `Ok(None)` means the peer
// did not negotiate DATAGRAM support.
if let Some(limits) = layer.datagram_writer().datagram_limits()? {
    let mut writer = layer.datagram_writer();
    let mut reader = layer.datagram_reader();
    let payload = Bytes::from(vec![0x42; limits.guaranteed.min(64)]);
    let deadline = tokio::time::Instant::now() + Duration::from_secs(2);

    // 1. Send with bounded retry on a full send queue (checking `deadline` before every attempt).
    let mut sent = false;
    for _ in 0..3 {
        let Some(remaining) = deadline.checked_duration_since(tokio::time::Instant::now()) else {
            return Err("timed out before sending DATAGRAM".into());
        };
        match writer.sync_send_unpin(payload.clone(), ()) {
            Ok(_ticket) => {
                sent = true;
                break;
            }
            Err(SendError::Receiver { source: SendDatagramError::QueueFull }) => {
                tokio::time::sleep(remaining.min(Duration::from_millis(1))).await;
            }
            Err(error) => return Err(error.into()),
        }
    }
    if !sent {
        return Err("DATAGRAM send queue remained full after bounded retries".into());
    }

    // 2. Bound waits for unreliable replies and handle both layer-end errors and timeouts.
    //    Per `sakuya_connection_datagram::application::Datagrams::Reader`, once the layer
    //    ends and queued datagrams are drained, `receive_item_unpin` fails with
    //    `LayerEndedError`—it never terminates normally with `None`.
    match tokio::time::timeout_at(deadline, reader.receive_item_unpin()).await {
        Ok(Ok(Some(item))) => assert_eq!(item.value, payload),
        Ok(Ok(None)) => unreachable!("datagram reader reports layer end via Err(LayerEndedError)"),
        Ok(Err(error)) => return Err(error.into()),
        Err(_) => return Err("timed out waiting for unreliable DATAGRAM reply".into()),
    }
}
```

## How it works

### Four-layer extension progression

Enabling an optional QUIC extension in `sakuya` progresses through four explicit layers so unused extensions neither bloat binaries nor leak unwanted transport parameters onto the wire:

- **1. Cargo features** — Compiles the extension crate, default choices, and optional qlog event serializers. `sakuya_connection_defaults = { version = "0.1.0-alpha.2", features = ["datagram", "reset_stream_at"] }`; `sakuya_connection_datagram = { version = "0.1.0-alpha.2", features = ["qlog"] }`.
- **2. Static composition** — Includes the extension `Part` in the connection type list, `EndpointParts`, and `QlogWriterParts`. `List![v1::Part, datagram::Part, reset_stream_at::Part]`.
- **3. Local advertisement** — Opts in per connection by passing the extension's transport parameter in connection args (all default to off). `DatagramConnectionArgs { transport_parameters: list![enable.then(|| MaxDatagramFrameSize::new(...))], .. }`.
- **4. Peer negotiation & runtime** — Activates behavior only when both peers negotiate support; handles report negotiated limits or absence. `writer.datagram_limits()` returns `Ok(Some(limits))` only when the peer advertised support.

### Complete QUIC v2 and Compatible Version Negotiation setup

Switching a `sakuya` endpoint to QUIC v2 (RFC 9369) or v1-to-v2 Compatible Version Negotiation (RFC 9368) requires **more than replacing `v1::Part`**. By default, `EndpointChoices::VersionRecognizer` is `V1` ([`sakuya_endpoint_v1/src/choices.rs`](https://github.com/opengensokyonet/sakuya/blob/main/crates/sakuya_endpoint_v1/src/choices.rs#L91-L105)), so the routing domain will not recognize v2 long headers unless all five pieces are updated consistently for the suite you choose ([`sakuya_connection_v2/src/lib.rs`](https://github.com/opengensokyonet/sakuya/blob/main/crates/sakuya_connection_v2/src/lib.rs#L1-L76)):

- **1. `EndpointChoices::VersionRecognizer`** — Use `sakuya_packet_protection_v2::V1OrV2Recognizer` for compatible negotiation or `sakuya_packet_protection_v2::V2` for strict v2.
- **2. Connection root part** — Use `CompatibleV1V2Part` for compatible negotiation or `OnlyV2Part` for strict v2.
- **3. Endpoint root part** — Use `VersionNegotiationPart<CompatibleV1V2>` for compatible negotiation or `VersionNegotiationPart<OnlyV2>` for strict v2.
- **4. Qlog root part** *(requires `sakuya_connection_v2` `qlog` feature)* — Use `CompatibleV1V2QlogPart` for compatible negotiation or `OnlyV2QlogPart` for strict v2.
- **5. `RoutingConfig` & root configs** — Use `[V1OrV2::V2.version(), V1OrV2::V1.version()]`; `VersionNegotiation{Server,Client}Config<..., CompatibleV1V2>` for compatible negotiation or `[V2.version()]`; `VersionNegotiation{Server,Client}Config<..., OnlyV2>` for strict v2.

Do not mix `OnlyV2Part` with `CompatibleV1V2` endpoint/qlog parts or configs—pick one suite consistently across all five layers. Both `CompatibleV1V2QlogPart` and `OnlyV2QlogPart` are feature-gated behind `sakuya_connection_v2`'s `qlog` feature:

```toml
[dependencies]
sakuya_connection_v2 = { version = "0.1.0-alpha.2", features = ["qlog"] }
sakuya_endpoint_v1 = "0.1.0-alpha.2"
sakuya_packet_protection_v2 = "0.1.0-alpha.2"
sakuya_wire_v1 = "0.1.0-alpha.2"
```

**Integration excerpt** — Compatible v1→v2 setup from [`sakuya/crates/sakuya_interop/src/composition/v2.rs`](https://github.com/opengensokyonet/sakuya/blob/main/crates/sakuya_interop/src/composition/v2.rs#L1-L45) (requires `sakuya_connection_v2` with `features = ["qlog"]`):

```rust
use sakuya_connection_v2::{CompatibleV1V2, CompatibleV1V2Part, CompatibleV1V2QlogPart};
use sakuya_endpoint_v1::{
    unmatched::RoutingConfig,
    v1::ConnectionConfig,
    version_negotiation_part::{
        VersionNegotiationClientConfig, VersionNegotiationPart, VersionNegotiationServerConfig,
    },
};
use sakuya_packet_protection_v2::{V1OrV2, V1OrV2Recognizer};
use sakuya_wire_v1::header::LongHeaderVersion as _;

// EndpointChoices::VersionRecognizer = V1OrV2Recognizer
// Connection root part: CompatibleV1V2Part
// Endpoint root part:   VersionNegotiationPart<CompatibleV1V2>
// Qlog root part:       CompatibleV1V2QlogPart

pub fn v2_routing_config() -> RoutingConfig {
    let versions = vec![V1OrV2::V2.version(), V1OrV2::V1.version()];
    RoutingConfig {
        offered_versions: versions.clone(),
        fully_deployed_versions: Some(versions),
        ..Default::default()
    }
}

fn server_root(
    base: ConnectionConfig<ServerChoices, Parts>,
) -> VersionNegotiationServerConfig<ServerChoices, Parts, CompatibleV1V2> {
    VersionNegotiationServerConfig::new(base, Default::default())
}

fn client_root(
    base: ConnectionConfig<ClientChoices, Parts>,
) -> VersionNegotiationClientConfig<ClientChoices, Parts, CompatibleV1V2> {
    VersionNegotiationClientConfig::new(base, Default::default())
}
```

### Recovery and path management

`sakuya_recovery_v1` implements RFC 9002 loss detection, pacing, replaceable congestion control (`NewReno`, `CUBIC`, and `BBRv3`), ECN policies, and DPLPMTUD datagram-size probing without reading a system clock directly—time is passed as a generic instant `I: Ord + Sub<Output = Duration>` ([`sakuya_recovery_v1/src/lib.rs`](https://github.com/opengensokyonet/sakuya/blob/main/crates/sakuya_recovery_v1/src/lib.rs#L1-L42)):

- **Per-link-path recovery state**: Each **link path** (a concrete local/peer network route) owns one `RttEstimator`, one combined congestion controller / pacer / PTO / ECN policy value (defaulting to `CubicRecoveryFactory`), and one `PmtuPolicy`.
- **RTT sampling and loss detection vs. PTO**:
  - When an ACK acknowledges a newly largest packet on a link path, `RttSample` feeds `RttEstimator` (`latest_rtt`, `smoothed_rtt`, `rttvar`, `min_rtt`).
  - **Loss thresholds** declare packets lost once a later packet on that link path exceeds the packet threshold (`PacketThreshold::RECOMMENDED` = 3, per [`loss.rs`](https://github.com/opengensokyonet/sakuya/blob/main/crates/sakuya_recovery_v1/src/loss.rs#L20-L40)) or once `loss_delay` (`9/8 × max(latest_rtt, smoothed_rtt)`, clamped by timer granularity) has elapsed since transmission ([`loss_detection.rs`](https://github.com/opengensokyonet/sakuya/blob/main/crates/sakuya_recovery_v1/src/loss_detection.rs#L1-L32)). Declared losses mark frames for retransmission and feed congestion signals to the path's controller: **NewReno** and **CUBIC** enter a recovery period and reduce `cwnd` once per recovery period (`× 1/2` in NewReno; `× β_cubic` in CUBIC, with spurious-loss undo), whereas **BBRv3** updates its delivery-rate / `min_rtt` / inflight-bound model and paces according to its state (`Startup` / `Drain` / `ProbeBW` / `ProbeRTT`) rather than halving `cwnd` on every loss (persistent congestion still drops to the minimum window per RFC 9002 §7.6.2).
  - **Probe Timeout (PTO)** fires when ack-eliciting packets remain unacknowledged and no loss threshold has triggered yet (for example on tail loss). PTO sends probe packets to elicit ACKs without immediately reducing the congestion window.
- **Pacing and congestion window**: Both limits gate packet transmission together. `PacedNewReno` and `PacedCubic` combine a window controller with a token-bucket pacer, while `Bbr` (BBRv3) implements its own pacing directly.
- **Logical paths vs. link paths (Multipath QUIC)**: Under RFC 10069 (`sakuya_connection_multipath`), a **logical path** (identified by `PathId`) owns its own 1-RTT packet number space, connection ID sequence, and peer/local usage status (`PATH_STATUS_AVAILABLE` / `PATH_STATUS_BACKUP`). A **link path** represents the underlying network 4-tuple carrying packets and holds the RTT, congestion, pacing, and PMTU state.

```mermaid
sequenceDiagram
    participant App as Application / Stream
    participant Path as Link Path Recovery (cwnd + Pacer + RTT)
    participant Net as Peer over Network

    App->>Path: Queue stream data
    Note over Path: Pacer & cwnd permit send (PN 10..=14)
    Path->>Net: Send PN 10, PN 11 (lost), PN 12, PN 13, PN 14
    Net-->>Path: ACK 10, 12, 13, 14 (RTT sample updates smoothed_rtt)
    Note over Path: Largest acked 14 - 11 >= 3 (packet threshold) declares PN 11 lost (or loss_delay if fewer packets follow)
    Path->>Path: Mark frames for retransmission & signal controller (NewReno/CUBIC recovery cut; BBRv3 model/inflight update)
    Path->>Net: Retransmit stream frames in PN 15
    Note over Path: If tail packet PN 15 receives no ACK -> PTO expires
    Path->>Net: Send PTO probe (elicits ACK without immediate cwnd cut)
    Note over Path: On migration / multipath failure -> switch active link path (fresh RTT/cwnd/PMTU)
```

## Failure and shutdown

- **Connection close and 3×PTO draining**: Calling `handle.close(app_close)` sends `CONNECTION_CLOSE` and moves the connection into its closing period (at least 3×PTO per RFC 9000 §10.2). Always keep polling `ConnectionDriver` (with a bounded timeout such as 30 seconds) until it exits so retransmitted peer packets receive `CONNECTION_CLOSE`.
- **Reclaiming tasks on early exit**: Spawn the connection driver, `kasen_handshake`, and migration future before running application I/O. If an application error occurs, close the handle, await the task with a timeout, and call `.abort()` + `.await` on timeout so no background task leaks.
- **Endpoint shutdown and diagnostics**: `endpoint.close()` closes the unmatched receiver and interrupts pending Initial/ClientHello waits while letting existing connections finish draining; binding drivers finish once the final registration is released. Inspect `endpoint.dropped_input_counts()` to monitor refusals at incoming, unclaimed, or receive-area byte limits.

## Extensions and limitations

The following extensions default to off on the wire.

- **Unreliable `DATAGRAM` ([RFC 9221](https://www.rfc-editor.org/rfc/rfc9221))** — `sakuya_wire_datagram`, `sakuya_connection_datagram`. Enable with `MaxDatagramFrameSize` in `DatagramConnectionArgs`.
- **QUIC Bit Greasing ([RFC 9287](https://www.rfc-editor.org/rfc/rfc9287))** — `sakuya_wire_grease_quic_bit`, `sakuya_connection_grease_quic_bit`. Enable with `GreaseQuicBitConnectionArgs::enabled(...)`.
- **Reliable Stream Reset (`RESET_STREAM_AT`)** — `sakuya_wire_reset_stream_at`, `sakuya_stream_reset_stream_at`, `sakuya_connection_reset_stream_at`. Enable with `ResetStreamAt` in `ResetStreamAtConnectionArgs`.
- **Multipath QUIC ([RFC 10069](https://www.rfc-editor.org/rfc/rfc10069))** — `sakuya_wire_multipath`, `sakuya_packet_protection_multipath`, `sakuya_connection_multipath`. Enable with a path budget (`initial_max_path_id`) in `MultipathConnectionArgs`.
- **Address Discovery (`OBSERVED_ADDRESS`)** — `sakuya_wire_address_discovery`, `sakuya_connection_address_discovery`. Enable with `AddressDiscovery` in `AddressDiscoveryConnectionArgs`.

- **Interoperability vs. spec status**: Core QUIC v1, v2 compatible negotiation, Retry, key updates, ECN, IPv6, and connection migration (`rebind-port`, `rebind-addr`, `connectionmigration`) are exercised by the 21 default scenarios in the [QUIC Interop Runner](/docs/0.1-alpha/interop-and-verification/). `DATAGRAM` (RFC 9221) and `RESET_STREAM_AT` are verified separately by the dedicated extension interop suite against `quic-go` ([`sakuya/verification/interop/`](https://github.com/opengensokyonet/sakuya/tree/main/verification/interop)). `grease_quic_bit`, Multipath QUIC, and Address Discovery are verified by `sakuya` (and [`yukari`](/docs/0.1-alpha/guides/nat-traversal/) for Multipath + Address Discovery) integration tests.
- Only `sakuya_var_int` is checked on `x86_64-unknown-none`. The connection and endpoint stack requires `std`.

## Reference

- **Crate catalog & features**: [Package Index](/docs/0.1-alpha/crates/package-index/), [Feature Matrix](/docs/0.1-alpha/crates/feature-matrix/), [Platform & `no_std` Support](/docs/0.1-alpha/crates/platform-and-no-std/)
- **Shared primitives**: [Nitori Foundations](/docs/0.1-alpha/nitori/)
- **Related protocol guides**: [TLS 1.3 (`kasen`)](/docs/0.1-alpha/guides/tls/), [NAT Traversal (`yukari`)](/docs/0.1-alpha/guides/nat-traversal/), [HTTP/3 (`hatate`)](/docs/0.1-alpha/guides/http/http3/), [WebTransport (`hatate`)](/docs/0.1-alpha/guides/webtransport/)
- **Verification**: [Interoperability & Verification](/docs/0.1-alpha/interop-and-verification/)
- **Repository source files**:
  - [`sakuya/crates/sakuya_interop/src/loopback.rs`](https://github.com/opengensokyonet/sakuya/blob/main/crates/sakuya_interop/src/loopback.rs) — runnable v1 & v1→v2 loopback file transfer
  - [`sakuya/crates/sakuya_interop/src/composition.rs`](https://github.com/opengensokyonet/sakuya/blob/main/crates/sakuya_interop/src/composition.rs) & [`composition/v2.rs`](https://github.com/opengensokyonet/sakuya/blob/main/crates/sakuya_interop/src/composition/v2.rs) — static compositions and full v2 setup
  - [`sakuya/crates/sakuya_interop/src/client.rs`](https://github.com/opengensokyonet/sakuya/blob/main/crates/sakuya_interop/src/client.rs) & [`client/datagrams.rs`](https://github.com/opengensokyonet/sakuya/blob/main/crates/sakuya_interop/src/client/datagrams.rs) — client task lifecycle and datagram exchange
  - [`sakuya/crates/sakuya_interop/src/server/admission.rs`](https://github.com/opengensokyonet/sakuya/blob/main/crates/sakuya_interop/src/server/admission.rs) — bounded server admission and stateless replies
  - [`sakuya/crates/sakuya_endpoint_v1/src/endpoint.rs`](https://github.com/opengensokyonet/sakuya/blob/main/crates/sakuya_endpoint_v1/src/endpoint.rs) & [`choices.rs`](https://github.com/opengensokyonet/sakuya/blob/main/crates/sakuya_endpoint_v1/src/choices.rs) — `Endpoint::new` and `EndpointChoices`
  - [`sakuya/crates/sakuya_recovery_v1/src/lib.rs`](https://github.com/opengensokyonet/sakuya/blob/main/crates/sakuya_recovery_v1/src/lib.rs) — per-path recovery, congestion control, pacing, and PMTU
