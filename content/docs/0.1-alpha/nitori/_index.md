---
title: Nitori Foundations
linkTitle: Nitori Foundations
weight: 30
toc: true
aliases:
  - /docs/nitori-model/
  - /docs/nitori/
sidebar:
  open: true
params:
  docsCrates:
    - nitori
    - nitori_snafu
---

`nitori` (`0.1.0-alpha.2` on crates.io, 22 crates total including the umbrella) and `nitori_snafu` (`0.1.0-alpha.2`) provide the shared runtime-independent building blocks used across TLS 1.3, QUIC, HTTP/1.1–3, WebTransport, NAT traversal, and MOQT.

## Reading order across Nitori's nine topics

The Nitori documentation is organized in bottom-up dependency order—from single-poll resource lending and streaming I/O up through structured codecs, buffers, core primitives, host runtime traits, connection drivers, cryptography, and conditional error handling:

{{< cards >}}
  {{< card link="calls" title="1. Calls (nitori_call)" subtitle="Single-poll resource lending, ReceiverFamily/ReceiverAccess/LentAccess, #[call], ControlFlow yields, and compile-time borrow & Send boundaries." >}}
  {{< card link="io" title="2. Streaming I/O (nitori_io)" subtitle="Core byte vs. item capabilities, segments & Combine metadata, WriteLent/WriteUnit — plus subsections for Operations and Adapters & Bridges." >}}
  {{< card link="codecs" title="3. Structured Codecs (nitori_codec)" subtitle="DecodeOn/EncodeOn, staged decoding (MapIo/KeepsIo), BoundedPayload, Whole/PoisonState — plus subsection for TLV Framing (nitori_tlv)." >}}
  {{< card link="buffers" title="4. Buffers & Bytes (nitori_bytes, nitori_buffer)" subtitle="Independent read cursors, Join/SplitTo, and the 5-primitive storage guide — plus subsection for Paged Reassembly & Quotas." >}}
  {{< card link="primitives" title="5. Core Primitives (nitori_hetero, nitori_id, nitori_iter)" subtitle="7-element segmented heterogeneous lists/sums and PartsError — plus subsection for Process-Unique IDs & Lending Iterators." >}}
  {{< card link="runtime" title="6. Host & Runtime Traits (nitori_clock, nitori_runtime, nitori_sync)" subtitle="Runtime-independent host boundary before drivers — with subsections for Clocks, Tasks & Trackers, and Synchronization." >}}
  {{< card link="drivers" title="7. Connection Drivers (nitori_driver)" subtitle="Single-owner typed state trees, part!/composition!, structural requests, settle, and OuterWake — plus subsection for Driver Timers." >}}
  {{< card link="crypto" title="8. Cryptography (nitori_crypto)" subtitle="Issuer/Supported<C, A> type-branded capability traits and protocol bounds — plus subsection for Ring & AWS-LC Backends." >}}
  {{< card link="errors" title="9. Error Handling (nitori_snafu)" subtitle="Conditional Debug/Display/Error bounds for generic protocol errors, source chains, and MSRV stratification." >}}
{{< /cards >}}

For the design trade-offs comparing standard futures, sans-IO state machines, coroutines, and resource-lending calls, see [An async operation's resource and its waits](/blog/async-operation-resource-and-waits/).

---

## Which codec entry point should I use?

A common misconception is that every wire format in Open Gensokyo Network goes through `nitori_codec`. In practice, the stack intentionally uses **three** codec entry points depending on whether bytes are already in memory, streamed incrementally, or parsed in stages:

| Situation | Recommended entry point | Why |
| --- | --- | --- |
| Complete bytes are already in memory (e.g., an assembled TLS handshake message, a QUIC packet buffer, a header block) | **Format-specific in-memory API** (`Buf` / slice parsers & writers) | Zero async state-machine overhead when no poll boundary can occur. |
| Bytes arrive across polls, with custom protocol framing or incremental state machines | **`#[nitori_call::call(sync)]` over `nitori_io`** | Full control over loops, streaming yields (`ControlFlow<Final, Item>`), and error variants while sharing one implementation across slices, locks, and drivers. |
| Structured wire values need header/payload staging, bounded skipping, metadata/options propagation, or unknown-type forwarding | **`nitori_codec` (`DecodeOn`/`EncodeOn`, `BoundedPayload`, `Whole`) & `nitori_tlv`** | Preserves I/O ownership across stages (`MapIo`/`KeepsIo`), original wire width (`TypeField`), and cancellation safety (`PoisonState`). |

### How each protocol repository actually encodes and decodes

| Repository | Actual codec mechanisms used | Representative source |
| --- | --- | --- |
| **`kasen`** | Assembled handshake messages parse from `Buf` in memory; streaming handshake framing uses `#[call(sync)]`. | [`kasen_handshake/src/message.rs`](https://github.com/opengensokyonet/kasen/blob/main/crates/kasen_handshake/src/message.rs) |
| **`sakuya`** | Packet-level `VarInt` uses in-memory helpers; stream-level `VarInt` implements `DecodeOn`/`EncodeOn` and `nitori_tlv` traits. | [`sakuya_var_int/src/codec.rs`](https://github.com/opengensokyonet/sakuya/blob/main/crates/sakuya_var_int/src/codec.rs), [`src/stream.rs`](https://github.com/opengensokyonet/sakuya/blob/main/crates/sakuya_var_int/src/stream.rs) |
| **`iku`** | `iku_capsule` and `iku_web_transport` use `nitori_codec` + `nitori_tlv`; field-coding primitives (prefixed integers, Huffman) use in-memory APIs. | [`iku_capsule/src/capsule.rs`](https://github.com/opengensokyonet/iku/blob/main/crates/iku_capsule/src/capsule.rs), [`iku_field_coding/src/huffman.rs`](https://github.com/opengensokyonet/iku/blob/main/crates/iku_field_coding/src/huffman.rs) |
| **`kyouko`** | Incremental HTTP/1.x wire state machine paired with `#[call(sync)]` stream-reading operations. | [`kyouko_wire/src/lib.rs`](https://github.com/opengensokyonet/kyouko/blob/main/crates/kyouko_wire/src/lib.rs), [`src/stream.rs`](https://github.com/opengensokyonet/kyouko/blob/main/crates/kyouko_wire/src/stream.rs) |
| **`kosuzu`** | HTTP/2 frame codecs and dedicated operations over `nitori_io`. | [`kosuzu_wire/src/io.rs`](https://github.com/opengensokyonet/kosuzu/blob/main/crates/kosuzu_wire/src/io.rs), [`src/io/operations.rs`](https://github.com/opengensokyonet/kosuzu/blob/main/crates/kosuzu_wire/src/io/operations.rs) |
| **`hatate`** | HTTP/3 frames, streams, and QPACK stream framing extensively use `nitori_codec`, staged decoding, and `nitori_tlv`. | [`hatate_wire/src/frame/codec.rs`](https://github.com/opengensokyonet/hatate/blob/main/crates/hatate_wire/src/frame/codec.rs), [`src/stream/codec.rs`](https://github.com/opengensokyonet/hatate/blob/main/crates/hatate_wire/src/stream/codec.rs) |
| **`mystia`** | `VI64`, KVP, and message framing use `nitori_codec`; some complete message bodies also expose in-memory codecs. | [`mystia_wire/src/vi64.rs`](https://github.com/opengensokyonet/mystia/blob/main/crates/mystia_wire/src/vi64.rs), [`src/message.rs`](https://github.com/opengensokyonet/mystia/blob/main/crates/mystia_wire/src/message.rs) |
| **`yukari`** | QUIC extension wire types plug into `sakuya`'s existing wire traits. | [`yukari_wire/src/transport_parameter.rs`](https://github.com/opengensokyonet/yukari/blob/main/crates/yukari_wire/src/transport_parameter.rs) |

---

## Example classification across this documentation

Every code block in the developer documentation states which contract it provides:

| Label | What it promises |
| --- | --- |
| **Runnable example** | Complete imports, types, dependencies/features, and observable result (often linked directly to an executable example or test in the repository). |
| **Integration excerpt** | Focused slice from a real module or test; names its surrounding inputs, async context, and links to the full source file. |
| **Conceptual example** | Illustrates a pattern or data flow without claiming to compile standalone. |
| **Compile-fail example** | Complete snippet expected to be rejected by `rustc` for a specific type, borrow, or `Send` invariant, excluding unrelated missing-symbol errors. |
