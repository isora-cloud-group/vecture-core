# Changelog — `vecture-core`

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## [1.0.7] - 2026-12-11

### Documentation
- **Host & Rclone Directory Notes:** Added the one-time Ubuntu 24.04+/26.04+ AppArmor `fusermount3` host prerequisite note to `README.md` and the `mkdir -p rclone` pre-creation note to `datavault/README.md`.

---

## [1.0.6] - 2026-12-11

### Fixed
- **`cdv-rcl` Config Permissions (`DAC_READ_SEARCH`):** Added `DAC_READ_SEARCH` to `cdv-rcl` `cap_add` so Rclone can read host `0600` `rclone.conf` files (`:ro`) owned by non-root operators while keeping `cap_drop: [ALL]`.
- **`cdv-rcl` S3 Outbound Connectivity (`UOB_NETWORK`):** Attached `cdv-rcl` to `uob-network` (`global-uob-net`, `enable_icc=false`, `external: true`) so Rclone can reach external S3/Backblaze B2 endpoints while `pgs`, `mng`, and `vlk` remain strictly isolated inside `CDV_INTERNAL_NETWORK` (`--internal`).

---

## [1.0.5] - 2026-12-11

### Changed
- **Configurable Rclone VFS Cache Mode:** Added `RCLONE_VFS_CACHE_MODE` (`full` by default; supports `full`, `writes`, `minimal`, `off`) to `datavault/docker-compose.yml` and `datavault/.env.example` so operators and `vecture-cli` can tune `--vfs-cache-mode` without modifying Compose manifests.

---

## [1.0.4] - 2026-12-11

### Documentation
- **Ubuntu AppArmor `fusermount3` Host Prerequisite:** Documented in `docs/USER_MANUAL.md`, `datavault/README.md`, and `datavault/docs/USER_MANUAL.md` how to disable the host `/etc/apparmor.d/fusermount3` profile on Ubuntu 24.04+/26.04+ when it blocks FUSE mounts at `/mount/data/` inside `cdv-rcl`.

---

## [1.0.3] - 2026-12-11

### Fixed
- **Nginx Ambassador (`nginx:latest`) Healthcheck:** Updated `cdv-amb` healthcheck to try `curl -fsS` first with `wget -qO-` fallback, fixing `(unhealthy)` status on Debian-based `nginx:latest` (which ships `curl` without `wget`) while preserving `nginx:alpine` compatibility.

---

## [1.0.2] - 2026-12-11

### Fixed
- **PostgreSQL 18+ (`postgres:latest`) Volume Mount:** Changed `cdv-pgs` volume target in `datavault/docker-compose.yml` from `/var/lib/postgresql/data` to `/var/lib/postgresql` to comply with official PostgreSQL 18+ `pg_ctlcluster` directory layout while remaining compatible with 16/17 overrides.

---

## [1.0.1] - 2026-12-11

### Changed
- **Default `:latest` Image Policy:** Updated `datavault/.env.example`, `edge-gateway/.env.example`, and all documentation (`README.md`, `CLAUDE.md`, `CONTRIBUTING.md`, `THIRD-PARTY-NOTICES.md`, `SECURITY.md`) so image tags default to `latest` (overridable per environment in `.env`), keeping the repository current without version-only commits.

### Removed
- **MariaDB (`cdv-mdb`) from Core Data Vault:** Removed `cdv-mdb`, its `.env.example` variables (`MDB_IMAGE_TAG`, `CDV_MDB_*`), and the `:3306` L4 TCP stream route from `datavault/nginx/nginx.conf.template`.

---

## [1.0.0] - 2026-12-11

### Added
- **Edge Gateway Bridge (`edge-gateway/`):** Implemented `<org>-gtw-cfd` (`cloudflare/cloudflared:2025.2.1`) and `<org>-gtw-npm` (`jc21/nginx-proxy-manager:2.12.3`) with `EDGE_GATEWAY_NETWORK` <-> `DTZ_NETWORK` segmentation and loopback-only admin UI (`127.0.0.1:81`).
- **Core Data Vault (`datavault/`):** Implemented `<org>-cdv-amb` (L4 Nginx `stream {}` ambassador), `pgs` (`PostgreSQL 16`), `mdb` (`MariaDB 11.4`), `mng` + `mng-ini` (`MongoDB 8.0` Replica Set `rs0` with `keyFile`), `vlk` (`Valkey 8`), and `rcl` (`Rclone 1.76.1` VFS full cache with lazy FUSE cleanup).
- **Vecture / ICG Documentation Suite:** Added root `README.md`, `docs/USER_MANUAL.md`, `CLAUDE.md`, `.cursorrules`, `SECURITY.md`, `THIRD-PARTY-NOTICES.md`, `LICENSE`, `.gitignore`, `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, and `.github/PULL_REQUEST_TEMPLATE.md`.
