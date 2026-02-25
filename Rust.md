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

## Installed cargo tools

- `cargo-audit`
- `cargo-deny`
- `cargo-edit` (`cargo-add`, `cargo-rm`, `cargo-set-version`, `cargo-upgrade`)
- `cargo-generate`
- `cargo-outdated`
- `cargo-watch`

## Verification

```bash
rustup show
rustc --version
cargo --version
cargo-audit --version
cargo-deny --version
cargo-add --version
cargo-generate --version
cargo-outdated --version
cargo-watch --version
```
