# nitori_snafu (SNAFU fork)

> Open Gensokyo Network fork of [SNAFU](https://github.com/shepmaster/snafu) `0.9.2` (MIT OR Apache-2.0), published as `nitori_snafu` / `nitori_snafu_derive` pending upstream [PR #565](https://github.com/shepmaster/snafu/pull/565).

## Why this fork exists

Upstream SNAFU requires generic source types to satisfy diagnostic bounds (`Error`, `Display`, `Debug`, `'static`) even just to construct an error or call `.context(...)`. In generic I/O and codec libraries where the underlying error type `E` may be `!` (infallible memory buffers), a borrowed non-`'static` value, or a custom type without `Error`, that coupling blocks construction.

`nitori_snafu` decouples error construction from error reporting by attaching `Error`, `Display`, and `ErrorCompat` bounds conditionally to the generated trait implementations. Drop it into `Cargo.toml` under the `snafu` package alias with zero source changes:

```toml
[dependencies]
snafu = { package = "nitori_snafu", version = "0.1.0-alpha.2" }
```

```rust
use snafu::{ErrorCompat, ResultExt, Snafu};
use std::error::Error;

// Intentionally has no Debug, Display, or Error, and borrows a local lifetime.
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

// 1. Borrowed, non-Error sources can still be constructed and displayed.
let text = String::from("borrowed failure");
let raw_err = attach::<(), _>(Err(Raw(&text))).unwrap_err();
assert_eq!(raw_err.to_string(), "read failed after 3 bytes");

// 2. Standard Error sources retain `Error::source()` and `ErrorCompat::iter_chain()`.
let io_err = attach::<(), _>(Err(std::io::Error::other("device failed"))).unwrap_err();
assert!(io_err.source().unwrap().is::<std::io::Error>());
assert_eq!(ErrorCompat::iter_chain(&io_err).count(), 2);
```

See `tests/conditional_bounds.rs` for full coverage of conditional `Error`, `Display`, `transparent`, `opaque`, `display_bounds(...)`, and `error_bounds(...)` behavior.

---

**S**ituation **N**ormal: **A**ll **F**ouled **U**p

[![crates.io][Crate Logo]][Crate]
[![Documentation][Doc Logo]][Doc]
[![Build Status][CI Logo]][CI]

SNAFU is a library to easily assign underlying errors into
domain-specific errors while adding context.

```rust
use snafu::prelude::*;
use std::{fs, io, path::PathBuf};

#[derive(Debug, Snafu)]
enum Error {
    #[snafu(display("Unable to read configuration from {}", path.display()))]
    ReadConfiguration { source: io::Error, path: PathBuf },

    #[snafu(display("Unable to write result to {}", path.display()))]
    WriteResult { source: io::Error, path: PathBuf },
}

type Result<T, E = Error> = std::result::Result<T, E>;

fn process_data() -> Result<()> {
    let path = "config.toml";
    let configuration = fs::read_to_string(path).context(ReadConfigurationSnafu { path })?;
    let path = unpack_config(&configuration);
    fs::write(&path, b"My complex calculation").context(WriteResultSnafu { path })?;
    Ok(())
}

fn unpack_config(data: &str) -> &str {
    "/some/path/that/does/not/exist"
}
```

Please see [the documentation][Doc] and the [user's guide][Guide] for
a full description.

[Crate]: https://crates.io/crates/snafu
[Crate Logo]: https://img.shields.io/crates/v/snafu.svg

[Doc]: https://docs.rs/snafu
[Doc Logo]: https://docs.rs/snafu/badge.svg
[Guide]: https://docs.rs/snafu/*/snafu/guide/index.html

[CI]: https://github.com/shepmaster/snafu/actions/workflows/ci.yml
[CI Logo]: https://github.com/shepmaster/snafu/actions/workflows/ci.yml/badge.svg
