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

The nine Rust workspaces publish [106 library packages](/docs/0.1-alpha/crates/package-index/) on crates.io. Use individual packages for `sakuya`, `hatate` and `yukari`. The other six workspaces also publish [umbrella crates](/docs/0.1-alpha/crates/feature-matrix/).

- [TLS 1.3](/docs/0.1-alpha/guides/tls/) and [QUIC v1/v2](/docs/0.1-alpha/guides/quic/) support the [HTTP stack](/docs/0.1-alpha/guides/http/) and [WebTransport](/docs/0.1-alpha/guides/webtransport/).
- [NAT traversal](/docs/0.1-alpha/guides/nat-traversal/) combines Multipath QUIC, address discovery and hole punching with a retained forwarder path.
- [Media over QUIC](/docs/0.1-alpha/guides/media-over-quic/) runs over raw QUIC, WebTransport or an in-memory transport.
- **Protocol design:** Self-certifying service identity and higher-level privacy protocols built on top of this stack are still being designed and are not yet implemented in the Rust crates.

Start with [Getting Started](/docs/0.1-alpha/getting-started/), browse the [Developer Documentation](/docs/0.1-alpha/), or inspect daily [QUIC Interop Results](https://opengensokyo.net/interop/).

## Latest from the blog

{{< recent-posts count="5" >}}

</div>
