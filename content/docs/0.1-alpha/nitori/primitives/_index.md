---
title: "Core Primitives (nitori_hetero)"
linkTitle: Core Primitives
weight: 50
toc: true
sidebar:
  open: false
aliases:
  - /docs/nitori/primitives/
params:
  docsCrates:
    - nitori
---

`nitori_hetero` (`#![no_std]`, `#![forbid(unsafe_code)]`, **`core`-only**, no `alloc`) provides canonical segmented heterogeneous lists, ordered sums, and transparent error sums. Together with [`nitori_id` and `nitori_iter`](/docs/0.1-alpha/nitori/primitives/ids-and-iter/), it supplies the zero-allocation building blocks that power static multi-crate composition in [`nitori_driver`](/docs/0.1-alpha/nitori/drivers/), disjoint type registries in [`nitori_tlv`](/docs/0.1-alpha/nitori/codecs/tlv/), and QUIC/NAT extension wiring in `sakuya` and `yukari`.

{{< cards >}}
  {{< card link="ids-and-iter" title="IDs & Lending Iterators (nitori_id, nitori_iter)" subtitle="Process-unique never-reused identifiers (UniqueId, Identity) and borrow-lending iterators (LendNext, FromIter)." >}}
{{< /cards >}}

---

## 1. Canonical 7-element segmented layout

Ordinary cons-list heterogeneous tuples (`(A, (B, (C, ...)))`) grow linearly in recursion depth, quickly straining `rustc` trait-solver limits when a connection driver wires together dozens of components, child stores, and extension parts.

`nitori_hetero` instead represents every sequence in **one canonical segmented shape** with up to **seven elements per full segment** ([`nitori_hetero/src/lib.rs:1–6`](https://github.com/opengensokyonet/nitori/blob/main/crates/nitori_hetero/src/lib.rs#L1-L6)):

- The leading segment may be short (`List1`..`List6` or `Sum1`..`Sum6`), and every subsequent segment is full (`List7` / `Sum7`), terminated by `List0` / `Sum0`.
- Front insertion stays local to the leading segment, while indexed access and static dispatch advance by one trait step per seven elements—keeping compile-time trait resolution shallow with zero runtime indirection or heap allocation.

---

## 2. Heterogeneous lists, ordered sums, and transparent `PartsError`

| Primitive | Key types & macros | Role in the stack |
| --- | --- | --- |
| **Heterogeneous lists** (`nitori_hetero::list`) | `List![...]`, `list![...]`, `list_pat![...]`, `List0`..`List7`, `Concat`, `Sculpt`, `Selection` | Expresses `NodeKind::Children`, `Needs`, `ArgsOf<L>`, and `PartList` in `nitori_driver`; constructs argument lists and destructures lent views (`let list_pat![hub, requests] = view.needs();`); extracts subsets by type via `sculpt()`. |
| **Ordered sums** (`nitori_hetero::sum`, `position`) | `Sum![...]`, `Sum0`..`Sum7`, `inject`, `get`, `take`, `In<P>`, `Next<I>` | Selects unique alternatives by type or addresses duplicate types unambiguously via segment-local positions (`In<0>`, `Next<In<6>>`) without heap allocation. |
| **Transparent error sums** (`nitori_hetero::error`) | `ErrorSum`, `PartsError<C>` | Wraps any `ErrorSum` and delegates `Display` and `core::error::Error::source` transparently to the active variant without boxing or erasing the concrete error types. |
| **Shape-iteration macros** | `for_list_shapes!`, `for_sum_shapes!`, `for_list_sum_shapes!` | Generates trait implementations across `(List0, Sum0)` and `(List1..List7, Sum1..Sum7)` for custom recursive traits over arbitrary-length lists and sums. |

---

## 3. List sculpting, positional sums, and `PartsError`

> **Example type: Integration excerpt** — from [`nitori/crates/nitori_hetero/README.md`](https://github.com/opengensokyonet/nitori/blob/main/crates/nitori_hetero/README.md) (executed by `cargo test --locked -p nitori_hetero --doc`).

```rust
use core::{error::Error, fmt};
use nitori_hetero::{
    ErrorSum, PartsError, Sum,
    list::{Concat, List, Sculpt, Selection, list, list_pat},
    position::{In, Next},
    sum::{get, inject, take},
};

// 1. Canonical segmented lists: concatenate, sculpt subsets by type, and destructure.
let values: List![u8, bool, char] = list![1u8, true].concat(list!['x']);
let Selection { selected, rest }: Selection<List![char, u8], _> = values.sculpt();
assert_eq!(selected, list!['x', 1]);
let list_pat![flag] = rest;
assert!(flag);

// 2. Ordered sums: address duplicate types explicitly by segment-local position.
type Choice = Sum![u8, bool, char, u16, u32, u64, i32, u8];
let value: Choice = inject::<_, Next<In<6>>, _>(7_u8);
assert_eq!(get::<u8, In<0>, _>(&value), None);
assert_eq!(take::<u8, Next<In<6>>, _>(value), Some(7));

// 3. Transparent error sums: preserve concrete error identity without boxing.
type Errors = Sum![fmt::Error, core::num::ParseIntError];
let err = PartsError::<Errors>::new(inject("x".parse::<u8>().unwrap_err()));
assert!(err.get().as_error().is::<core::num::ParseIntError>());
assert!(err.source().is_none());
```

---

## Subsection

- [IDs & Lending Iterators (`nitori_id`, `nitori_iter`)](/docs/0.1-alpha/nitori/primitives/ids-and-iter/) — Process-unique identifiers (`UniqueId`, `Identity`) and borrow-lending iterators (`LendNext`, `FromIter`).
