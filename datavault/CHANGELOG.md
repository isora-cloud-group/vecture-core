# Changelog — `cdv-datavault`

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## [1.0.0] - 2026-12-11

### Added
- **L4 Nginx Stream Ambassador (`<org>-cdv-amb`):** Single DTZ entry point routing `:5432` (PostgreSQL), `:3306` (MariaDB), `:27017` (MongoDB), and `:6379` (Valkey) with dynamic DNS resolution and `/nginx-health`.
- **Multi-Engine Vault (`pgs`, `mdb`, `mng`, `vlk`):** PostgreSQL `16-alpine`, MariaDB `11.4`, MongoDB `8.0` Replica Set (`rs0`) with auto-generated `keyFile` (`0400`, `999:999`) + one-shot `cdv-mng-ini`, and Valkey `8-alpine` (`REDISCLI_AUTH` healthcheck).
- **Hardened Rclone VFS Layer (`<org>-cdv-rcl`):** `--vfs-cache-mode full`, `:rshared` mount propagation, `stop_grace_period: 60s`, and automatic lazy FUSE cleanup (`fusermount3 -uz` / `umount -l`).
- **ICG Standards & Documentation Suite:** Added `README.md`, `docs/USER_MANUAL.md`, `CLAUDE.md`, `.cursorrules`, `SECURITY.md`, `THIRD-PARTY-NOTICES.md`, `LICENSE`, `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, and `.github/PULL_REQUEST_TEMPLATE.md`.
