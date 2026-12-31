---
title: "IDs & Lending Iterators (nitori_id, nitori_iter)"
linkTitle: IDs & Iterators
weight: 10
toc: true
aliases:
  - /docs/nitori/primitives/ids-and-iter/
params:
  docsCrates:
    - nitori
---

Alongside [`nitori_hetero`](/docs/0.1-alpha/nitori/primitives/), two minimal zero-dependency crates provide process-unique identities and borrow-lending iteration without requiring `std` or `alloc`.

| Crate | `no_std` / `alloc` profile | Unsafe code | Core exports |
| --- | --- | --- | --- |
| **`nitori_id`** | `#![no_std]` (`core` + target 64-bit atomics, **no `alloc`**, zero deps) | `#![forbid(unsafe_code)]` | `UniqueId`, `Identity` |
| **`nitori_iter`** | `#![no_std]` (**`core`-only**, **no `alloc`**, zero deps) | `#![forbid(unsafe_code)]` | `LendNext`, `FromIter` |

---

## 1. Process-unique identifiers (`nitori_id`)

`nitori_id` ([`nitori_id/src/lib.rs:10–125`](https://github.com/opengensokyonet/nitori/blob/main/crates/nitori_id/src/lib.rs#L10-L125)) issues values that are guaranteed unique across the lifetime of the running process and never reused:

- **`UniqueId::allocate()`:** draws from a process-global `AtomicU64` counter paired with an `AtomicBool` exhaustion guard (`last_taken`). Unlike naive `fetch_add` wrapping, exhausting all 2⁶⁴ values panics rather than ever repeating an earlier ID (which at one allocation per nanosecond takes >580 years).
- **`Identity::new::<T: ?Sized + 'static>()`:** pairs `TypeId::of::<T>()` with a freshly allocated `UniqueId` (`owner_type_id()` returns the owning type's `TypeId`). Used to tag runtime ownership boundaries (such as `Whole<T>` / `PoisonState` owner tracking and cross-component keys) without retaining a value of `T`.
- **Intentional anti-forgery bounds:** Neither `UniqueId` nor `Identity` implements `Copy`, `Default`, or `From<u64>`, and the raw `u64` is never exposed—preventing callers from forging IDs or persisting process-local tokens across restarts (while leaving room for future representation growth). Both implement `Clone`, `PartialEq`, `Eq`, `PartialOrd`, `Ord`, `Hash`, and `Debug`.

---

## 2. Lending iterators (`nitori_iter`)

Standard `core::iter::Iterator::next(&mut self) -> Option<Self::Item>` cannot return items that borrow from `self`, because `Item` is fixed independently of the `&mut self` borrow lifetime.

`nitori_iter` ([`nitori_iter/src/lib.rs:10–102`](https://github.com/opengensokyonet/nitori/blob/main/crates/nitori_iter/src/lib.rs#L10-L102)) models lending iteration without GAT-bound friction by implementing **`LendNext`** directly on **`&'a mut I`**:

- Calling `iter.lend_next()` consumes the temporary `&'a mut I` reference and returns `Option<Self::Item>`, allowing `Item` to borrow internal reusable storage inside `I` for `'a`.
- Callers express generic bounds with a higher-ranked trait bound (`where for<'a> &'a mut I: LendNext<Item: AsRef<[u8]>>`).
- **`FromIter<I>(pub I)`** adapts any ordinary `Iterator` to `LendNext` without changing its item type, so items borrowing the underlying input can remain live across steps.

> **Example type: Integration excerpt** — from [`nitori/crates/nitori_iter/src/lib.rs:16–48`](https://github.com/opengensokyonet/nitori/blob/main/crates/nitori_iter/src/lib.rs#L16-L48) (executed by `cargo test --locked -p nitori_iter --doc`).

```rust
use nitori_iter::LendNext;

struct Pairs<'input> {
    bytes: &'input [u8],
    pair: [u8; 2],
}

impl<'a> LendNext for &'a mut Pairs<'_> {
    type Item = &'a [u8; 2];

    fn lend_next(self) -> Option<Self::Item> {
        let (pair, rest) = self.bytes.split_first_chunk::<2>()?;
        self.pair = *pair;
        self.bytes = rest;
        Some(&self.pair)
    }
}

fn byte_count<I>(mut iter: I) -> usize
where
    for<'a> &'a mut I: LendNext<Item: AsRef<[u8]>>,
{
    let mut total = 0;
    while let Some(pair) = iter.lend_next() {
        total += pair.as_ref().len();
    }
    total
}

let input = [1, 2, 3, 4];
assert_eq!(byte_count(Pairs { bytes: &input, pair: [0; 2] }), 4);
```

Because `lend_next` borrows `&mut self` for the lifetime of the returned item, holding two borrowed items simultaneously from reusable storage is rejected at compile time:

> **Example type: Compile-fail example** — from [`nitori/crates/nitori_iter/src/lib.rs:52–70`](https://github.com/opengensokyonet/nitori/blob/main/crates/nitori_iter/src/lib.rs#L52-L70) (`E0499`).

```rust
use nitori_iter::LendNext;

struct Counter(u8);

impl<'a> LendNext for &'a mut Counter {
    type Item = &'a u8;

    fn lend_next(self) -> Option<Self::Item> {
        self.0 = self.0.checked_add(1)?;
        Some(&self.0)
    }
}

let mut counter = Counter(0);
let first = counter.lend_next().unwrap();
// Rejected (E0499): cannot borrow `counter` as mutable more than once at a time.
let second = counter.lend_next().unwrap();
assert_ne!(first, second);
```
