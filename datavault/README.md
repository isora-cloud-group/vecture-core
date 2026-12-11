<div align="center">

# cdv-datavault · Hardened Core Data Vault (`CDV`)
### Centralized Persistence, Caching & Rclone VFS Vault with L4 Nginx Ambassador (`v1.0.7`)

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

`cdv-datavault` is the **Core Data Vault (CDV)** of the **Vecture** architecture under **Isora Cloud Group (ICG)**, providing an isolated, multi-engine persistence and storage-tiering layer (`PostgreSQL`, `MongoDB` with Replica Set, `Valkey`, and `Rclone VFS`) behind a single **L4 Nginx Stream Ambassador** (`<org>-cdv-amb`).

### Core Architectural Principles
- **Zero Public Ports:** No container binds `0.0.0.0`, `::`, or host ports. All DTZ traffic enters strictly over `DTZ_NETWORK` through `<org>-cdv-amb`.
- **Pre-Created External Networks:** Both `CDV_INTERNAL_NETWORK` (`--internal`, zero WAN egress) and `DTZ_NETWORK` are declared `external: true` and must be pre-created manually by the operator with required `--subnet` and ICC policies.
- **L4 Ambassador Gatekeeper:** Only `<org>-cdv-amb` attaches to `DTZ_NETWORK`; all data engines (`pgs`, `mng`, `vlk`, `rcl`) remain strictly isolated inside `CDV_INTERNAL_NETWORK`.
- **MongoDB Replica Set Ready:** `<org>-cdv-mng` boots with `--replSet` (`rs0`) and auto-generated `keyFile` (`0400`, `999:999`), initialized automatically by `<org>-cdv-mng-ini` for ACID transactions and oplog/Change Streams.
- **Rclone VFS Self-Healing:** `<org>-cdv-rcl` mounts `--vfs-cache-mode full` with `:rshared` propagation, `stop_grace_period: 60s`, and automatic lazy FUSE cleanup (`fusermount3 -uz` / `umount -l`).

---

## 2. Architecture

```mermaid
flowchart TB
    DTZ["DTZ_NETWORK (External, Pre-Created)"]
    AMB["<org>-cdv-amb (Nginx L4 Stream)<br/>:5432 | :27017 | :6379"]
    INT["CDV_INTERNAL_NETWORK (--internal, No WAN)"]
    PGS["<org>-cdv-pgs (PostgreSQL :5432)"]
    MNG["<org>-cdv-mng (MongoDB RS rs0 :27017)<br/>+ <org>-cdv-mng-ini"]
    VLK["<org>-cdv-vlk (Valkey :6379)"]
    RCL["<org>-cdv-rcl (Rclone VFS Full Cache)"]

    DTZ -->|"L4 TCP Stream"| AMB
    AMB --- INT
    INT --- PGS
    INT --- MNG
    INT --- VLK
    INT --- RCL
```

---

## 3. Component Inventory (`<ORG_NAME>-cdv-<subcomponent>`)

| Container | Default Image (`.env.example`, overridable) | Role | Exposed Port (on `DTZ_NETWORK` via `amb`) |
|---|---|---|---|
| `<org>-cdv-amb` | `nginx:latest` | L4 TCP `stream {}` Gatekeeper + `/nginx-health` | `:5432`, `:27017`, `:6379` |
| `<org>-cdv-pgs` | `postgres:latest` | Relational database (PostgreSQL) | `:5432` |
| `<org>-cdv-mng` | `mongo:latest` | Document database with Replica Set (`rs0`) + `keyFile` | `:27017` |
| `<org>-cdv-mng-ini` | `mongo:latest` | One-shot `rs.initiate()` initializer | — |
| `<org>-cdv-vlk` | `valkey/valkey:latest` | In-memory cache & transactional locks | `:6379` |
| `<org>-cdv-rcl` | `rclone/rclone:latest` | FUSE `--vfs-cache-mode full` storage layer | Host `:rshared` mount |

---

## 4. Quick Start

> [!IMPORTANT]
> **Mandatory Precondition:** Both `CDV_INTERNAL_NETWORK` and `DTZ_NETWORK` are `external: true` and must be created manually before running `docker compose up -d`. On Ubuntu 24.04+/26.04+ hosts with the `fusermount3` AppArmor profile active, disable `/etc/apparmor.d/fusermount3` once per host so `cdv-rcl` can mount FUSE inside `/mount/data/` (see [docs/USER_MANUAL.md](docs/USER_MANUAL.md)).

```bash
# 1. Pre-create isolated internal network and DTZ network
docker network create --internal --subnet 10.20.2.0/24 acme-cdv-int
docker network create --subnet 10.10.0.0/24 acme-dtz

# 2. Configure environment (1:1 parity with .env.example)
# NOTE: Always create ./rclone BEFORE the first `docker compose up -d` so Docker does
# not auto-create it as root:root, allowing `vecture` CLI to write rclone.conf directly.
cp .env.example .env && chmod 600 .env
mkdir -p rclone
# Populate ORG_NAME, CDV_INTERNAL_NETWORK, DTZ_NETWORK, and all passwords
# Generate safe passwords (no +, /, =): openssl rand -base64 48 | tr -d '+/=\n' | cut -c1-48

# 3. Deploy Core Data Vault
docker compose up -d
```

For full engine configuration, MongoDB Replica Set connection strings, Rclone VFS tuning, and troubleshooting, see [docs/USER_MANUAL.md](docs/USER_MANUAL.md).

---

## 5. Attribution & License

- **Umbrella Organization:** [Isora Cloud Group](https://isora.com.co)
- **Architect & Designer:** **Sandra Gabriela Puerto Torres (SGPT)** — [Website](https://sandrapuerto.com) · [GitHub](https://github.com/sandra-puerto) · [LinkedIn](https://www.linkedin.com/in/sandra-puerto/)
- **AI Engineering:** **Google Antigravity AI**
- **Contact:** `contact@isora.com.co` · **Security:** `security@isora.com.co`
- **License:** [Apache License, Version 2.0](LICENSE) (`Apache-2.0`) · See [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md) for upstream notices (`SSPL v1` on MongoDB).
