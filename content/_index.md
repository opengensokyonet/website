---
title: Open Gensokyo Network
layout: hextra-home
---

<div class="hx:mt-6 hx:mb-6">
{{< hextra/hero-headline >}}
  Open Gensokyo Network
{{< /hextra/hero-headline >}}
</div>

<div class="hx:mb-12">
{{< hextra/hero-subtitle >}}
  Open, compatible and private connectivity&nbsp;<br class="hx:sm:block hx:hidden" />for services on the existing Internet.
{{< /hextra/hero-subtitle >}}
</div>

<div class="hx:mb-12 hx:flex hx:flex-wrap hx:gap-4">
{{< hextra/hero-button text="Getting started" link="docs/0.1-alpha/getting-started" >}}
{{< hextra/hero-button text="Developer docs" link="docs/0.1-alpha" >}}
{{< hextra/hero-button text="About the project" link="about" >}}
</div>

{{< hextra/feature-grid >}}
  {{< hextra/feature-card
    title="Open"
    subtitle="The protocols and implementations are open; anyone can implement them and run the services and infrastructure themselves. Our protocol design includes self-certifying service identities that do not depend on any certificate authority."
  >}}
  {{< hextra/feature-card
    title="Compatible"
    subtitle="Built on QUIC, HTTP/3 and TLS 1.3. New capabilities are added through negotiated extensions or clean transport layers; with peers that do not support them, connections work like ordinary ones."
  >}}
  {{< hextra/feature-card
    title="Private"
    subtitle="Long-term protocol design aims to reveal as little as possible to the network and to the infrastructure connections pass through, down to which service a client is reaching."
  >}}
{{< /hextra/feature-grid >}}

<div class="content hx:mt-12 hx:w-full">

## Current status

{{< callout type="info" >}}
Open Gensokyo Network is under active development. The Rust protocol stack is in an experimental alpha preview (requiring nightly Rust for the protocol crates), while higher-level identity and privacy protocols remain in the design stage.
{{< /callout >}}

- **Available today:** Foundational async calls, I/O, codecs, connection drivers, buffers, and crypto traits ([nitori](https://github.com/opengensokyonet/nitori), `0.1.0-alpha.2` on crates.io) and error handling ([nitori_snafu](https://github.com/opengensokyonet/snafu), `0.1.0-alpha.2` on crates.io, with `nitori_snafu_derive` `0.1.0-alpha.1`). Above `nitori`, TLS 1.3 ([kasen](https://github.com/opengensokyonet/kasen)), HTTP semantics ([iku](https://github.com/opengensokyonet/iku)), HTTP/1.1 ([kyouko](https://github.com/opengensokyonet/kyouko)), HTTP/2 ([kosuzu](https://github.com/opengensokyonet/kosuzu)), and MOQT (`draft-23`, [mystia](https://github.com/opengensokyonet/mystia)) are in `0.1.0-alpha.1` pre-release; QUIC v1/v2 ([sakuya](https://github.com/opengensokyonet/sakuya)) and HTTP/3 + WebTransport ([hatate](https://github.com/opengensokyonet/hatate)) are runnable from Git `main` targeting `0.1.0-alpha.1`.
- **Experimental integrations:** NAT traversal and hole punching over Multipath QUIC ([yukari](https://github.com/opengensokyonet/yukari), Git `main`) requires static Multipath + Yukari connection composition and external address-discovery/probing drivers; Media over QUIC (`mystia`) currently ships an in-memory transport, with Raw QUIC (`sakuya`) and WebTransport (`hatate`) transport adapters planned.
- **Protocol design:** Self-certifying service identity and higher-level privacy protocols built on top of this stack are still being designed and are not yet implemented in the Rust crates.

Start with [Getting Started](/docs/0.1-alpha/getting-started/), browse the [Developer Documentation](/docs/0.1-alpha/), or inspect daily [QUIC Interop Results](https://opengensokyo.net/interop/).

## Latest from the blog

{{< recent-posts count="5" >}}

</div>
