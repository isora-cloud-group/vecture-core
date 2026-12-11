# CLAUDE.md — `cdv-datavault` Guidelines & Architecture Directives

> **«Isolation by design, not by discipline»**

## Repository Overview
Production Docker Compose **Core Data Vault (CDV)** for **Isora Cloud Group (ICG)**, centralizing **PostgreSQL**, **MariaDB**, **MongoDB** (Replica Set `rs0` + `keyFile`), **Valkey**, and **Rclone VFS** (`--vfs-cache-mode full`) behind a single **L4 Nginx Stream Ambassador** (`<org>-cdv-amb`).

## Architectural Constraints (Strict Invariants)
1. **Zero Public Ports:** Never bind `0.0.0.0`, `::`, or host ports in `docker-compose.yml`. All DTZ access flows through `${ORG_NAME}-cdv-amb` on `DTZ_NETWORK`.
2. **Pre-Created External Networks:** Both `CDV_INTERNAL_NETWORK` (`--internal`) and `DTZ_NETWORK` are declared `external: true` and must never be auto-created by Compose. Only `cdv-amb` attaches to `DTZ_NETWORK`.
3. **ICG Naming Standard:** All containers and volume directories must follow `${ORG_NAME}-cdv-<subcomponent>` (`amb`, `pgs`, `mdb`, `mng`, `mng-ini`, `vlk`, `rcl`).
4. **1:1 `.env.example` Parity & No Blind `env_file:`:** Every `${VAR}` referenced in `docker-compose.yml` must exist in `.env.example`. Never attach `env_file: .env` to containers.
5. **Image Tag Policy:** Both `docker-compose.yml` (`:${VAR:-latest}`) and `.env.example` (`*_IMAGE_TAG=latest`) default to `latest` so the repository stays current without version-bump commits; operators may override any tag in `.env` as needed.
6. **Secret & FUSE Hygiene:** Never pass passwords in CLI flags (`REDISCLI_AUTH` only), never commit `.env`, `rclone/`, `*.key`, or `volumes/`, and preserve lazy FUSE cleanup (`fusermount3 -uz` / `umount -l`) in `cdv-rcl`.
7. **Language Rule:** All code, configs, `.env.example`, `.gitignore`, and documentation must be written strictly in English.

## Validation Commands
```bash
CDV_PGS_PASSWORD=x CDV_MDB_PASSWORD=x CDV_MDB_ROOT_PASSWORD=x CDV_MNG_ROOT_PASSWORD=x CDV_VLK_PASSWORD=x \
  docker compose --env-file .env.example config --quiet
```

## Attribution & Legal
- **Umbrella Organization:** Isora Cloud Group ([https://isora.com.co](https://isora.com.co))
- **Architect & Designer:** Sandra Gabriela Puerto Torres (SGPT) ([https://sandrapuerto.com](https://sandrapuerto.com))
- **AI Engineering:** Google Antigravity AI
- **Contacts:** `contact@isora.com.co` | `security@isora.com.co`
- **License:** `Apache-2.0` (see `LICENSE` and `THIRD-PARTY-NOTICES.md`)
