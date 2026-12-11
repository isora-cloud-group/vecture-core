# Changelog — `vecture-core`

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## [1.0.0] - 2026-12-11

### Added
- **Edge Gateway Bridge (`edge-gateway/`):** Implemented `<org>-gtw-cfd` (`cloudflare/cloudflared:2025.2.1`) and `<org>-gtw-npm` (`jc21/nginx-proxy-manager:2.12.3`) with `EDGE_GATEWAY_NETWORK` <-> `DTZ_NETWORK` segmentation and loopback-only admin UI (`127.0.0.1:81`).
- **Core Data Vault (`datavault/`):** Implemented `<org>-cdv-amb` (L4 Nginx `stream {}` ambassador), `pgs` (`PostgreSQL 16`), `mdb` (`MariaDB 11.4`), `mng` + `mng-ini` (`MongoDB 8.0` Replica Set `rs0` with `keyFile`), `vlk` (`Valkey 8`), and `rcl` (`Rclone 1.76.1` VFS full cache with lazy FUSE cleanup).
- **Vecture / ICG Documentation Suite:** Added root `README.md`, `docs/USER_MANUAL.md`, `CLAUDE.md`, `.cursorrules`, `SECURITY.md`, `THIRD-PARTY-NOTICES.md`, `LICENSE`, `.gitignore`, `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, and `.github/PULL_REQUEST_TEMPLATE.md`.
