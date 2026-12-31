---
title: "Error Handling (nitori_snafu)"
linkTitle: Error Handling
weight: 90
toc: true
aliases:
  - /docs/nitori/errors/
params:
  docsCrates:
    - nitori_snafu
    - nitori_snafu_derive
---

- **Repository:** [github.com/opengensokyonet/snafu](https://github.com/opengensokyonet/snafu)
- **Published crates:** `nitori_snafu` `0.1.0-alpha.2` (library name `snafu`) and `nitori_snafu_derive` `0.1.0-alpha.1`
- **Toolchain / MSRV:** Stable Rust `1.65` manifest MSRV when built with `default-features = false` (without `rust_1_81`); **Rust `1.81+`** when using default features (`std`, `rust_1_81`) or enabling `rust_1_81` (`core::error::Error`).

---

## Why this fork exists

`nitori_snafu` forks [SNAFU](https://github.com/shepmaster/snafu) `0.9.2` while [upstream PR #565](https://github.com/shepmaster/snafu/pull/565) is pending. Generic protocol crates (such as `nitori_io`, `nitori_codec`, and `kyouko_connection`) wrap a caller-supplied underlying error `E` without forcing `E: Debug + Display + Error + 'static` onto every construction site—for example when `E` is `!`, a borrowed error, or an internal diagnostic-free marker.

`nitori_snafu` decouples **constructing** a typed error (`context`, `into_error`, `build`) from **reporting** it (`Debug`, `Display`, `Error`, `ErrorCompat`), generating conditional trait bounds on the diagnostic impls automatically:

---

## Conditional trait bounds and preserved source chains

> **Example type: Runnable example** — from [`snafu/tests/conditional_bounds.rs:10–65`](https://github.com/opengensokyonet/snafu/blob/main/tests/conditional_bounds.rs).
>
> **Dependencies:** `snafu = { package = "nitori_snafu", version = "0.1.0-alpha.2", default-features = false, features = ["std", "rust_1_81"] }` (Rust 1.81+).

```rust
use snafu::{ErrorCompat, ResultExt, Snafu};
use std::error::Error;

// Intentionally implements NO Debug, Display, or Error.
struct Raw<'a>(&'a str);

#[derive(Debug, Snafu)]
enum ReadFailure<E> {
    #[snafu(display("read failed after {completed} bytes"))]
    Host { source: E, completed: usize },
    #[snafu(display("unexpected EOF after {completed} bytes"))]
    Eof { completed: usize },
}

fn attach<T, E>(result: Result<T, E>) -> Result<T, ReadFailure<E>> {
    result.context(HostSnafu { completed: 3usize })
}

fn main() {
    // 1. A non-Error, borrowed source can still be constructed and formatted.
    let text = String::from("borrowed failure");
    let err = attach::<(), _>(Err(Raw(&text))).err().unwrap();
    assert_eq!(err.to_string(), "read failed after 3 bytes");
    assert!(ErrorCompat::backtrace(&err).is_none());
    match err {
        ReadFailure::Host { source: Raw(s), completed } => {
            assert_eq!(s, "borrowed failure");
            assert_eq!(completed, 3);
        }
        _ => panic!("expected Host variant"),
    }

    // 2. When `E` is `std::io::Error`, the exact same type keeps the full `Error::source()` chain.
    let io_err = attach::<(), _>(Err(std::io::Error::other("device failed")))
        .err()
        .unwrap();
    assert!(io_err.source().unwrap().is::<std::io::Error>());
    let outer = attach::<(), _>(Err(io_err)).err().unwrap();
    assert!(outer.source().unwrap().source().unwrap().is::<std::io::Error>());
    assert_eq!(ErrorCompat::iter_chain(&outer).count(), 3);
}
```
