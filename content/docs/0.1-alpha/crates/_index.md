---
title: Crate Reference
linkTitle: Crate Reference
weight: 50
sidebar:
  open: true
aliases:
  - /docs/crates/
params:
  docsCrates:
    - nitori
    - nitori_snafu
    - nitori_snafu_derive
    - sakuya_var_int
    - kasen
    - iku
    - kyouko
    - kosuzu
    - mystia
    - sakuya
    - hatate
    - yukari
---

This section is a concise lookup reference for packages, Cargo feature flags, and verified `no_std`/platform targets across all ten Open Gensokyo Network repositories.

- Looking for **end-to-end protocol walkthroughs and connection lifecycles**? See [Protocol Guides](/docs/0.1-alpha/guides/).
- Looking for **foundational borrowing, codec, TLV, driver, buffer, and crypto guides**? See [Nitori Foundations](/docs/0.1-alpha/nitori/).

{{< cards >}}
  {{< card link="package-index" title="Package Index" subtitle="Complete inventory of every umbrella crate and fine-grained subcrate across all ten repositories with current release status." >}}
  {{< card link="feature-matrix" title="Umbrella Feature Matrix" subtitle="Default features, module re-exports, and bundles for all nine protocol umbrellas (separating verified manifests from planned contracts)." >}}
  {{< card link="platform-and-no-std" title="Platform & no_std Support" subtitle="Empirical 5-column breakdown of no_std declarations, alloc/atomics needs, bare-metal dependency graphs, CI targets, and host adapters." >}}
{{< /cards >}}

## Conventions across repositories

- **Umbrella vs. subcrates:** See [Architecture & Crate Granularity](/docs/0.1-alpha/architecture/#4-umbrella-crates-vs-fine-grained-subcrates) for guidance on choosing between an umbrella crate and a direct subcrate dependency.
- **API documentation:** Run `cargo doc --workspace --no-deps --open` inside any repository checkout, or browse `https://docs.rs/<crate-name>` for published crates (`nitori_snafu`, `nitori_snafu_derive`, and `nitori*` `0.1.0-alpha.2`).
- **Licensing:** Software and code examples are dual-licensed under `Apache-2.0 OR MIT`. Explanatory documentation is licensed under `CC BY 4.0`.
