---
title: "TLS 1.3 (kasen)"
linkTitle: "TLS 1.3"
weight: 10
toc: true
aliases:
  - /docs/crates/tls/
  - /docs/guides/tls/
params:
  docsCrates:
    - kasen
    - nitori
---

## What you will build

In this guide you will configure TLS 1.3 authentication and encryption with `kasen` across both of its transport profiles:

1. Verify server identities using either the host OS trust store (`PlatformVerifier`) or custom trust anchors (`WebPkiVerifier`), and load a server certificate chain (`CertifiedKey`).
2. Establish an authenticated TLS 1.3 record stream (`kasen_record::TlsStream`) over Tokio TCP with a custom ALPN (`example/echo`), exchange encrypted messages, and close cleanly with `close_notify`.
3. Dispatch negotiated `http/1.1` and `h2` ALPN connections onto `kyouko` and `kosuzu` without losing driver progress or leaking the underlying TLS stream.
4. Integrate the same `kasen_handshake` configuration into a `sakuya` QUIC connection (`QuicProfile`) with the handshake task running concurrently until connection close.

## Requirements

- **Repository**: [github.com/opengensokyonet/kasen](https://github.com/opengensokyonet/kasen) (Git `main` provides three protocol subcrates—`kasen_handshake`, `kasen_record`, `kasen_platform_verifier`; the `kasen` `0.1.0-alpha.1` umbrella crate is an upcoming release candidate not yet merged to Git `main` or published on `crates.io`).
- **Toolchain**: Nightly Rust (`nightly-2026-12-22`, Rust 2024 edition).
- **Safety & `no_std`**: `#![forbid(unsafe_code)]` across `kasen_handshake`, `kasen_record`, and the Linux path of `kasen_platform_verifier`. Both `kasen_handshake` and `kasen_record` support `no_std + alloc`; `kasen_platform_verifier` requires `std` on Linux, Windows 10 2004+, or macOS 15+.
- **Crypto backend**: A backend implementing `kasen_handshake::crypto::TlsCrypto` (plus `nitori_crypto::Aead` for `kasen_record`):
  - `nitori_crypto_aws_lc::AwsLcBackend` — AES-128-GCM, AES-256-GCM, ChaCha20-Poly1305, SHA-256/384, X25519, P-256, P-384, plus post-quantum `NamedGroup::X25519MLKEM768` and `NamedGroup::MLKEM768`.
  - `nitori_crypto_ring::RingBackend` — classical cipher suites and key exchange (X25519, P-256, P-384) without a CMake build dependency.

```toml
[dependencies]
# Upcoming `0.1.0-alpha.1` umbrella crate (not yet published to crates.io or merged to Git main).
# Defaults: ["std", "handshake", "record"].
# On current Git `main`, depend on `kasen_handshake`, `kasen_record`, and `kasen_platform_verifier`
# from `https://github.com/opengensokyonet/kasen` and keep `nitori_*` on the matching Git revision.
kasen = { version = "0.1.0-alpha.1", features = ["platform-verifier"] }
nitori_crypto = "0.1.0-alpha.2"
nitori_crypto_aws_lc = "0.1.0-alpha.2"
nitori_io = { version = "0.1.0-alpha.2", features = ["tokio"] }
nitori_runtime_tokio = "0.1.0-alpha.2"
nitori_sync = { version = "0.1.0-alpha.2", features = ["std"] }
bytes = "1"
rustls-pki-types = "1"
tokio = { version = "1", features = ["macros", "net", "rt-multi-thread"] }
```

For `no_std + alloc` environments, disable default features and select only the layers you need:

```toml
[dependencies]
kasen = { version = "0.1.0-alpha.1", default-features = false, features = ["record"] }
```

## Connection model

`kasen` separates the TLS 1.3 handshake state machine (`kasen_handshake`) from TLS 1.3 record framing (`kasen_record`). `kasen_handshake` never assumes a TCP socket or TLS record framing; instead, it runs against `nitori_call::ReceiverFamily` capability traits (`CryptoInput`, `CryptoOutput`, `ClientConnection`, `ServerConnection`). Two transport profiles plug into those traits:

```mermaid
flowchart TD
    KH["kasen_handshake (Messages, Extensions, Type-State Key Schedule, Verifiers, Tickets)"]
    TRAITS["nitori_call ReceiverFamily Traits (CryptoInput / CryptoOutput / ClientConnection / ServerConnection)"]
    REC["kasen_record (RecordProfile, RFC 8446)"]
    QUIC["sakuya_connection_handshake (QuicProfile, RFC 9001)"]
    HTTP["TlsStream -> Custom Record Protocol, kyouko (HTTP/1.1), or kosuzu (HTTP/2)"]
    SAKUYA["SharedHandshakeIo -> sakuya CRYPTO frames & packet protection keys"]

    KH --> TRAITS
    TRAITS --> REC
    TRAITS --> QUIC
    REC --> HTTP
    QUIC --> SAKUYA
```

- **Record profile (`kasen_record`, RFC 8446)**: Wraps any duplex `nitori_io` byte stream (`Read<Metadata = ()> + Write<(), Report = ()> + Flush`), completes the 1-RTT handshake, and returns a `TlsStream`. `TlsStream` itself implements `nitori_io`, so application protocols and HTTP/1.1 or HTTP/2 run directly over it. Post-handshake `NewSessionTicket` and `KeyUpdate` records are processed while reading from `TlsStream`.
- **QUIC profile (`sakuya_connection_handshake`, RFC 9001)**: Reuses the same `ClientHandshakeConfiguration` and `ServerHandshakeConfiguration` over QUIC `CRYPTO` frames via `SharedHandshakeIo`. QUIC **Initial** secrets are derived directly from the client's Destination Connection ID per RFC 9001 §5.2 (`sakuya_packet_protection_v1::initial::InitialSecrets`), while `kasen_handshake` derives and installs **Handshake**, **0-RTT**, and **1-RTT** traffic secrets into `sakuya` packet protection. Because QUIC carries post-handshake `NewSessionTicket` messages in 1-RTT `CRYPTO` frames, **`kasen_handshake::client::handshake` runs concurrently with the QUIC connection driver until the connection closes**—it does not return as soon as the handshake finishes.
- **Cryptographic boundaries (`TlsCrypto`)**: `kasen_handshake::crypto::TlsCrypto` bundles hashing, HMAC, HKDF, key exchange, signature verification, and randomness. Signing keys are kept separate on the server credential (`CertifiedKey<K: SigningKey>`), and `kasen_record` adds `nitori_crypto::Aead` for record sealing and opening.

## Working example

### Step 1 — Trust stores and server identity

Configure client verification and server credentials as independent building blocks.

#### Option A: Public Web trust (`PlatformVerifier`)

`PlatformVerifier` validates chains against the host operating system's trust store and offloads blocking OS calls (on Windows and macOS) to a `nitori_runtime::SpawnBlocking` pool.

| Platform | Trust and verification mechanism | Revocation and CT policy | Key and name checks |
| --- | --- | --- | --- |
| **Linux** | Snapshots system CA PEMs (`SSL_CERT_FILE` / `SSL_CERT_DIR` or system bundle) at construction; verifies in memory via `WebPkiVerifier` and `rustls-webpki` built-in distrust. | No revocation or CT check by default; hosts can inject a custom `Revocation` implementation via `PlatformVerifier::from_parts`. | DNS target check, backend signature verification, SPKI distrust list, and anchor re-check before PSK resumption. |
| **Windows** (10 2004+ / Server 2022+) | CryptoAPI and Microsoft root store, offloaded to `SpawnBlocking`. | Requests revocation checks (except at root); unknown status controlled by `RevocationUnknownPolicy` (`Allow` default, `Reject` strict); URL retrieval timeout configurable (`with_url_retrieval_timeout_ms`, default 15 s). CT not required by default. | Strong signatures enforced by CryptoAPI; RSA keys >= 2048 bits; matching DNS SAN required even if CN matches. |
| **macOS** (15+) | `Security.framework`, offloaded to `SpawnBlocking`. | Enables OCSP and CRL revocation checks (`RevocationUnknownPolicy`); enforces Apple's public CT policy with admin/MDM exemptions. | Matching DNS target, Apple SSL policy, and SPKI distrust list. |

On all platforms, `PlatformVerifier` re-checks the verified path's SPKIs before permitting PSK resumption. Calling `verifier.reload()` reloads Linux roots atomically and invalidates prior resumption tickets across all clones on Linux, Windows, and macOS.

**Integration excerpt** — requires `kasen` with `platform-verifier`, `nitori_crypto_aws_lc`, and an active Tokio runtime ([source: `kasen_platform_verifier/src/lib.rs`](https://github.com/opengensokyonet/kasen/blob/main/crates/kasen_platform_verifier/src/lib.rs)):

```rust
use kasen::platform_verifier::{PlatformVerifier, RevocationUnknownPolicy};
use nitori_crypto_aws_lc::AwsLcBackend;
use nitori_runtime_tokio::TokioRuntime;

pub fn build_platform_verifier(
) -> Result<PlatformVerifier<AwsLcBackend, TokioRuntime>, Box<dyn std::error::Error>> {
    let runtime = TokioRuntime::try_current()?;
    let verifier = PlatformVerifier::new(AwsLcBackend, runtime)?
        .with_network_fetch_allowed(false)
        .with_revocation_unknown_policy(RevocationUnknownPolicy::Allow);
    Ok(verifier)
}
```

#### Option B: Private PKI or custom anchors (`WebPkiVerifier`)

For private CAs or deterministic test environments, build a `WebPkiVerifier` with explicit PEM trust anchors. Replace `NoTransparencyCheck` with `kasen::handshake::verify::transparency::EmbeddedSctPolicy` when enforcing Chrome's Certificate Transparency policy against a host-supplied log list.

**Integration excerpt** — requires `kasen`, `nitori_crypto_aws_lc`, and `nitori_sync` with `std` ([source: `kasen_record/tests/records/endpoints.rs`](https://github.com/opengensokyonet/kasen/blob/main/crates/kasen_record/tests/records/endpoints.rs)):

```rust
use kasen::handshake::{
    clock::SystemClock,
    verify::{
        AnchorStore, NoRevocationCheck, NoTransparencyCheck, SpkiDistrustList, WebPkiVerifier,
    },
};
use nitori_crypto_aws_lc::AwsLcBackend;
use nitori_sync::MutexSynchronization;

pub type CustomVerifier = WebPkiVerifier<
    AwsLcBackend,
    AnchorStore<MutexSynchronization>,
    SpkiDistrustList<MutexSynchronization>,
    NoRevocationCheck,
    NoTransparencyCheck,
    SystemClock,
>;

pub fn build_custom_verifier(ca_pem: &[u8]) -> Result<CustomVerifier, Box<dyn std::error::Error>> {
    let anchors = AnchorStore::<MutexSynchronization>::from_pem(ca_pem)?;
    Ok(WebPkiVerifier::new(
        AwsLcBackend,
        anchors,
        SpkiDistrustList::default(),
        NoRevocationCheck,
        NoTransparencyCheck,
        SystemClock,
    ))
}
```

#### Option C: Server identity and SNI / ALPN targets

Load a PEM certificate chain and signing key into `CertifiedKey`, and map each SNI hostname to the ALPN protocol identifiers that your application actually speaks on that stream.

**Integration excerpt** — requires `bytes`, `kasen`, `nitori_crypto_aws_lc`, and `rustls-pki-types`:

```rust
use bytes::Bytes;
use kasen::handshake::{
    extension::alpn::ProtocolName,
    server::{identity::CertifiedKey, targets::SniTargets},
};
use nitori_crypto_aws_lc::EcdsaSigningKey;
use rustls_pki_types::{PrivateKeyDer, pem::PemObject as _};

pub fn build_server_identity(
    cert_chain_pem: &[u8],
    private_key_pem: &[u8],
    host: &str,
    alpn: &'static [u8],
) -> Result<(CertifiedKey<EcdsaSigningKey>, SniTargets<&'static str>), Box<dyn std::error::Error>> {
    let key_der = PrivateKeyDer::from_pem_slice(private_key_pem)?;
    let signing_key = EcdsaSigningKey::from_der(&key_der)?;
    let identity = CertifiedKey::from_pem_chain(cert_chain_pem, signing_key)?;

    let mut targets = SniTargets::new();
    targets.insert(host, "service", vec![ProtocolName::new(Bytes::from_static(alpn))?]);
    Ok((identity, targets))
}
```

### Step 2 — Record-stream TLS 1.3 echo with custom ALPN

Always keep negotiated ALPN protocols aligned with the application framing sent on the stream. Here both client and server negotiate a custom protocol `b"example/echo"`, exchange a 4-byte `"ping"` / `"pong"` message using explicit `.as_slice()` buffers for `write_all`, flush records explicitly, and complete mutual `close_notify` shutdown.

**Integration excerpt** — assumes `client_config` and `server_config` are built with `ProtocolName::new(Bytes::from_static(b"example/echo"))` and matching trust anchors/certificates (see [`kasen_record/tests/records/endpoints.rs`](https://github.com/opengensokyonet/kasen/blob/main/crates/kasen_record/tests/records/endpoints.rs) for full configuration construction). Both `run_echo_client` and `run_echo_server` must run concurrently (for example via `tokio::try_join!`):

```rust
use kasen::handshake::{
    client::{
        handshake::ClientHandshakeConfiguration,
        offering::PreferenceOffering,
        ticket::TakeOnceTicketMap,
    },
    clock::SystemClock,
    server::{
        choice::PreferenceTable,
        handshake::ServerHandshakeConfiguration,
        identity::CertifiedKey,
        layers::PassThroughLayers,
        targets::SniTargets,
        ticket::ZeroRttOnceTicketTable,
    },
};
use kasen::record::{ClientRecordOptions, ServerRecordOptions, accept, connect};
use nitori_crypto_aws_lc::{AwsLcBackend, EcdsaSigningKey};
use nitori_io::{bridge::Tokio, prelude::*};
use nitori_sync::MutexSynchronization;
use std::{hash::RandomState, pin::Pin, sync::Arc};
use tokio::net::{TcpListener, TcpStream};

const ECHO_ALPN: &[u8] = b"example/echo";

type ClientTickets = Arc<TakeOnceTicketMap<SystemClock, MutexSynchronization, RandomState>>;
type ServerTickets =
    ZeroRttOnceTicketTable<&'static str, AwsLcBackend, SystemClock, MutexSynchronization, RandomState>;

type ClientConfig = ClientHandshakeConfiguration<
    AwsLcBackend,
    PreferenceOffering<MutexSynchronization, RandomState>,
    ClientTickets,
    CustomVerifier,
    SystemClock,
    (),
    (),
>;
type ServerConfig = ServerHandshakeConfiguration<
    AwsLcBackend,
    PreferenceTable,
    ServerTickets,
    PassThroughLayers,
    SniTargets<&'static str>,
    CertifiedKey<EcdsaSigningKey>,
    SystemClock,
    (),
    (),
    (),
>;

async fn run_echo_client(
    addr: &str,
    config: ClientConfig,
) -> Result<(), Box<dyn std::error::Error>> {
    let io = Tokio::new(TcpStream::connect(addr).await?);
    let mut tls = connect(io, config, ClientRecordOptions::default()).await?;
    assert_eq!(tls.alpn(), Some(ECHO_ALPN));

    Pin::new(&mut tls).write_all(b"ping".as_slice(), ()).await?;
    Pin::new(&mut tls).flush().await?;

    let mut reply = Vec::new();
    Pin::new(&mut tls).read_exact(&mut reply, 4).await?;
    assert_eq!(reply, b"pong");

    tls.shutdown().await?;
    let mut eof = Vec::new();
    assert!(Pin::new(&mut tls).read(&mut eof).await?.is_none());
    Ok(())
}

async fn run_echo_server(
    listener: TcpListener,
    config: ServerConfig,
) -> Result<(), Box<dyn std::error::Error>> {
    let (tcp, _peer) = listener.accept().await?;
    let io = Tokio::new(tcp);
    let mut tls = accept(io, config, ServerRecordOptions::default()).await?;
    assert_eq!(tls.alpn(), Some(ECHO_ALPN));

    let mut req = Vec::new();
    Pin::new(&mut tls).read_exact(&mut req, 4).await?;
    assert_eq!(req, b"ping");

    Pin::new(&mut tls).write_all(b"pong".as_slice(), ()).await?;
    Pin::new(&mut tls).flush().await?;

    tls.shutdown().await?;
    let mut eof = Vec::new();
    assert!(Pin::new(&mut tls).read(&mut eof).await?.is_none());
    Ok(())
}
```

### Step 3 — Dispatching `http/1.1` and `h2` onto `kyouko` and `kosuzu`

When a client negotiates `http/1.1` or `h2`, hand `TlsStream` to the matching HTTP protocol engine rather than writing raw bytes directly.

- For `http/1.1`, `kyouko_connection::ClientConnection` takes ownership of `TlsStream`; recover it via `into_parts().io` when ready to send TLS `close_notify`.
- For `h2`, `kosuzu_connection::ConnectionDriver` borrows `&mut tls` while `SharedConnectionDriver` runs **concurrently** with `ConnectionHandle` operations, then releases the borrow so `tls.shutdown().await?` can finish cleanly.

**Integration excerpt** — assumes an established `mut tls: TlsStream<...>` that offered `["h2", "http/1.1"]`, running inside a single-threaded async task alongside a matching HTTPS server. Full working tests live in [`kyouko_connection/tests/https.rs`](https://github.com/opengensokyonet/kyouko/blob/main/crates/kyouko_connection/tests/https.rs) and [`kosuzu_connection/tests/https2/exchange.rs`](https://github.com/opengensokyonet/kosuzu/blob/main/crates/kosuzu_connection/tests/https2/exchange.rs):

```rust
use bytes::Bytes;
use futures_util::future::join;
use iku_semantics::field::FieldIndexing;
use kosuzu_connection::{
    ConnectionDriver, ConnectionHandle, Control, Event, SharedConnectionDriver,
};
use kosuzu_hpack::Field;
use kosuzu_wire::Role;
use kyouko_connection::{ClientConnection, body::BodyEvent};
use kyouko_wire::{
    fields::{Fields, parse_field},
    framing::Body,
    line::RequestLine,
};
use std::{cell::RefCell, rc::Rc};

match tls.alpn() {
    Some(b"http/1.1") => {
        let mut http1 = ClientConnection::new(tls);
        let mut headers = Fields::new();
        headers.append(parse_field(b"host: example.com")?);
        http1
            .send_head(&RequestLine::parse(b"GET / HTTP/1.1")?, &headers)
            .await?;

        // Skip any 1xx interim responses (e.g., 103 Early Hints) before validating the final status.
        let response = loop {
            let head = http1.read_response().await?;
            if !head.is_interim() {
                break head;
            }
        };
        assert_eq!(response.head.line.status.get(), 200);
        if response.body != Body::None {
            while !matches!(http1.read_body().await?, BodyEvent::End) {}
        }

        let mut tls = http1.into_parts().io;
        tls.shutdown().await?;
    }
    Some(b"h2") => {
        let cell = Rc::new(RefCell::new(ConnectionDriver::with_part(
            Role::Client,
            &mut tls,
            (),
        )));
        let driver = SharedConnectionDriver::new(cell.clone())?;
        let http2 = ConnectionHandle::new(cell);

        let request_task = async {
            let result: Result<(), Box<dyn std::error::Error>> = async {
                let fields = [
                    Field { name: Bytes::from_static(b":method"), value: Bytes::from_static(b"GET"), indexing: FieldIndexing::Allow },
                    Field { name: Bytes::from_static(b":scheme"), value: Bytes::from_static(b"https"), indexing: FieldIndexing::Allow },
                    Field { name: Bytes::from_static(b":authority"), value: Bytes::from_static(b"example.com"), indexing: FieldIndexing::Allow },
                    Field { name: Bytes::from_static(b":path"), value: Bytes::from_static(b"/"), indexing: FieldIndexing::Allow },
                ];
                let mut stream = http2.open_request().await?;
                stream.send.send_headers(&fields, true).await?;

                // Only check the final (non-1xx) Control::Response; ignore 1xx interim heads and trailers.
                let mut final_status = None;
                while let Some(event) = stream.receive.receive().await? {
                    if let Event::Headers(head) = event {
                        match head.control {
                            Control::Response(status) if status.value.get() >= 200 => {
                                final_status = Some(status.value.get());
                            }
                            Control::Response(_) | Control::Trailers => {}
                            _ => {}
                        }
                    }
                }
                assert_eq!(final_status, Some(200));
                Ok(())
            }
            .await;

            // `stream` is dropped above even on early error; always trigger GOAWAY so
            // `join(driver, request_task)` drains and finishes rather than hanging.
            let goaway = http2.send_goaway();
            result?;
            goaway?;
            Ok::<(), Box<dyn std::error::Error>>(())
        };

        // Poll the HTTP/2 driver concurrently with the request task until both finish.
        let (driver_end, app_result) = join(driver, request_task).await;
        app_result?;
        driver_end?;
        drop(http2);
        tls.shutdown().await?;
    }
    other => return Err(format!("unexpected ALPN: {other:?}").into()),
}
```

### Step 4 — QUIC-TLS integration (`QuicProfile`)

For QUIC, `sakuya_connection_handshake::connection_io::SharedHandshakeIo` adapts a started QUIC connection's `Handshake` authority directly to `kasen_handshake`.

Do **not** `.await` `kasen_handshake::client::handshake(io, config)` before starting application work. As documented in [`kasen_handshake/src/client/handshake/function.rs`](https://github.com/opengensokyonet/kasen/blob/main/crates/kasen_handshake/src/client/handshake/function.rs), `client::handshake` continues running after the handshake finishes so it can receive post-handshake `NewSessionTicket` messages, and returns `Ok(())` only after the connection closes. Spawn or join it concurrently with `SharedConnectionDriver`, and let your application task wait on `handle.established().await`.

**Integration excerpt** — assumes `started` came from `outgoing.start()?` on a `sakuya` client connection and `client_tls_config` is a `ClientHandshakeConfiguration` with matching QUIC ALPN. Because this excerpt uses `tokio::task::spawn_local`, it **must execute inside a `tokio::task::LocalSet`** (a bare multi-threaded Tokio runtime is not sufficient). Full wiring lives in [`sakuya_interop/src/client.rs`](https://github.com/opengensokyonet/sakuya/blob/main/crates/sakuya_interop/src/client.rs):

```rust
use futures_util::future::join;
use sakuya_connection::{
    prelude::*,
    shared::SharedConnectionDriver,
    v1::application_handles::connection::ConnectionHandle,
};
use sakuya_connection_handshake::connection_io::{HandshakeIo, SharedHandshakeIo};
use std::{sync::{Arc, Mutex}, time::Duration};

let shared = Arc::new(Mutex::new(started.driver));
let handle = ConnectionHandle::new(shared.clone());
let conn_driver = SharedConnectionDriver::new(shared);

let handshake_deadline = tokio::time::Instant::now() + Duration::from_secs(30);
let io = SharedHandshakeIo::new(HandshakeIo::new(started.handshake), handle.clone());
let tls_task = async move {
    // Extract diagnostics immediately and drop the original `RunHandshakeError`:
    // on `Configuration` failure, `kasen_handshake` returns ownership of `io`, so
    // retaining the error across `join` would keep the handshake stream open.
    kasen_handshake::client::handshake(io, client_tls_config)
        .await
        .err()
        .map(|err| err.to_string())
};

// Drive QUIC packet/timer processing and TLS handshake/ticket reception concurrently.
// Requires running inside a `tokio::task::LocalSet`.
let mut background = tokio::task::spawn_local(async move {
    let (conn_end, tls_failure) = join(conn_driver, tls_task).await;
    (conn_end, tls_failure)
});

// Application work starts as soon as 1-RTT keys are ready—not when tls_task returns.
// Bound `established()` with a handshake deadline so a handshake failure or unresponsive
// peer can never stall before close/reclamation runs.
let app_result: Result<(), Box<dyn std::error::Error>> = async {
    let layer = tokio::time::timeout_at(handshake_deadline, handle.established())
        .await
        .map_err(|_| "QUIC TLS handshake timed out")??;
    // ... open QUIC streams or hand `layer` to HTTP/3 ...
    let _ = layer;
    Ok(())
}
.await;

// `CloseConnection::close` returns `()` (not `Result`); always close and reclaim `background`.
handle.close(app_close_reason);
let bg_result: Result<(), Box<dyn std::error::Error>> =
    match tokio::time::timeout(Duration::from_secs(30), &mut background).await {
        Ok(Ok((conn_end, Some(tls_failure)))) => Err(format!(
            "QUIC TLS task failed (connection close reason: {conn_end:?}): {tls_failure}"
        )
        .into()),
        Ok(Ok((_conn_end, None))) => Ok(()),
        Ok(Err(join_err)) => Err(join_err.into()),
        Err(_) => {
            background.abort();
            let _ = background.await;
            Err("QUIC background task timed out during close".into())
        }
    };
// Surface TLS diagnostics before generic establishment failure when the handshake broke.
bg_result?;
app_result?;
```

## How it works

1. **Shared configuration and synchronization**: Both `ClientHandshakeConfiguration` and `ServerHandshakeConfiguration` parameterize shared caches (`TakeOnceTicketMap`, `ZeroRttOnceTicketTable`, `PreferenceOffering`, `AnchorStore`) over a `nitori_sync::Synchronization` family (`MutexSynchronization` across threads, or `RefCellSynchronization` on a single thread). Create ticket stores once and clone them into per-connection configs.
2. **Type-state key schedule**: `kasen_handshake::schedule` models the TLS 1.3 transcript and key schedule as linear moving values (`Transcript` → `EarlySecret` / `PskEarlySecret` → `HandshakeSecret` → `Authenticated` → `MainSecret` → `ResumptionSecret`). A client cannot derive 1-RTT traffic secrets or emit `Finished` before verifying the server's certificate or PSK; a server cannot verify the client's `Finished` before emitting its own. Dropped secrets are overwritten.
3. **Post-handshake messages**: In `kasen_record`, reading from `TlsStream` processes post-handshake `NewSessionTicket` and `KeyUpdate` messages inline. In `sakuya` QUIC, the long-lived `kasen_handshake::client::handshake` task keeps reading 1-RTT `CRYPTO` frames until the connection closes.

## Failure and shutdown

- **Dropping performs no I/O**: Dropping a `TlsStream` or an in-progress handshake never writes a `close_notify` alert or flushes buffered plaintext. Always call `Pin::new(&mut tls).flush().await?` after writes and `tls.shutdown().await?` to send `close_notify`.
- **Half-close semantics**: `tls.shutdown().await?` sends TLS `close_notify` while leaving the read half open until the peer also sends `close_notify` (observed as `Ok(None)` from `read`). Only warning-level closure alerts are treated as graceful; invalid alert levels fail with `illegal_parameter`.
- **QUIC handshake failure and cancellation**: Dropping the `kasen_handshake::client::handshake` future after handshake completion leaves nobody reading 1-RTT `CRYPTO` frames; dropping it before completion aborts the handshake and closes the connection. Always join or abort the task in a structured scope when an application error occurs.

{{< callout type="info" >}}
**Key rotation and post-handshake record limits (`kasen_record`):** Sending keys rotate with 8 records remaining before the per-key limit (`2^24` records for AES-GCM; sequence exhaustion for ChaCha20). At `2^23` received AES-GCM records, `TlsStream` requests one peer `KeyUpdate` per receiving key (receive ceiling: `23,726,566` records per RFC 8446 §5.5). Between deliveries of non-empty application data after `Finished`, the receiver permits at most 32 non-data records (empty data, cancellation warnings, post-handshake fragments) and at most 8 `KeyUpdate` messages before failing with `unexpected_message`. Call `tls.key_update(request_peer).await?` for manual rotation or `tls.export_keying_material(...)` for RFC 8446 §7.5 exporters.
{{< /callout >}}

## Extensions and limitations

- **0-RTT early data (explicit opt-in)**:
  - `kasen_record::connect_with_early_data` and `ClientRecordOptions::with_early_data(true)` must be used **only for requests whose application semantics tolerate replay**. In addition to setting `ClientRecordOptions::with_early_data(true)`, the client must **also** enable early data in its handshake settings (`ClientHandshakeSettings { early_data: true, .. }`, see [`kasen_record/src/handshake/entry.rs`](https://github.com/opengensokyonet/kasen/blob/main/crates/kasen_record/src/handshake/entry.rs#L21-L28)). Even with single-use anti-replay tables (`ZeroRttOnceTicketTable`), the application remains responsible for assessing replay safety—including replay across deployments or server replicas.
  - `kasen_record` never retries rejected early data. Retain a copy of the early payload, inspect `tls.early_data_accepted()` after the handshake, and decide at the application layer whether to resend over the 1-RTT stream.
  - On servers, opt in via `ZeroRttOnceTicketTable` (`allow_early_data = true`) and `ServerRecordOptions::default().with_max_early_data_size(...)`, then read accepted bytes once with `tls.take_early_data()`.
- **Handshake-time mTLS (explicit opt-in)**: Use `connect_with_client_identity` and `accept_with_client_auth` (`ServerClientAuth::required` or `optional`), then inspect `tls.peer_certificates()`. Enabling mTLS disables PSK resumption and ticket issuance on that side because tickets do not bind an authenticated client identity. Post-handshake client authentication is not supported.
- **Post-quantum key exchange**: With `AwsLcBackend`, `kasen_handshake` supports hybrid `NamedGroup::X25519MLKEM768` (`0x11ec`, per [RFC 10024](https://www.rfc-editor.org/rfc/rfc10024) hybrid key exchange in TLS 1.3) and standalone `NamedGroup::MLKEM768` (`0x0201`, ML-KEM per FIPS 203 / IANA TLS group registration). Hybrid and standalone groups have distinct specification bases and interoperability profiles.
- **Specification scope**:

| Specification | Status | Primary crates | Notes |
| --- | --- | --- | --- |
| [RFC 8446](https://www.rfc-editor.org/rfc/rfc8446) & [RFC 9846](https://www.rfc-editor.org/rfc/rfc9846) TLS 1.3 | In progress | `kasen_handshake`, `kasen_record` | Full/PSK handshakes, byte-limited 0-RTT, `KeyUpdate`, exporters (§7.5), handshake-time mTLS over records. |
| [RFC 7301](https://www.rfc-editor.org/rfc/rfc7301) ALPN & [RFC 6066](https://www.rfc-editor.org/rfc/rfc6066) SNI | Implemented | `kasen_handshake` | `ProtocolNameList`, `ServerTarget`, `SniTargets`. |
| [RFC 9001](https://www.rfc-editor.org/rfc/rfc9001) QUIC-TLS | Implemented | `kasen_handshake` | `QuicProfile`, `CRYPTO` stream framing, `quic_transport_parameters`, traffic secret export. |
| [RFC 10024](https://www.rfc-editor.org/rfc/rfc10024) Hybrid PQ & FIPS 203 ML-KEM | Implemented | `nitori_crypto_aws_lc`, `kasen_handshake` | `NamedGroup::X25519MLKEM768` (hybrid) and `NamedGroup::MLKEM768` (standalone). |
| [RFC 6962](https://www.rfc-editor.org/rfc/rfc6962) Certificate Transparency | Implemented | `kasen_handshake` | `signed_certificate_timestamp` and `EmbeddedSctPolicy` (host supplies log list). |
| [RFC 7250](https://www.rfc-editor.org/rfc/rfc7250) Raw Public Keys | Implemented | `kasen_handshake` | Raw public key authentication in `Certificate` messages. |
| [RFC 9849](https://www.rfc-editor.org/rfc/rfc9849) Encrypted Client Hello | In progress | `kasen_handshake` | `encrypted_client_hello` extension, `ech_required` alert, server `HelloLayers` interface. |

## Reference

- **Crate catalog & features**: [Package Index](/docs/0.1-alpha/crates/package-index/), [Feature Matrix](/docs/0.1-alpha/crates/feature-matrix/), [Platform & `no_std` Support](/docs/0.1-alpha/crates/platform-and-no-std/)
- **Shared primitives**: [Nitori Foundations](/docs/0.1-alpha/nitori/)
- **Related protocol guides**: [QUIC Transport (`sakuya`)](/docs/0.1-alpha/guides/quic/), [HTTP (`iku`, `kyouko`, `kosuzu`, `hatate`)](/docs/0.1-alpha/guides/http/)
- **Repository source files**:
  - [`kasen/crates/kasen_record/src/lib.rs`](https://github.com/opengensokyonet/kasen/blob/main/crates/kasen_record/src/lib.rs) — record stream contract, 0-RTT replay boundaries, and limits
  - [`kasen/crates/kasen_record/tests/records/endpoints.rs`](https://github.com/opengensokyonet/kasen/blob/main/crates/kasen_record/tests/records/endpoints.rs) — full client/server record test fixtures
  - [`kasen/crates/kasen_handshake/src/client/handshake/function.rs`](https://github.com/opengensokyonet/kasen/blob/main/crates/kasen_handshake/src/client/handshake/function.rs) — QUIC client handshake & ticket-reception lifetime
  - [`kasen/crates/kasen_handshake/src/crypto.rs`](https://github.com/opengensokyonet/kasen/blob/main/crates/kasen_handshake/src/crypto.rs) & [`schedule.rs`](https://github.com/opengensokyonet/kasen/blob/main/crates/kasen_handshake/src/schedule.rs) — `TlsCrypto` trait and type-state key schedule
  - [`kasen/crates/kasen_platform_verifier/src/lib.rs`](https://github.com/opengensokyonet/kasen/blob/main/crates/kasen_platform_verifier/src/lib.rs) — OS verifier options and `reload()`
