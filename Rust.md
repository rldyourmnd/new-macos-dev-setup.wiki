# Rust

Module: `scripts/bootstrap/modules/technologies/rust.sh`

## Toolchain model

- Installs `rustup` from Homebrew when available
- Fallback installer: official `rustup.rs` script
- Sets stable toolchain as default

## Installed components

- `rustc`
- `cargo`
- `clippy`
- `rustfmt`

## Verification

```bash
rustup show
rustc --version
cargo --version
```
