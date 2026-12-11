# CLAUDE.md — `vecture-core` Guidelines & Architecture Directives

> **«Isolation by design, not by discipline»**

## Repository Overview
Core infrastructure repository for the **Vecture** architecture (**Isora Cloud Group**), housing [`edge-gateway/`](edge-gateway/docker-compose.yml) (`EGB`: `cloudflared` + `nginx-proxy-manager`) and [`datavault/`](datavault/docker-compose.yml) (`CDV`: Nginx L4 Ambassador + `PostgreSQL`, `MariaDB`, `MongoDB` Replica Set `rs0`, `Valkey`, `Rclone VFS`).

## Architectural Constraints (Strict Invariants)
1. **Zero Public Ports:** Never bind `0.0.0.0` or `::` in any `docker-compose.yml`. Admin UIs bind strictly to `ADMIN_BIND_IP` (`127.0.0.1`).
2. **Pre-Created External Networks:** `EDGE_GATEWAY_NETWORK`, `CDV_INTERNAL_NETWORK` (`--internal`), and `DTZ_NETWORK` are declared `external: true` and must never be auto-created by Compose. Only `gtw-npm` and `cdv-amb` bridge into `DTZ_NETWORK`.
3. **Vecture / ICG Naming Standard:** Follow `${ORG_NAME}-gtw-<subcomponent>` (`cfd`, `npm`) and `${ORG_NAME}-cdv-<subcomponent>` (`amb`, `pgs`, `mdb`, `mng`, `mng-ini`, `vlk`, `rcl`).
4. **1:1 `.env.example` Parity & No Blind `env_file:`:** Every `${VAR}` referenced in `docker-compose.yml` must exist in its `.env.example`. Never attach `env_file: .env` to containers.
5. **Image Tag Policy:** Both `docker-compose.yml` (`:${VAR:-latest}`) and `.env.example` (`*_IMAGE_TAG=latest`) default to `latest` so the repository stays current without version-bump commits; operators may override any tag in `.env` as needed.
6. **Secret & FUSE Hygiene:** Never pass passwords in CLI flags (`REDISCLI_AUTH` only), never commit `.env`, `rclone/`, `*.key`, or `volumes/`, and preserve lazy FUSE cleanup (`fusermount3 -uz` / `umount -l`) in `cdv-rcl`.
7. **Language Rule:** All code, configs, `.env.example`, `.gitignore`, and documentation must be written strictly in English.

## Validation Commands
```bash
# Validate edge-gateway
cd edge-gateway && CLOUDFLARE_TUNNEL_TOKEN=x docker compose --env-file .env.example config --quiet

# Validate datavault
cd ../datavault && CDV_PGS_PASSWORD=x CDV_MDB_PASSWORD=x CDV_MDB_ROOT_PASSWORD=x CDV_MNG_ROOT_PASSWORD=x CDV_VLK_PASSWORD=x \
  docker compose --env-file .env.example config --quiet
```

## Attribution & Legal
- **Architecture:** Vecture · **Umbrella Organization:** Isora Cloud Group ([https://isora.com.co](https://isora.com.co))
- **Architect & Designer:** Sandra Gabriela Puerto Torres (SGPT) ([https://sandrapuerto.com](https://sandrapuerto.com))
- **AI Engineering:** Google Antigravity AI
- **Contacts:** `contact@isora.com.co` | `security@isora.com.co`
- **License:** `Apache-2.0` (see `LICENSE` and `THIRD-PARTY-NOTICES.md`)
