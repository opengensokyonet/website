---
title: "Lending Iterators (nitori_iter)"
linkTitle: Lending Iterators
weight: 54
toc: true
aliases:
  - /docs/nitori/iter/
params:
  docsCrates:
    - nitori
---

`nitori_iter` (`#![no_std]`, `#![forbid(unsafe_code)]`, **`core`-only**, **no `alloc`**, zero dependencies) provides borrow-lending iteration without GAT-bound friction ([`nitori_iter/src/lib.rs:10–102`](https://github.com/opengensokyonet/nitori/blob/main/crates/nitori_iter/src/lib.rs#L10-L102)).

---

## 1. Why `LendNext` is implemented on `&'a mut I`

Standard `core::iter::Iterator::next(&mut self) -> Option<Self::Item>` cannot yield items that borrow from `self`, because `Self::Item` is fixed independently of the `&mut self` borrow lifetime.

`nitori_iter` models lending iteration by implementing **`LendNext`** directly on **`&'a mut I`**:

- Calling `iter.lend_next()` consumes the temporary `&'a mut I` reference and returns `Option<Self::Item>`, allowing `Item` to borrow reusable internal storage inside `I` for `'a`.
- Generic callers express constraints with a straightforward higher-ranked trait bound (`where for<'a> &'a mut I: LendNext<Item: AsRef<[u8]>>`).
- **`FromIter<I>(pub I)`** adapts any ordinary `Iterator` to `LendNext` without altering its item type, so items borrowing underlying input data can remain live across steps.

---

## 2. Reusable-buffer iteration example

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

---

## 3. Compile-time exclusivity enforcement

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
