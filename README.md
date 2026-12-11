<div align="center">

# vecture-core · Vecture Sovereign Infrastructure Core
### Edge Gateway Bridge (`EGB`) & Core Data Vault (`CDV`) (`v1.0.7`)

[![Umbrella Organization](https://img.shields.io/badge/Umbrella%20Org-Isora%20Cloud%20Group-0ea5e9?style=for-the-badge&logo=cloud&logoColor=white)](https://isora.com.co)
[![Architect & Designer](https://img.shields.io/badge/Architect%20%26%20Designer-Sandra%20Gabriela%20Puerto%20Torres%20(SGPT)-f59e0b?style=for-the-badge&logo=shield&logoColor=white)](https://www.linkedin.com/in/sandra-puerto/)
[![Implementation](https://img.shields.io/badge/Implementation-Google%20Antigravity%20AI-6366f1?style=for-the-badge&logo=google&logoColor=white)](#attribution--license)
[![Security](https://img.shields.io/badge/Security-Zero%20Public%20Ports-10b981?style=for-the-badge)](SECURITY.md)
[![License](https://img.shields.io/badge/License-Apache--2.0-blue.svg?style=for-the-badge)](LICENSE)

> **«Isolation by design, not by discipline»**
>
> 📖 **[User Manual & Step-by-Step Deployment](docs/USER_MANUAL.md)** · 🔒 **[Security Policy](SECURITY.md)** · 📜 **[Third-Party Notices](THIRD-PARTY-NOTICES.md)**

</div>

---

## 1. Overview

`vecture-core` is the foundational infrastructure repository of the **Vecture** architecture under **Isora Cloud Group (ICG)**. It provisions the **Edge Gateway Bridge (`EGB`)** and the **Core Data Vault (`CDV`)** so sovereign **Application Packaged Modules (APMs)** (such as `vecture-nextcloud`) can operate behind strict network segmentation with zero public ports.

### Core Architectural Principles
- **Zero Public Ports:** No HTTP/HTTPS or database port is bound to `0.0.0.0` or `::`. Only `<org>-gtw-npm` optionally binds admin `:81` to `ADMIN_BIND_IP` (`127.0.0.1`).
- **Pre-Created External Networks:** `EDGE_GATEWAY_NETWORK`, `CDV_INTERNAL_NETWORK` (`--internal`), and `DTZ_NETWORK` are declared `external: true` and must be pre-created manually by the operator with required `--subnet` and ICC policies.
- **L4 + L7 Boundary Encapsulation:** `<org>-gtw-cfd` never touches `DTZ_NETWORK`, and data engines (`pgs`, `mng`, `vlk`, `rcl`) never touch `DTZ_NETWORK` directly—only `<org>-gtw-npm` and `<org>-cdv-amb` bridge into `DTZ_NETWORK`.
- **1:1 `.env.example` Parity:** Every `${VAR}` interpolated in `docker-compose.yml` exists in its respective `.env.example`, with both Compose placeholders (`:${VAR:-latest}`) and `.env.example` defaulting to `latest` (overridable per environment) so the repository stays current without version-only updates.

---

## 2. Architecture

```mermaid
flowchart TB
    Internet["Internet / Cloudflare Edge"]
    CFD["<org>-gtw-cfd (Cloudflared)<br/>EDGE_GATEWAY_NETWORK only"]
    NPM["<org>-gtw-npm (Nginx Proxy Manager)<br/>EDGE_GATEWAY_NETWORK <-> DTZ_NETWORK"]
    DTZ["DTZ_NETWORK (Domain Trust Zone)"]
    APM["APM Ambassadors (e.g. vecture-nextcloud)"]
    AMB["<org>-cdv-amb (Nginx L4 Stream)<br/>:5432 | :27017 | :6379"]
    CDV_INT["CDV_INTERNAL_NETWORK (--internal, No WAN)"]
    ENG["CDV Engines<br/>pgs | mng (rs0) | vlk | rcl"]

    Internet --> CFD --> NPM --> DTZ
    DTZ --> APM
    DTZ -->|"L4 TCP Stream"| AMB
    AMB --- CDV_INT --- ENG
```

---

## 3. Repository Structure

| Module | Role | Key Containers (`<ORG_NAME>-<layer>-<subcomponent>`) | Documentation |
|---|---|---|---|
| [`edge-gateway/`](edge-gateway/README.md) | **Edge Gateway Bridge (`EGB`)** | `<org>-gtw-cfd`, `<org>-gtw-npm` | [edge-gateway/README.md](edge-gateway/README.md) |
| [`datavault/`](datavault/README.md) | **Core Data Vault (`CDV`)** | `<org>-cdv-amb`, `pgs`, `mng`, `mng-ini`, `vlk`, `rcl` | [datavault/README.md](datavault/README.md) |
| [`docs/USER_MANUAL.md`](docs/USER_MANUAL.md) | Step-by-step operations & troubleshooting | — | [docs/USER_MANUAL.md](docs/USER_MANUAL.md) |

---

## 4. Quick Start

> [!IMPORTANT]
> **Mandatory Precondition:** Pre-create `EDGE_GATEWAY_NETWORK`, `CDV_INTERNAL_NETWORK` (`--internal`), `DTZ_NETWORK`, and `UOB_NETWORK` (`global-uob-net`, `enable_icc=false`) before deploying. On a **new Ubuntu 24.04+/26.04+ host**, disable the AppArmor `fusermount3` profile once per server so `cdv-rcl` can mount FUSE at `/mount/data/`:
> ```bash
> sudo ln -sf /etc/apparmor.d/fusermount3 /etc/apparmor.d/disable/
> sudo apparmor_parser -R /etc/apparmor.d/fusermount3
> ```

```bash
# 1. Pre-create networks
docker network create --subnet 10.10.1.0/24 acme-gtw-edge
docker network create --internal --subnet 10.20.2.0/24 acme-cdv-int
docker network create --subnet 10.10.0.0/24 acme-dtz

# 2. Deploy Edge Gateway Bridge (EGB)
cd edge-gateway && cp .env.example .env && chmod 600 .env
# Populate CLOUDFLARE_TUNNEL_TOKEN
docker compose up -d && cd ..

# 3. Deploy Core Data Vault (CDV)
cd datavault && cp .env.example .env && chmod 600 .env
mkdir -p rclone
# Populate CDV_*_PASSWORD values
docker compose up -d && cd ..
```

For detailed configuration, MongoDB Replica Set (`rs0`) URIs, Rclone VFS tuning, and troubleshooting, see [docs/USER_MANUAL.md](docs/USER_MANUAL.md).

---

## 5. Attribution & License

- **Architecture:** **Vecture** · **Umbrella Organization:** [Isora Cloud Group](https://isora.com.co)
- **Architect & Designer:** **Sandra Gabriela Puerto Torres (SGPT)** — [Website](https://sandrapuerto.com) · [GitHub](https://github.com/sandra-puerto) · [LinkedIn](https://www.linkedin.com/in/sandra-puerto/)
- **AI Engineering:** **Google Antigravity AI**
- **Contact:** `contact@isora.com.co` · **Security:** `security@isora.com.co`
- **License:** [Apache License, Version 2.0](LICENSE) (`Apache-2.0`) · See [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md) for upstream notices (`SSPL v1` on MongoDB).
