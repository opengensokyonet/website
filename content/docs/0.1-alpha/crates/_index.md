---
title: Crate Reference
linkTitle: Crate Reference
weight: 50
sidebar:
  open: false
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

The nine Rust workspaces publish [106 library packages](/docs/0.1-alpha/crates/package-index/) on crates.io. Use individual packages for `sakuya`, `hatate` and `yukari`. The other six workspaces also publish [umbrella crates](/docs/0.1-alpha/crates/feature-matrix/).

- `0.1.0-alpha.3` covers `nitori` (22 packages).
- `0.1.0-alpha.2` covers `kasen` (4), `sakuya` (40), `iku` (10), `kyouko` (3), `kosuzu` (4) and `mystia` (7).
- `0.1.0-alpha.1` covers `hatate` (11) and `yukari` (5).

The count excludes test tools, examples, benchmarks, fixtures and the separate `nitori_snafu` dependency.

- Looking for **end-to-end protocol walkthroughs and connection lifecycles**? See [Protocol Guides](/docs/0.1-alpha/guides/).
- Looking for **foundational borrowing, codec, TLV, driver, buffer, and crypto guides**? See [Nitori Foundations](/docs/0.1-alpha/nitori/).

{{< cards >}}
  {{< card link="package-index" title="Package Index" subtitle="Complete inventory of every umbrella crate and fine-grained subcrate and the separate error dependencies." >}}
  {{< card link="feature-matrix" title="Umbrella Feature Matrix" subtitle="Default features, module re-exports, and bundles for the six published umbrellas." >}}
  {{< card link="platform-and-no-std" title="Platform & no_std Support" subtitle="Bare-metal checks, allocator and atomic requirements, and host adapters." >}}
{{< /cards >}}

## Conventions across repositories

- **Umbrella vs. subcrates:** See [Architecture & Crate Granularity](/docs/0.1-alpha/architecture/#4-umbrella-crates-vs-fine-grained-subcrates) for guidance on choosing between an umbrella crate and a direct subcrate dependency.
- Run `cargo doc --workspace --no-deps --open` in a repository checkout or look up a published package on [docs.rs](https://docs.rs/).
- **Licensing:** Software and code examples are dual-licensed under `Apache-2.0 OR MIT`. Explanatory documentation is licensed under `CC BY 4.0`.
