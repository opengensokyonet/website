---
title: "NAT Traversal (yukari)"
linkTitle: "NAT Traversal"
weight: 30
toc: true
aliases:
  - /docs/crates/nat-traversal/
  - /docs/guides/nat-traversal/
params:
  docsCrates:
    - yukari
    - sakuya
    - nitori
---

## What you will build

In this guide you will integrate `yukari` onto a `sakuya` Multipath QUIC connection to establish direct peer-to-peer UDP paths across NATs while preserving a fallback relay path:

1. Compose `yukari_connection::Part` onto a `sakuya` Multipath QUIC connection with path-limit enforcement.
2. Run external address discovery over a separate QUIC Address Discovery (QAD) connection, feed observations into `SharedAddressTable`, and handle `Option<ObservationVersion>` table-closure states cleanly.
3. Drive the client and entity (server) hole-punching tasks concurrently alongside the Multipath QUIC connection.
4. Verify the concurrent traversal and recovery loops—including continuous candidate updates, retry backoff and quota cooldowns, direct-path keepalive and consent timeout, and continued application traffic over the retained forwarded path (`PathId::ZERO`).

## Requirements

NAT traversal in `yukari` is a negotiated Multipath QUIC extension, not a transparent drop-in wrapper for arbitrary connections. All **seven prerequisites** must hold for a connection to traverse NATs and fall back cleanly:

1. **Static Multipath + Yukari composition**: Both endpoints statically compose `sakuya_connection_multipath::Part` and `yukari_connection::Part` into their `sakuya` connection type list (with `CeilingPathLimitPolicy` on the entity/server host).
2. **Valid path budgets and role-specific Yukari arguments**: Both hosts configure Multipath path limits (`initial_max_path_id`), while `max_candidate_addresses` is **asymmetric by role**—configured **only** on the client via `YukariArgs::client(max_candidate_addresses, ...)` and **never** on the entity/server (`YukariArgs::entity(...)`).
3. **Peer negotiation**: Both peers negotiate Multipath QUIC during the QUIC handshake, and the client advertises a non-zero `max_candidate_addresses` parameter to the entity.
4. **Reachable initial forwarded path**: An initial UDP forwarder (relay) path exists so the peers can complete the Multipath QUIC handshake on `PathId::ZERO`.
5. **Concurrent external orchestration tasks**: Separate async tasks actively run address discovery (`drive_external_address_source`), discovery keep-alive (`keep_alive`), entity candidate publication and probing (`drive_entity_publisher`, `drive_entity_probes`), and client orchestration (`drive_client_beside`).
6. **Local-to-external address mapping**: Each host tracks its local socket addresses and maintains observed external mappings in `SharedAddressTable`.
7. **Retained forwarder path for fallback**: The initial forwarded path (`PathId::ZERO`) remains open and reachable while direct paths are probed and used; if the direct path fails, the connection can only continue over `PathId::ZERO` if that forwarder path is still alive.

The client sets a nonzero `MaxCandidateAddresses` with `YukariArgs::client(...)`. Receiving that parameter from the server fails negotiation with `NegotiationError::UnexpectedPeerParameter` (`TRANSPORT_PARAMETER_ERROR`).

The server uses `YukariArgs::entity(...)` and receives the client’s parameter. Configuring the parameter locally causes `NegotiationError::UnexpectedLocalParameter` (`INTERNAL_ERROR`).

- [yukari](https://github.com/opengensokyonet/yukari) `0.1.0-alpha.1` provides five libraries. The simulation and field tools `yukari_memory_network`, `yukari_test_support` and `yukari_udp_network` are available only in the source repository.
- **Toolchain & platform**: Nightly Rust (`nightly-2026-12-22`, Rust 2024 edition); requires `std` (currently no `no_std` target verification in `yukari`).

Add these crates directly. `yukari_wire` defines frames and parameters. `yukari_connection` attaches them to Multipath QUIC. `yukari_address_discovery` feeds QAD observations into `yukari_address`, and `yukari_hole_punching` coordinates publication and probes.

```toml
[dependencies]
yukari_wire = "0.1.0-alpha.1"
yukari_address = "0.1.0-alpha.1"
yukari_address_discovery = "0.1.0-alpha.1"
yukari_connection = "0.1.0-alpha.1"
yukari_hole_punching = "0.1.0-alpha.1"
```

## Connection model

A Yukari-enabled Multipath QUIC connection is **not** a one-shot linear sequence. Instead, it keeps the initial forwarded path (`PathId::ZERO`) alive as an always-retained baseline while three concurrent, repeating state-machine loops run alongside the connection:

![Concurrent NAT traversal lifecycle in yukari showing the always-retained PathId::ZERO baseline alongside three repeating loops for QAD discovery and candidate publication, client selection and retry backoff, and active direct-path keepalive with fallback and re-punching](/diagrams/nat-traversal-lifecycle.svg)

- **Retained baseline (`PathId::ZERO`)**: The Multipath QUIC handshake completes over the initial forwarded path, negotiating Multipath QUIC and Yukari (`NegotiationState::Enabled`). `PathId::ZERO` stays open for the lifetime of the connection to carry control frames and serve as the standby fallback path whenever no direct path is active.
- **Loop 1 — Continuous QAD observation & candidate publication/withdrawal**: Over a separate QAD QUIC connection (`OBSERVED_ADDRESS`), `QadAddressSource` and `drive_external_address_source` continuously stream `ExternalAddressChange::Observed` and `Lost` updates into `SharedAddressTable`, advancing per-local `ObservationVersion`, `published_version`, and `network_epoch`. On the entity side, `drive_entity_publisher` watches those updates (and probe-quota shortfalls) and continuously syncs `PublishTable`, emitting `CANDIDATE_ADDRESS` for new or higher-generation candidates and `WITHDRAW_CANDIDATE_ADDRESS` when mappings disappear or punch quota runs short.
- **Loop 2 — Candidate selection, `PAIR_PATH` probing & retry backoff/cooldown**: `drive_client_beside` (`ClientOrchestrator`) re-runs selection whenever connection events, observations, local addresses, `network_epoch`, or `next_deadline` wake it. Candidates are ordered `Open` > `Punch` > `Relay` and gated by `AddressFilterPolicy`, `withdrawn_blocked` generations, connection `ProbeTokenBucket` reserves, and per-target `TargetWaits`. Eligible pairs emit `StartPair` → `PAIR_PATH` (`PathId::new(k)`) while `drive_entity_probes` responds concurrently on the entity. Non-validating attempts loop back through bounded wait states instead of terminating:
  - **Start or probe failure** (`ValidationFailed`, link/claim failure, or abandoned path): escalates per-candidate exponential backoff (`2s` doubling up to `60s` by default) and rotates to the next local address.
  - **Quota refusal** (`QuotaExhaustedError`): waits for bucket refill (`Connection` / `TargetTableFull`) or arms per-target cooldown in `TargetWaits` (`UnvalidatedTarget`).
  - **RFC 10069 §2.2 connection refusals**: `MigrationRequired` backs off that `(entity, local)` pair while other local ends remain selectable; `HandshakeAddressForbidden` permanently excludes the handshake address for the connection.
  - **Withdrawn candidate (`CANDIDATE_ADDRESS_WITHDRAWN`)**: blocks retries for that candidate generation without adding backoff until the entity publishes a higher generation.
  - **Local network change (`notify_network_change`)**: pauses new selection for the `200ms` debounce window, then clears retry backoffs, pair refusals, and `TargetWaits`, and refills the probe token bucket.
- **Loop 3 — Active direct-path keepalive, abandonment fallback & re-punching**: When `PathId::new(k)` validates (`on_path_validated`), candidate backoff and `TargetWaits` clear and the direct path carries application streams and datagrams while `PathId::ZERO` remains backup. Each newly acknowledging packet (`on_new_ack`) resets the keepalive (`10s`) and consent (`30s`) timers; `10s` without a new ACK triggers `PingPath`. If `30s` elapse without a new ACK—or the direct uplink drops or NAT mapping expires—the path is abandoned (`PATH_UNSTABLE_OR_POOR`), application traffic continues seamlessly over `PathId::ZERO`, and the orchestrator records backoff and re-enters Loop 2 to establish a replacement direct path (`PathId::new(k+1)`) once cooldown, a new candidate generation, or a network change permits.
- **Two QUIC connections per host**: Each peer maintains (a) a discovery connection to a QAD server (`OBSERVED_ADDRESS`) that feeds `QadAddressSource`, and (b) the end-to-end Multipath QUIC connection between client and entity starting over the forwarder. Both connections share the same local socket binding so the NAT mapping observed by QAD reflects the socket used for hole punching.
- **No hidden background loops**: `drive_external_address_source` (using `QadAddressSource`), `keep_alive`, `drive_client_beside`, `drive_entity_publisher`, and `drive_entity_probes` are ordinary futures. They must be polled concurrently with the QUIC connection drivers (for example via `tokio::select!`).

## Working example

### Runnable example: Deterministic NAT traversal and fallback simulation

From a clean checkout of `yukari`, run the two in-memory tests that prove direct-path validation, failure injection, and fallback to the retained forwarder path:

```sh
# Direct gateway uplink severed -> 10s keepalive loss -> 30s consent timeout -> fallback on PathId::ZERO
cargo test -p yukari_memory_network --test hole_punching direct_path_consent_timeout_falls_back_to_forwarder

# Short NAT mapping timeout expires while idle -> candidate withdrawn -> fallback on PathId::ZERO
cargo test -p yukari_memory_network --test hole_punching idle_direct_path_past_nat_timeout_falls_back_to_forwarder
```

To exercise real UDP sockets across separate processes on loopback or multiple hosts, `yukari_udp_network` provides four binaries (`yukari_udp_forwarder`, `yukari_qad_provider`, `yukari_udp_entity`, `yukari_udp_client`)—run the forwarder and QAD provider in dedicated terminals before starting the entity and client, or run the rootless Linux nftables harness in `crates/yukari_udp_network/nat_lab/run.sh`.

### Integration excerpt: Composing `yukari_connection::Part` onto Multipath QUIC

Add `sakuya_connection_multipath::Part` and `yukari_connection::Part` to your `sakuya` connection and endpoint part lists. The entity (server) host implements `MultipathChoices` with `CeilingPathLimitPolicy` so path limits stay bounded under peer requests.

**Integration excerpt** — requires a `sakuya` endpoint type (`InMemory` or `Udp`), host handshake/choice definitions (`impl_v1_host!`), and `AeadAddressTokens` / `BoundedAddressTokenStore`. Full definitions live in [`yukari/crates/yukari_memory_network/tests/hole_punching/endpoint.rs`](https://github.com/opengensokyonet/yukari/blob/main/crates/yukari_memory_network/tests/hole_punching/endpoint.rs#L132-L165):

```rust
use nitori_hetero::list::List;
use sakuya_connection::v1;
use sakuya_connection_multipath::{self as mp, MultipathChoices};
use sakuya_endpoint_v1::{
    address_token::{AeadAddressTokens, AeadNewTokenIssuer},
    part::PassThroughPart,
    role::{AcceptingServer, ClientConnectionChoices, ConnectingClient, ServerConnectionChoices},
};
use yukari_connection::{Part as YukariPart, path_limit::CeilingPathLimitPolicy};

pub struct BaseServerHost;
// ... host_choices! and ServerHandshakeTypes impls ...
impl MultipathChoices for BaseServerHost {
    type PathLimitPolicy = CeilingPathLimitPolicy;
}

pub struct BaseClientHost;
// ... host_choices! and ClientHandshakeTypes impls ...
impl MultipathChoices for BaseClientHost {}

pub type BaseServerChoices =
    ServerConnectionChoices<InMemory, BaseServerHost, AeadNewTokenIssuer<AwsLcBackend>>;
pub type BaseClientChoices =
    ClientConnectionChoices<InMemory, BaseClientHost, ClientTokens, ContinueOnRetry>;

pub type BaseParts = List![v1::Part, mp::Part, YukariPart];
pub type BaseEndpointParts = List![
    v1::Part,
    PassThroughPart<mp::Part>,
    PassThroughPart<YukariPart>
];

pub struct BaseServerComposition;
pub struct BaseClientComposition;

sakuya_connection::composition!(
    impl for BaseServerComposition: server BaseServerChoices, [v1::Part, mp::Part, yukari_connection::Part]
);
sakuya_connection::composition!(
    impl for BaseClientComposition: client BaseClientChoices, [v1::Part, mp::Part, yukari_connection::Part]
);
```

### Integration excerpt: Concurrent QAD discovery, `Option<ObservationVersion>`, and hole punching

Two critical contracts govern the runtime loop (verified against [`yukari_address/src/external_lookup.rs`](https://github.com/opengensokyonet/yukari/blob/main/crates/yukari_address/src/external_lookup.rs#L38-L67) and [`yukari_udp_network/src/field.rs`](https://github.com/opengensokyonet/yukari/blob/main/crates/yukari_udp_network/src/field.rs#L288-L368)):

1. **`wait_external_change` returns `Option<ObservationVersion>`**: `Some(version)` reports a new snapshot; `None` reports that the table closed with no further updates. Convert `None` explicitly (for example via `.ok_or(...)`) instead of applying `?` directly into a `Result`.
2. **Every driver future must be polled concurrently**: Poll `drive_external_address_source`, `keep_alive`, and the traversal workflow together inside `tokio::select!`. Waiting for `wait_external_change` without polling `drive_external_address_source` would deadlock forever.

**Integration excerpt** — assumes the crate root enables `#![feature(impl_trait_in_assoc_type)]` (required by `SocketSource::NextChange`), and that the discovery QUIC connection (`discovery_handle`) and the end-to-end QUIC connection (`client_handle` or `entity_handle`) already have their `ConnectionDriver` and `kasen_handshake` tasks spawned over a UDP `EndpointChoices` (`Network`) whose `Links` is `Sum![SocketLink]`, sharing the same local `SocketAddr` (`local`). Because the endpoint wraps each link address in a one-member `Sum1<SocketAddr>` while `drive_client_beside` / `drive_entity_*` expect `SocketLink` (`SocketAddr`), adapt `QadAddressSource` with `SocketSource` (see [`yukari/crates/yukari_udp_network/src/field.rs`](https://github.com/opengensokyonet/yukari/blob/main/crates/yukari_udp_network/src/field.rs#L59-L135) and [`:288-435`](https://github.com/opengensokyonet/yukari/blob/main/crates/yukari_udp_network/src/field.rs#L288-L435)):

```rust
// Requires `#![feature(impl_trait_in_assoc_type)]` at the crate root.
use core::{future::Future, time::Duration};
use nitori_hetero::sum::Sum1;
use sakuya_connection::prelude::*;
use sakuya_connection_keep_alive::{KeepAliveInterval, keep_alive};
use sakuya_endpoint_v1::choices::LinkOf;
use yukari_address::{
    ExternalAddressChange, ExternalAddressSource,
    driver::drive_external_address_source,
    external_lookup::{ExternalAddressLookup, ObservationVersion},
    shared::SharedAddressTable,
};
use yukari_address_discovery::QadAddressSource;
use yukari_hole_punching::{
    external_driver::{drive_client_beside, drive_entity_probes, drive_entity_publisher},
    policy::OrchestratorConfig,
};

fn only<T>(value: Sum1<T>) -> T {
    match value {
        Sum1::V0(inner) => inner,
        Sum1::Next(empty) => match empty {},
    }
}

// Project the endpoint's one-member `Sum1<SocketAddr>` onto `SocketLink` (`SocketAddr`).
struct SocketSource<S>(S);
impl<S: ExternalAddressSource<LinkOf<Network>>> ExternalAddressSource<SocketLink>
    for SocketSource<S>
{
    type Error = S::Error;
    type NextChange<'a> = impl Future<Output = Result<ExternalAddressChange<SocketLink>, Self::Error>>
    where
        Self: 'a;

    fn next_change(&mut self) -> Self::NextChange<'_> {
        async move {
            Ok(match self.0.next_change().await? {
                ExternalAddressChange::Observed { local, external } => {
                    ExternalAddressChange::Observed {
                        local: only(local),
                        external: only(external),
                    }
                }
                ExternalAddressChange::Lost { local } => ExternalAddressChange::Lost {
                    local: only(local),
                },
            })
        }
    }
}

// 1. Run QAD observation (projected to `SocketLink`) and keep-alive concurrently with traversal.
let qad_source = SocketSource(QadAddressSource::new(&discovery_handle));
let table = SharedAddressTable::<SocketLink>::new();
let changes = drive_external_address_source(qad_source, table.writer.register_source());
let discovery_keep_alive = keep_alive(discovery_handle.clone(), KeepAliveInterval::TEN_SECONDS);

let traversal = async {
    // Wait for the first external address snapshot; None means the table closed.
    let _version = table
        .reader
        .wait_external_change(&local, ObservationVersion::EMPTY)
        .await
        .ok_or("shared address table closed before first external observation")?;

    // Client side (after client_handle.handshake_completed().await?):
    let client_traversal = drive_client_beside(
        client_handle.clone(),
        OrchestratorConfig::default(),
        table.reader.clone(),
        table.reader.clone(),
    );

    // Poll connection close, hole-punching orchestrator, and application traffic together.
    tokio::select! {
        biased;
        reason = client_handle.closed() => Err(format!("connection closed: {reason:?}").into()),
        () = client_traversal => Err("client traversal task stopped".into()),
        result = run_client_application(&client_handle) => result,
    }
};

tokio::select! {
    biased;
    source_err = changes => Err(format!("address source failed: {source_err:?}").into()),
    reason = discovery_keep_alive => Err(format!("discovery connection closed: {reason:?}").into()),
    result = traversal => result,
}
```

On the **entity (server)** side, once `entity_handle.handshake_completed().await?` succeeds, run both `drive_entity_publisher` and `drive_entity_probes` concurrently alongside `entity_handle.closed()` and your server workload inside `tokio::select!`:

**Integration excerpt** — entity side from [`yukari/crates/yukari_udp_network/src/field.rs`](https://github.com/opengensokyonet/yukari/blob/main/crates/yukari_udp_network/src/field.rs#L418-L435):

```rust
let publish = drive_entity_publisher(
    entity_handle.clone(),
    entity_reader.clone(),
    entity_reader.clone(),
    Duration::from_secs(10),
);
let probes = drive_entity_probes(entity_handle.clone(), entity_reader);

tokio::select! {
    biased;
    reason = entity_handle.closed() => Err(format!("entity connection closed: {reason:?}").into()),
    result = publish => {
        result?;
        Err("entity publisher stopped".into())
    }
    () = probes => Err("entity probe responder stopped".into()),
    result = run_entity_application(&entity_handle) => result,
}
```

### Integration excerpt: Proving direct-path consent timeout and forwarder fallback

Once direct path `PathId::new(1)` is validated and carrying traffic, blocking the direct gateway triggers keepalive failures at 10 s and path abandonment after the 30 s consent timeout on both endpoints. Because `PathId::ZERO` was kept open through the forwarder, subsequent client and server stream exchanges continue without closing the connection.

**Integration excerpt** — from [`yukari/crates/yukari_memory_network/tests/hole_punching/lifecycle.rs`](https://github.com/opengensokyonet/yukari/blob/main/crates/yukari_memory_network/tests/hole_punching/lifecycle.rs#L270-L328):

```rust
let path_1 = PathId::new(1);
rig.wait_path_open_and_validated(path_1).await;

// 1. Confirm bidirectional traffic flows over direct path 1.
assert_eq!(rig.client.ask(b"via-direct-1").await, b"echo:via-direct-1");
assert_eq!(rig.server.ask(b"via-direct-2").await, b"echo:via-direct-2");

// 2. Sever only the direct NAT gateway; forwarder path 0 remains healthy.
lab.net
    .set_connected(Attachment::GatewayUplink(server_dir_gw), false)
    .unwrap();

// Keepalive probes fail after 10 s; both peers abandon path 1 after the 30 s consent timeout.
tokio::time::sleep(Duration::from_secs(11)).await;
assert_eq!(rig.client_path_state(path_1), Some(PathState::Open));

tokio::time::sleep(Duration::from_secs(20)).await;
wait_until(
    "path 1 abandoned on both ends after 30s consent timeout",
    || rig.client_path_state(path_1).is_none() && rig.server_path_state(path_1).is_none(),
)
.await;

// 3. Forwarder path 0 is still open and carries subsequent application traffic.
assert_eq!(rig.client_path_state(PathId::ZERO), Some(PathState::Open));
assert_eq!(rig.server_path_state(PathId::ZERO), Some(PathState::Open));

let fallback_mark = lab.net.fates().len();
assert_eq!(rig.client.ask(b"fallback-c2s").await, b"echo:fallback-c2s");
assert_eq!(rig.server.ask(b"fallback-s2c").await, b"echo:fallback-s2c");
assert!(lab.net.fates()[fallback_mark..].iter().any(|f| {
    f.destination == fwd_addr && matches!(f.outcome, DatagramOutcome::Delivered { .. })
}));
```

## How it works

1. **Three-layer address model (`yukari_address`)**: `SharedAddressTable` decouples local network interface changes, per-local-socket external address lookups (`ExternalAddressLookup`), and entity-published candidates. `ObservationVersion` is intentionally `PartialEq + Eq` without `Ord`—compare versions only for equality against the last seen snapshot on the same local end.
2. **Candidate parameter validation (`yukari_wire` + `yukari_connection`)**: `MaxCandidateAddresses` (transport parameter ID `codepoint(0x10)`) is prohibited from 0-RTT remembering and rejects zero values (`MaxCandidateAddressesZeroError`) or duplicate parameters on decode ([`yukari_wire/src/transport_parameter.rs`](https://github.com/opengensokyonet/yukari/blob/main/crates/yukari_wire/src/transport_parameter.rs#L63-L86)). The wire definition sets `sent_by: SentBy::Either` solely to keep wire parsing decoupled from role policy; **the connection negotiation layer (`yukari_connection`) enforces the strict client-only send direction** ([`part.rs`](https://github.com/opengensokyonet/yukari/blob/main/crates/yukari_connection/src/part.rs#L85-L144), [`negotiation.rs`](https://github.com/opengensokyonet/yukari/blob/main/crates/yukari_connection/src/negotiation.rs#L54-L111), [`negotiation_driver.rs`](https://github.com/opengensokyonet/yukari/blob/main/crates/yukari_connection/src/negotiation_driver.rs#L68-L115)): only clients send `max_candidate_addresses` (`YukariArgs::client(...)`), clients close with `TRANSPORT_PARAMETER_ERROR` if a server sends it, and servers misconfigured with a local value have it stripped at startup and close with `INTERNAL_ERROR` (always use `YukariArgs::entity(...)` on the server/entity).
3. **Coordinated punching and path status**: Once the entity publishes candidate addresses, the client requests pairing (`PAIR_PATH`) so both sides send probes toward each other's external mappings within the NAT pinhole window. Multipath `PATH_STATUS_AVAILABLE` / `PATH_STATUS_BACKUP` preferences let the sending strategy prefer the validated direct path while keeping the forwarder path as standby.

## Failure and shutdown

Address-table updates detach observer notifications before releasing the lock. If a waker panics, the other observers still receive their notifications. Normal delivery then resumes the first panic. Cleanup suppresses further wake panics during unwinding.

- **Discovery table closure**: Dropping a single `SourceRegistration` (for instance when one QAD source driver exits) clears that source's observations and wakes affected waiters, **but does not close `SharedAddressTable` by itself**. The table closes—causing `wait_external_change` to yield `None`—only when **`writer_count == 0 && source_count == 0`** (all `SharedAddressWriter` clones and all `SourceRegistration` handles have been dropped; see [`yukari_address/src/shared.rs`](https://github.com/opengensokyonet/yukari/blob/main/crates/yukari_address/src/shared.rs#L346-L354) and [lines 463–470](https://github.com/opengensokyonet/yukari/blob/main/crates/yukari_address/src/shared.rs#L463-L470)). While the host still holds `table.writer`, observe `drive_external_address_source` exiting in `tokio::select!` (or drop `table.writer` during shutdown) rather than expecting a single source exit to yield `None`.
- **Short NAT mapping timeouts**: When an idle NAT mapping expires faster than the keepalive interval (tested in [`nat_matrix/short_timeout.rs`](https://github.com/opengensokyonet/yukari/blob/main/crates/yukari_memory_network/tests/hole_punching/nat_matrix/short_timeout.rs#L91-L144)), the QAD observer loses the mapping, the entity withdraws the stale candidate, path 1 is abandoned after consent timeout, and traffic continues on `PathId::ZERO`.
- **Pairing escalation**: If a peer violates pairing rules or cannot satisfy pairing constraints, the connection escalates and closes with `PAIRING_REQUIRED` (see `request_pairing_escalates_and_closes_with_pairing_required` in `lifecycle.rs`).
- **Task teardown**: Exiting `tokio::select!` cancels and drops the helper futures (`changes`, `keep_alive`, `drive_client_beside` / `drive_entity_publisher` / `drive_entity_probes`), **but does not automatically close or drain already-spawned `sakuya` QUIC connection tasks** (both the discovery and end-to-end connections). The host must maintain a tracked set of spawned connection tasks, explicitly initiate `handle.close(AppClose(code))` on each connection, drain them under a bounded grace timeout (`timeout(GRACE, driver)`), and monitor the UDP binding driver while draining—see [`yukari_udp_network/src/field/shutdown.rs`](https://github.com/opengensokyonet/yukari/blob/main/crates/yukari_udp_network/src/field/shutdown.rs#L63-L125).

## Extensions and limitations

- **Symmetric / address-and-port-dependent NAT combinations**: When both peers sit behind incompatible hard NAT mappings where direct hole punching cannot succeed, direct path probing times out and traffic stays on the forwarded path (`PathId::ZERO`).
- **Forwarder availability**: Fallback after a direct path drops requires `PathId::ZERO` to remain alive. If the forwarder itself is severed after direct validation, the direct path continues working until it fails, at which point no fallback remains.
- **Platform scope**: `yukari` builds on `std` and does not currently run `no_std` verification.

## Reference

- **Crate catalog & features**: [Package Index](/docs/0.1-alpha/crates/package-index/), [Feature Matrix](/docs/0.1-alpha/crates/feature-matrix/), [Platform & `no_std` Support](/docs/0.1-alpha/crates/platform-and-no-std/)
- **Related protocol guides**: [QUIC Transport (`sakuya`)](/docs/0.1-alpha/guides/quic/), [HTTP/3 (`hatate`)](/docs/0.1-alpha/guides/http/http3/), [WebTransport (`hatate`)](/docs/0.1-alpha/guides/webtransport/)
- **Verification**: [Interoperability & Verification](/docs/0.1-alpha/interop-and-verification/)
- **Repository source files**:
  - [`yukari/crates/yukari_udp_network/src/field.rs`](https://github.com/opengensokyonet/yukari/blob/main/crates/yukari_udp_network/src/field.rs) & [`field/shutdown.rs`](https://github.com/opengensokyonet/yukari/blob/main/crates/yukari_udp_network/src/field/shutdown.rs) — real UDP discovery, `select!` orchestration, and connection-set teardown
  - [`yukari/crates/yukari_connection/src/part.rs`](https://github.com/opengensokyonet/yukari/blob/main/crates/yukari_connection/src/part.rs) & [`negotiation.rs`](https://github.com/opengensokyonet/yukari/blob/main/crates/yukari_connection/src/negotiation.rs) — `YukariArgs::client` / `entity` and role-enforced parameter negotiation
  - [`yukari/crates/yukari_address/src/external_lookup.rs`](https://github.com/opengensokyonet/yukari/blob/main/crates/yukari_address/src/external_lookup.rs) & [`shared.rs`](https://github.com/opengensokyonet/yukari/blob/main/crates/yukari_address/src/shared.rs) — `ExternalAddressLookup`, `Option<ObservationVersion>`, and `SharedAddressTable` closure rules
  - [`yukari/crates/yukari_hole_punching/src/orchestrator.rs`](https://github.com/opengensokyonet/yukari/blob/main/crates/yukari_hole_punching/src/orchestrator.rs) & [`external_driver/client.rs`](https://github.com/opengensokyonet/yukari/blob/main/crates/yukari_hole_punching/src/external_driver/client.rs) — `ClientOrchestrator` selection, exponential backoff, refusals, `TargetWaits`, keepalive/consent loop, and external driver
  - [`yukari/crates/yukari_memory_network/tests/hole_punching/lifecycle.rs`](https://github.com/opengensokyonet/yukari/blob/main/crates/yukari_memory_network/tests/hole_punching/lifecycle.rs) — candidate withdrawal retention, direct-path consent timeout fallback, and network-change debounce tests
  - [`yukari/crates/yukari_memory_network/tests/hole_punching/nat_matrix/short_timeout.rs`](https://github.com/opengensokyonet/yukari/blob/main/crates/yukari_memory_network/tests/hole_punching/nat_matrix/short_timeout.rs) — short NAT timeout fallback vs. active traffic retention
  - [`yukari/crates/yukari_memory_network/tests/hole_punching/endpoint.rs`](https://github.com/opengensokyonet/yukari/blob/main/crates/yukari_memory_network/tests/hole_punching/endpoint.rs) — Multipath + Yukari static composition
  - [`yukari/crates/yukari_wire/src/transport_parameter.rs`](https://github.com/opengensokyonet/yukari/blob/main/crates/yukari_wire/src/transport_parameter.rs) — `MaxCandidateAddresses` wire validation
