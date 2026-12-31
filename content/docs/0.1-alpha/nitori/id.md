---
title: "Process-Unique IDs (nitori_id)"
linkTitle: Process-Unique IDs
weight: 52
toc: true
aliases:
  - /docs/nitori/id/
  - /docs/nitori/primitives/ids-and-iter/
  - /docs/0.1-alpha/nitori/primitives/ids-and-iter/
params:
  docsCrates:
    - nitori
---

`nitori_id` (`#![no_std]`, `#![forbid(unsafe_code)]`, `core` + target 64-bit atomics, **no `alloc`**, zero dependencies) issues process-local identifiers that are guaranteed unique across the lifetime of the running process and never reused ([`nitori_id/src/lib.rs:10–125`](https://github.com/opengensokyonet/nitori/blob/main/crates/nitori_id/src/lib.rs#L10-L125)).

---

## 1. `UniqueId` and exhaustion safety

- **`UniqueId::allocate()`** draws from a process-global `AtomicU64` counter paired with an `AtomicBool` exhaustion guard (`last_taken`).
- Unlike a naive `fetch_add` counter that silently wraps around to `0`, exhausting all 2⁶⁴ values panics rather than ever repeating an earlier identifier (at one allocation per nanosecond, exhaustion takes over 580 years).

---

## 2. Type-tagged `Identity`

- **`Identity::new::<T: ?Sized + 'static>()`** pairs `TypeId::of::<T>()` with a freshly allocated `UniqueId`.
- **`owner_type_id()`** returns the owning type's `TypeId` without retaining a value or lifetime of `T`.
- Protocol and codec layers use `Identity` to tag runtime ownership boundaries—such as [`Whole<T>` / `PoisonState`](/docs/0.1-alpha/nitori/codecs/#5-interruption-and-cancellation-wholet-poisonstate-poisonable) owner verification and cross-component keys—so handles from one instance cannot accidentally satisfy or unlock another.

---

## 3. Intentional anti-forgery bounds

Neither `UniqueId` nor `Identity` implements `Copy`, `Default`, or `From<u64>`, and the raw `u64` value is never exposed:

- Callers cannot forge an arbitrary identifier from an integer or accidentally persist process-local tokens across restarts.
- Keeping the representation opaque leaves room for future internal representation changes without breaking callers.
- Both types implement `Clone`, `PartialEq`, `Eq`, `PartialOrd`, `Ord`, `Hash`, and `Debug` so they can serve directly as map keys and equality tokens.
