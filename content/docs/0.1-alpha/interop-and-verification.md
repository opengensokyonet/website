---
title: Interoperability & Verification
linkTitle: Interop & Verification
weight: 60
toc: true
aliases:
  - /docs/interop-and-verification/
params:
  docsCrates:
    - sakuya
    - hatate
    - kasen
    - yukari
    - iku
    - kyouko
    - kosuzu
    - mystia
    - nitori
---

Every repository in the Open Gensokyo Network stack ships publicly reproducible verification suites—ranging from fast in-memory loopback tests to Docker-based network-simulator runs, fuzzing corpora, and Loom/Shuttle concurrency models. All commands below run from a clean public checkout of the respective repository.

## Reading verification status accurately

Repository tests exercise the implementation locally. Peer tests check exchanges with another implementation. A peer listed in a test matrix may support only a subset of the cases. Use the results for the specific version, role and protocol you plan to deploy.

## QUIC interoperability (`sakuya`)

### Fast local loopback check (no Docker required)

Before installing Docker or `tshark`, you can verify `sakuya`'s `hq-interop` client and server (both QUIC v1 and v1→v2 compatible version negotiation) over an in-memory network.

Prerequisites: Bash and OpenSSL (plus C compiler and CMake for `aws-lc-rs`). From the root of [opengensokyonet/sakuya](https://github.com/opengensokyonet/sakuya):

```sh
cargo test -p sakuya_interop --lib loopback
```

Source: [`crates/sakuya_interop/src/loopback.rs`](https://github.com/opengensokyonet/sakuya/blob/main/crates/sakuya_interop/src/loopback.rs). Compares downloaded bytes, verifies packet versions and transport parameters, and checks qlog negotiation output.

### Daily QUIC Interop Runner dashboard (21 default test cases)

The daily `Interop runner` workflow in `sakuya` runs `sakuya_interop` against itself and seventeen external QUIC implementations configured in the runner (`quic-go`, `quinn`, `quiche`, `ngtcp2`, `picoquic`, `lsquic`, `mvfst`, `neqo`, `msquic`, `s2n-quic`, `aioquic`, `kwik`, `xquic`, `go-x-net`, `rama`, `haproxy` server, and `nginx` server) through the [QUIC Interop Runner](https://github.com/quic-interop/quic-interop-runner) network simulator across **21 default test cases**:

`handshake`, `transfer`, `longrtt`, `chacha20`, `multiplexing`, `retry`, `resumption`, `zerortt`, `keyupdate`, `amplificationlimit`, `blackhole`, `handshakeloss`, `transferloss`, `handshakecorruption`, `transfercorruption`, `ecn`, `ipv6`, **`v2`** (RFC 9369 / RFC 9368 compatible version negotiation from v1 to v2), `rebind-port`, `rebind-addr`, and `connectionmigration`.

{{< callout type="info" >}}
**Not every peer passes every test case:** Listing seventeen configured peers describes the test matrix, not an all-green pass claim. For example, `run.sh` omits four cases (`handshakeloss`, `handshakecorruption`, `rebind-port`, `rebind-addr`) against `nginx` by default due to peer behavior, and several peers fail `connectionmigration`, `rebind-*`, or `zerortt` checks because of peer or runner-accounting behavior documented in [`verification/interop-runner/README.md`](https://github.com/opengensokyonet/sakuya/blob/main/verification/interop-runner/README.md). Check **[opengensokyo.net/interop/](https://opengensokyo.net/interop/)** for live per-cell pass/fail results, packet captures, and logs.
{{< /callout >}}

### Reproducing the QUIC Interop Runner locally

Prerequisites: Docker Engine 28.1+ and Docker Compose 2.36+ (without `sudo`), **`tshark` 4.5.0+** (the runner reads packet captures directly via `tshark`), **Python 3.12** (recommended, matching the upstream workflow), and `git`.

From the root of [opengensokyonet/sakuya](https://github.com/opengensokyonet/sakuya):

```sh
docker build -f verification/interop-runner/Dockerfile -t sakuya-interop:runner .

python3 -m venv target/runner-venv
target/runner-venv/bin/pip install -r verification/interop-runner/requirements.txt

export RUNNER_DIR=$PWD/target/quic-interop-runner
export OUT=$PWD/target/runner-out
export PYTHON=$PWD/target/runner-venv/bin/python

# Run sakuya against itself, or a subset of test cases against another peer
verification/interop-runner/run.sh sakuya
TESTS=handshake,transfer,v2 verification/interop-runner/run.sh quinn

# Generate the Markdown matrix and static web report
verification/interop-runner/summarize.py --results "$OUT/results" --run local \
  --result "$OUT/result.json" --implementations "$RUNNER_DIR/implementations_quic.json"
verification/interop-runner/pages.py logs "$OUT/logs" "$OUT/pages-logs"
verification/interop-runner/pages.py site --web "$RUNNER_DIR/web" \
  --result "$OUT/result.json" --logs "$OUT/pages-logs" --out "$OUT/site"
```

### Extension interop with `quic-go` (`DATAGRAM` and `RESET_STREAM_AT`)

For QUIC extensions not yet in the upstream interop runner, [`sakuya/verification/interop/`](https://github.com/opengensokyonet/sakuya/tree/main/verification/interop) runs `sakuya_interop` against `quic-go` plus a Go helper (`quic-go-ext-peer`) in Docker containers, covering `handshake`, `transfer`, `multiconnect`, `chacha20`, `retry`, `datagram` (RFC 9221), and `resetstreamat`.

### Differential, concurrency, and OS interface checks (`sakuya`)

- **Wire and packet-protection differential checks:** `verification/wire-differential` compares `sakuya_wire`, `sakuya_wire_v1`, and `sakuya_packet_protection_v1` against `quinn-proto`, `s2n-quic-core`, and `rustls`.
- **Hostile-input fuzzing:** `verification/hostile-input-fuzz` (`hostile_peer`, `first_flight`, `stateless_check`).
- **Concurrency models:** Loom models (`verification/claim-loom`, `verification/send-buffer-loom`, `verification/send-strategy-loom`) and Shuttle exploration (`verification/routing-shuttle`).
- **OS network interface and address-change tests:** `scripts/test_network_namespace.sh` (Linux unprivileged user/network namespaces), `scripts/test_macos_interfaces.sh` (macOS virtual interfaces), and `scripts/test_windows_interfaces.ps1` (Windows Hyper-V internal switches).
- **Instruction counts:** `verification/instruction-count` measures per-datagram instruction regressions over an in-memory network.

---

## HTTP/3 and WebTransport interoperability (`hatate`)

### Hatate peer results

For `hatate` libraries at `0.1.0-alpha.1`, the external runs covered three distinct combinations.

- **HTTP/3** ran in both client and server roles across the peer tests with `quic-go`, `aioquic` and `curl`. The `curl` check used Hatate as the server.
- **WebTransport draft-17** passed **14/14** cases with `ngtcp2` across both client and server roles.
- **Firefox** passed **6/6** browser cases. Browser compatibility and draft-17 interoperability are separate tests.

The local self-tests below exercise both ends of the stack. They do not reproduce the external peer matrix.

### 1. Fast in-memory and loopback self-test (`browser_interop`)

Before running the full `curl` / interop suite, `hatate_quic_sakuya`'s `browser_interop` example exercises HTTP/3 requests (`/`, `/health`, `/echo`) and WebTransport streams/datagrams in memory or on loopback UDP.

Prerequisites: OpenSSL 3, C compiler, and CMake. From the root of [opengensokyonet/hatate](https://github.com/opengensokyonet/hatate):

```sh
# In-memory QUIC network (fastest, no sockets required)
cargo run --locked -p hatate_quic_sakuya --example browser_interop -- --self-test-memory

# Loopback UDP self-test
cargo run --locked -p hatate_quic_sakuya --example browser_interop -- --self-test
```

### 2. Standalone `verification/h3-interop` binaries and `curl --http3-only`

The standalone workspace [`verification/h3-interop`](https://github.com/opengensokyonet/hatate/tree/main/verification/h3-interop) builds four binaries backed by `hatate_quic_sakuya` and `sakuya`'s UDP endpoint:

- `hatate-interop-server` / `hatate-interop-client`: HTTP/3 endpoints covering `http3`, `handshake`, `transfer`, `multiplexing`, `chacha20`, `retry`, `resumption`, `zerortt`, `HEAD`, `POST /echo`, and trailers.
- `hatate-wt-interop-server` / `hatate-wt-interop-client`: WebTransport over HTTP/3 (`draft-ietf-webtrans-http3-17`) endpoints covering `handshake`, `transfer`, and unidirectional, bidirectional, and datagram transfers.

Prerequisites: C compiler and CMake (for `aws-lc-rs`), `openssl`, and a `curl` build with HTTP/3 support (`/usr/bin/curl` by default, or override with `CURL=...`).

```sh
cargo build --release --locked --manifest-path verification/h3-interop/Cargo.toml
verification/h3-interop/self-test.sh verification/h3-interop/target/release
```

For fuzzing, `hatate/verification/qpack-fuzz` provides fifteen `cargo-fuzz` targets spanning QPACK integers, Huffman, dynamic tables, wire framing, request streams, WebTransport sessions, and hostile peers.

---

## TLS 1.3, HTTP/1.1, HTTP/2, and HTTP semantics (`kasen`, `kyouko`, `kosuzu`, `iku`)

### TLS 1.3 (`kasen`)

- **In-memory `rustls` interoperability:** runs automatically inside `scripts/check.sh` (`kasen_handshake/tests/rustls_peers/` and `kasen_record/tests/records/interop.rs`), covering client and server roles, ALPN, resumption, and exporters.
- **In-memory OpenSSL TLS 1.3 interoperability (`#[ignore]`):**
  - Ordinary handshake and mTLS tests (`openssl_server`, `openssl_client`, `openssl_server_requires_client_certificate`, `openssl_client_presents_certificate`) require **Python 3 with OpenSSL (TLS 1.3)**.
  - Early-data (0-RTT) tests (`openssl_server_accepts_then_rejects_early_data`, `openssl_client_sends_early_data_on_both_resumptions`) **additionally require a C compiler (`cc`) and OpenSSL development headers/libraries** (`kasen_record/tests/records/openssl.rs:248–255`).
  ```sh
  cargo test -p kasen_record --test records openssl -- --ignored
  ```
- **OS-native certificate verification:** `kasen_platform_verifier` tests system trust verification on Linux, Windows, and macOS.
- **Fuzzing:** `kasen/verification/kasen-fuzz` (`handshake_message`, `messages`, `certificate_verification`, `handshake`, `hostile_peer`).

### HTTP/1.0 and HTTP/1.1 (`kyouko`)

The HTTP/1.0 cases exercise compatibility mode. Servers reject HTTP/1.0 requests by default.

From the root of [opengensokyonet/kyouko](https://github.com/opengensokyonet/kyouko):

```sh
# HTTP/1.0 and HTTP/1.1 loopback against curl (chunked upload, Expect: 100-continue, reuse)
cargo test -p kyouko_connection --test curl -- --nocapture

# HTTPS/1.1 over kasen_record TLS 1.3 (including curl TLS 1.3 loopback, 0-RTT, mTLS, CONNECT)
cargo test -p kyouko_connection --test https
```

Note: `kyouko_connection/tests/curl.rs:10–25` **skips gracefully** (printing a skip notice and passing) if `curl` is not installed or if binding `127.0.0.1` is denied by a sandbox.

### HTTP/2 (`kosuzu`)

From the root of [opengensokyonet/kosuzu](https://github.com/opengensokyonet/kosuzu), with a `curl` binary supporting TLS 1.3 and HTTP/2:

```sh
# Cleartext HTTP/2 (including curl prior-knowledge loopback)
cargo test -p kosuzu_connection --test connection

# HTTPS/2 over kasen_record TLS 1.3 with ALPN h2 (requires curl with TLS 1.3 + HTTP/2 and TCP loopback)
cargo test -p kosuzu_connection --test https2
```

Unlike `kyouko`'s `curl` test, `kosuzu_connection/tests/https2/curl.rs:129–157` requires both TCP loopback and a working `curl` binary and panics if either is unavailable.

### Shared HTTP test vectors and fuzzing (`iku`)

`iku_structured_fields` validates RFC 9651 parsing and serialization against the HTTP working group's test vectors during `scripts/check.sh`. `iku/verification/iku-fuzz` provides six `cargo-fuzz` targets (`capsule`, `structured_fields`, `uri`, `fields`, `pseudo_headers`, `web_transport`).

---

## NAT traversal four-tier verification (`yukari`)

NAT traversal in [opengensokyonet/yukari](https://github.com/opengensokyonet/yukari) is verified across four progressively realistic tiers:

1. **Tier 1 — Deterministic in-memory NAT & firewall simulation** (no sockets or root privileges; validates direct path establishment, consent timeout, and forwarder fallback):
   ```sh
   cargo test --locked -p yukari_memory_network --test quic --test hole_punching
   ```
2. **Tier 2 — Local real-UDP loopback smoke test** (`#[ignore]`):
   ```sh
   cargo test -p yukari_udp_network --test field -- --ignored
   ```
3. **Tier 3 — Rootless Linux kernel nftables NAT lab** (requires Linux with Python 3.11+, `unshare`, `nsenter`, `ip`, `nft`, unprivileged user namespaces, and kernel `veth`/nftables NAT; exits `77` if prerequisites are missing):
   ```sh
   cargo build -p yukari_udp_network
   crates/yukari_udp_network/nat_lab/run.sh
   ```
4. **Tier 4 — Multi-host real-UDP field tools** (`yukari_udp_forwarder`, `yukari_qad_provider`, `yukari_udp_entity`, `yukari_udp_client` run as separate processes across hosts):
   Build with `cargo build -p yukari_udp_network --bins` and follow the process layout and structured log contract in [`yukari/crates/yukari_udp_network/README.md`](https://github.com/opengensokyonet/yukari/blob/main/crates/yukari_udp_network/README.md).

Fuzzing: `yukari/verification/yukari-fuzz` (`frames`, `transport_parameters`).

---

## Media over QUIC

From the Mystia repository root, run the session tests and the two adapter suites with the pinned nightly toolchain. The network adapters require `std`.

```sh
cargo test --locked -p mystia_session --test session
cargo test --locked -p mystia_transport_sakuya --test e2e
cargo test --locked -p mystia_transport_hatate --test e2e
```

## Per-repository quality checks

Run `scripts/check.sh` from the root of the repository you want to verify. The scripts cover formatting, Clippy, tests and documentation. `cargo test --doc` executes examples. `RUSTDOCFLAGS="-D warnings" cargo doc` checks documentation generation separately. Nitori checks both default and all-feature documentation.

See [Platform support](/docs/0.1-alpha/crates/platform-and-no-std/) for the packages tested on `x86_64-unknown-none`. Yukari requires `std`, and Sakuya’s bare-metal checks cover `sakuya_var_int` only.

Additional model-checking workspace in `nitori`: [`verification/driver-wake-loom`](https://github.com/opengensokyonet/nitori/tree/main/verification/driver-wake-loom) verifies lock-free `CallWaker` and `Settle` interactions under Loom.
