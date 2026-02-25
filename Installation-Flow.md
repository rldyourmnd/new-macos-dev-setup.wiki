# Installation Flow

## Standard install

```bash
git clone https://github.com/rldyourmnd/new-macos-dev-setup.git
cd new-macos-dev-setup
./install-macos.sh --start-orbstack
```

## What runs

1. `install-macos.sh` delegates to `scripts/bootstrap/bootstrap.sh`
2. `bootstrap.sh` detects OS and loads `scripts/bootstrap/os/darwin.sh`
3. Domain modules run in fixed order
4. Managed shell environment is appended to `~/.zshrc`
5. Health checks print installed tool versions

## Safe re-run

The bootstrap is designed to be idempotent and can be re-run after updates.
