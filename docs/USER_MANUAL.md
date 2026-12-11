# User Manual & Step-by-Step Deployment — `vecture-core`
### Vecture Edge Gateway Bridge (`EGB`) & Core Data Vault (`CDV`) (`v1.0.4`)

- **Component:** `vecture-core` (`EGB` + `CDV`)
- **Version:** `1.0.4`
- **License:** `Apache-2.0`
- **Author & Architect:** Sandra Gabriela Puerto Torres (SGPT) / Isora Cloud Group
- **AI Engineering:** Google Antigravity AI
- **Contact & Support:** `contact@isora.com.co` | `security@isora.com.co`

---

## Table of Contents
1. [Prerequisites](#1-prerequisites)
2. [Step 1: Pre-Create Vecture Networks](#2-step-1-pre-create-vecture-networks)
3. [Step 2: Deploy Edge Gateway Bridge (`edge-gateway`)](#3-step-2-deploy-edge-gateway-bridge-edge-gateway)
4. [Step 3: Deploy Core Data Vault (`datavault`)](#4-step-3-deploy-core-data-vault-datavault)
5. [Step 4: Connect Vecture APMs on `DTZ_NETWORK`](#5-step-4-connect-vecture-apms-on-dtz_network)
6. [Troubleshooting](#6-troubleshooting)

---

## 1. Prerequisites

- Linux host with Docker Engine and Docker Compose v2.20+.
- `/dev/fuse` available on the host for `<org>-cdv-rcl`.
- Cloudflare Zero Trust Tunnel token for `<org>-gtw-cfd`.

---

## 2. Step 1: Pre-Create Vecture Networks

All networks are declared `external: true`. Create them manually with your IPAM and ICC policies before deploying:

```bash
# Edge Gateway narrow bus (between cfd and npm)
docker network create --subnet 10.10.1.0/24 acme-gtw-edge

# Core Data Vault strictly internal bridge (no internet egress)
docker network create --internal --subnet 10.20.2.0/24 acme-cdv-int

# Organization Domain Trust Zone (shared by npm, cdv-amb, and APM ambassadors)
docker network create --subnet 10.10.0.0/24 acme-dtz
```

---

## 3. Step 2: Deploy Edge Gateway Bridge (`edge-gateway`)

```bash
cd edge-gateway
cp .env.example .env && chmod 600 .env
# Populate ORG_NAME, EDGE_GATEWAY_NETWORK, DTZ_NETWORK, CLOUDFLARE_TUNNEL_TOKEN
docker compose up -d
docker compose ps
```

- Access the NPM admin UI strictly over loopback (`http://127.0.0.1:81` or via SSH tunnel). Never set `ADMIN_BIND_IP=0.0.0.0`.

---

## 4. Step 3: Deploy Core Data Vault (`datavault`)

Generate safe credentials (avoiding `+`, `/`, `=`):

```bash
openssl rand -base64 48 | tr -d '+/=\n' | cut -c1-48
```

```bash
cd ../datavault
cp .env.example .env && chmod 600 .env
mkdir -p rclone
# Populate ORG_NAME, CDV_INTERNAL_NETWORK, DTZ_NETWORK, and all CDV_*_PASSWORD values
docker compose up -d
docker compose ps
```

Expected states:
- `<org>-cdv-mng-ini`: `Exited (0)` (`Replica set initiated.`)
- `<org>-cdv-amb`, `pgs`, `mng`, `vlk`, `rcl`: `healthy`

---

## 5. Step 4: Connect Vecture APMs on `DTZ_NETWORK`

- **Ingress (from NPM):** route proxy hosts to `http://<org>-<pkg>-<mode>-amb:80`.
- **Persistence (from APM `iso` mode):** point `NC_EXT_DB_HOST` / `NC_EXT_VALKEY_HOST` to `<org>-cdv-amb`.
- **MongoDB Replica Set (`rs0`):**
  ```text
  mongodb://<user>:<password>@<org>-cdv-amb:27017/admin?directConnection=true&replicaSet=rs0
  ```

---

## 6. Troubleshooting

| Symptom | Probable Cause | Solution |
|---|---|---|
| `network ... declared as external, but could not be found` | Pre-created network missing | Run `docker network create` for `EDGE_GATEWAY_NETWORK`, `CDV_INTERNAL_NETWORK`, and `DTZ_NETWORK` |
| `gtw-cfd` stays `Created` / waiting | `gtw-npm` healthcheck still starting or failed | Check `docker logs <org>-gtw-npm` |
| `cdv-rcl` fails with `fusermount3: mount failed: Permission denied` | Ubuntu 24.04+/26.04+ host AppArmor `fusermount3` profile blocks `/mount/data/` | Run `sudo ln -sf /etc/apparmor.d/fusermount3 /etc/apparmor.d/disable/ && sudo apparmor_parser -R /etc/apparmor.d/fusermount3` on the host |
| `cdv-rcl` fails with `Socket not connected` | Stale FUSE mountpoint after ungraceful stop | Restart `<org>-cdv-rcl`; entrypoint runs `fusermount3 -uz` / `umount -l` automatically |
| APM on `DTZ_NETWORK` cannot reach `cdv-pgs` | Engines are intentionally isolated on `CDV_INTERNAL_NETWORK` | Connect via `<org>-cdv-amb` on `DTZ_NETWORK` |
