# Containers

Module: `scripts/bootstrap/modules/system/containers.sh`

## Purpose

Provide local container workflows with fast macOS-native runtime defaults.

## Installed stack

- `orbstack` (cask)
- `docker`, `docker-compose`, `docker-credential-helper`
- `colima`

## Runtime behavior

- Docker context is switched to `orbstack` when available
- With `--start-orbstack`, OrbStack is started automatically
