# Changelog — `cdv-datavault`

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## [1.0.7] - 2026-12-11

### Documentation
- **`mkdir -p rclone` Pre-Creation Note:** Added an explicit note in `README.md` to create `./rclone` before the first `docker compose up -d` so Docker does not auto-create it as `root:root`.

---

## [1.0.6] - 2026-12-11

### Fixed
- **`cdv-rcl` Read Access to `0600` `rclone.conf`:** Added `DAC_READ_SEARCH` to `cdv-rcl` `cap_add` so Rclone can read `:ro` host `rclone.conf` owned by the operator (`0600`) under `cap_drop: [ALL]`.
- **`cdv-rcl` S3 Outbound Network (`UOB_NETWORK`):** Attached `cdv-rcl` exclusively to `uob-network` (`global-uob-net`, `enable_icc=false`) alongside `cdv-internal`, enabling S3/Backblaze B2 connectivity without exposing database engines to WAN.

---

## [1.0.5] - 2026-12-11

### Changed
- **Configurable Rclone VFS Cache Mode:** Parametrized `--vfs-cache-mode` via `RCLONE_VFS_CACHE_MODE` (default `full`) in `docker-compose.yml` and `.env.example` for operator and `vecture-cli` control.

---

## [1.0.4] - 2026-12-11

### Documentation
- **Ubuntu AppArmor `fusermount3` Host Prerequisite:** Documented in `README.md` and `docs/USER_MANUAL.md` how to disable `/etc/apparmor.d/fusermount3` on Ubuntu 24.04+/26.04+ hosts when AppArmor blocks `cdv-rcl` FUSE mounts at `/mount/data/`.

---

## [1.0.3] - 2026-12-11

### Fixed
- **Nginx Ambassador (`nginx:latest`) Healthcheck:** Updated `cdv-amb` healthcheck to `curl -fsS ... || wget -qO- ... || exit 1` so Debian-based `nginx:latest` (`curl`) and `nginx:alpine` (`wget`) both report `healthy`.

---

## [1.0.2] - 2026-12-11

### Fixed
- **PostgreSQL 18+ (`postgres:latest`) Volume Mount:** Changed `cdv-pgs` volume mount from `/var/lib/postgresql/data` to `/var/lib/postgresql` so PostgreSQL 18+ (`pg_ctlcluster` versioned layout) and 16/17 overrides both initialize cleanly without mount-boundary errors.

---

## [1.0.1] - 2026-12-11

### Changed
- **Default `:latest` Image Policy:** Updated `.env.example` and documentation so all image tags default to `latest` (overridable per environment in `.env`), keeping the repository current without version-only commits.

### Removed
- **MariaDB (`cdv-mdb`):** Removed the `cdv-mdb` service from `docker-compose.yml`, its `.env.example` variables (`MDB_IMAGE_TAG`, `CDV_MDB_*`), and the `:3306` L4 TCP stream from `nginx/nginx.conf.template`.

---

## [1.0.0] - 2026-12-11

### Added
- **L4 Nginx Stream Ambassador (`<org>-cdv-amb`):** Single DTZ entry point routing `:5432` (PostgreSQL), `:3306` (MariaDB), `:27017` (MongoDB), and `:6379` (Valkey) with dynamic DNS resolution and `/nginx-health`.
- **Multi-Engine Vault (`pgs`, `mdb`, `mng`, `vlk`):** PostgreSQL `16-alpine`, MariaDB `11.4`, MongoDB `8.0` Replica Set (`rs0`) with auto-generated `keyFile` (`0400`, `999:999`) + one-shot `cdv-mng-ini`, and Valkey `8-alpine` (`REDISCLI_AUTH` healthcheck).
- **Hardened Rclone VFS Layer (`<org>-cdv-rcl`):** `--vfs-cache-mode full`, `:rshared` mount propagation, `stop_grace_period: 60s`, and automatic lazy FUSE cleanup (`fusermount3 -uz` / `umount -l`).
- **ICG Standards & Documentation Suite:** Added `README.md`, `docs/USER_MANUAL.md`, `CLAUDE.md`, `.cursorrules`, `SECURITY.md`, `THIRD-PARTY-NOTICES.md`, `LICENSE`, `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, and `.github/PULL_REQUEST_TEMPLATE.md`.
