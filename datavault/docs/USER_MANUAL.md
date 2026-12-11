# User Manual & Step-by-Step Deployment — `cdv-datavault`
### Core Data Vault (`CDV`) · PostgreSQL, MongoDB RS, Valkey & Rclone VFS (`v1.0.6`)

- **Component:** `cdv-datavault` (`CDV`)
- **Version:** `1.0.6`
- **License:** `Apache-2.0`
- **Author & Architect:** Sandra Gabriela Puerto Torres (SGPT) / Isora Cloud Group
- **AI Engineering:** Google Antigravity AI
- **Contact & Support:** `contact@isora.com.co` | `security@isora.com.co`

---

## Table of Contents
1. [Prerequisites](#1-prerequisites)
2. [Step 1: Pre-Create External & Internal Networks](#2-step-1-pre-create-external--internal-networks)
3. [Step 2: Configure Environment Variables (`.env`)](#3-step-2-configure-environment-variables-env)
4. [Step 3: Deploy & Verify](#4-step-3-deploy--verify)
5. [Step 4: Connecting APM Clients on `DTZ_NETWORK`](#5-step-4-connecting-apm-clients-on-dtz_network)
6. [Step 5: Rclone VFS Tuning & Recovery](#6-step-5-rclone-vfs-tuning--recovery)
7. [Troubleshooting](#7-troubleshooting)

---

## 1. Prerequisites

- Linux host with Docker Engine and Docker Compose v2.20+.
- `/dev/fuse` available on the host for `<org>-cdv-rcl`.
- Optional `rclone/rclone.conf` placed inside `RCLONE_CONFIG_DIR` (`./rclone`) when connecting to S3 / Backblaze B2 remotes (set `RCLONE_REMOTE_TARGET=remote:bucket/path`).

---

## 2. Step 1: Pre-Create External & Internal Networks

Both `CDV_INTERNAL_NETWORK` and `DTZ_NETWORK` are declared `external: true`. Create them manually with your required IPAM and ICC flags before deploying:

```bash
# Strictly internal CDV bridge (no internet egress, lateral comms only)
docker network create --internal --subnet 10.20.2.0/24 acme-cdv-int

# Domain Trust Zone network (shared with APM ambassadors)
docker network create --subnet 10.10.0.0/24 acme-dtz
```

---

## 3. Step 2: Configure Environment Variables (`.env`)

```bash
cp .env.example .env && chmod 600 .env
mkdir -p rclone
```

Generate safe credentials (avoiding `+`, `/`, `=` characters):

```bash
openssl rand -base64 48 | tr -d '+/=\n' | cut -c1-48
```

Populate `ORG_NAME`, `CDV_INTERNAL_NETWORK`, `DTZ_NETWORK`, `CDV_PGS_PASSWORD`, `CDV_MNG_ROOT_PASSWORD`, and `CDV_VLK_PASSWORD`.

---

## 4. Step 3: Deploy & Verify

```bash
docker compose up -d
docker compose ps
```

Expected states:
- `<org>-cdv-mng-ini`: `Exited (0)` (`Replica set initiated.`)
- `<org>-cdv-amb`, `...-pgs`, `...-mng`, `...-vlk`, `...-rcl`: `healthy`

---

## 5. Step 4: Connecting APM Clients on `DTZ_NETWORK`

All APM clients on `DTZ_NETWORK` connect exclusively to `<ORG_NAME>-cdv-amb`:

- **PostgreSQL:** `host=<org>-cdv-amb port=5432`
- **Valkey:** `redis://:<password>@<org>-cdv-amb:6379`
- **MongoDB Replica Set (`rs0`):**
  ```text
  mongodb://<user>:<password>@<org>-cdv-amb:27017/admin?directConnection=true&replicaSet=rs0
  ```

---

## 6. Step 5: Rclone VFS Tuning & Recovery

- **Cache headroom:** Reserve at least **1.5x** of `RCLONE_VFS_CACHE_MAX_SIZE` in free disk space (e.g., `>= 30G` free for `20G` cache) to absorb parallel upload bursts.
- **Lazy unmount recovery:** On startup and `SIGTERM`/`SIGINT` (`stop_grace_period: 60s`), `<org>-cdv-rcl` runs `fusermount3 -uz /mount/data || umount -l /mount/data` to clear stale `ENOTCONN` FUSE mounts automatically.
- **Consumer mounting:** Point APM containers to the parent directory `RCLONE_MOUNT_DIR` (`:rslave`) rather than `/mount/data` directly.
- **Ubuntu 24.04+ / 26.04+ AppArmor host prerequisite:** If the host enforces `/etc/apparmor.d/fusermount3`, the kernel transitions `/usr/bin/fusermount3` to that host profile even inside `apparmor:unconfined` containers and blocks `/mount/data/` (`failed mntpnt match`). Disable the host `fusermount3` profile once per host:
  ```bash
  sudo ln -sf /etc/apparmor.d/fusermount3 /etc/apparmor.d/disable/
  sudo apparmor_parser -R /etc/apparmor.d/fusermount3
  ```

---

## 7. Troubleshooting

| Symptom | Probable Cause | Solution |
|---|---|---|
| `cdv-mng-ini` fails to connect | `cdv-mng` still starting or wrong `CDV_MNG_ROOT_PASSWORD` | Check `docker logs <org>-cdv-mng` and verify `CDV_MNG_ROOT_PASSWORD` |
| `fusermount3: mount failed: Permission denied` | Ubuntu 24.04+/26.04+ host AppArmor `fusermount3` profile blocks `/mount/data/` | Disable the host profile (`sudo ln -sf /etc/apparmor.d/fusermount3 /etc/apparmor.d/disable/ && sudo apparmor_parser -R /etc/apparmor.d/fusermount3`) and restart `<org>-cdv-rcl` |
| `failed to mount FUSE fs: Socket not connected` | Stale FUSE mountpoint after `SIGKILL` | Restart `<org>-cdv-rcl`; entrypoint automatically runs `umount -l` before mounting |
| Client on `DTZ_NETWORK` cannot resolve `cdv-pgs` | Engines are intentionally isolated on `CDV_INTERNAL_NETWORK` | Point clients to `<ORG_NAME>-cdv-amb` instead of internal engine names |
| MongoDB transaction fails with `Transaction numbers are only allowed on a replica set` | Client connected without `rs0` or `cdv-mng-ini` did not complete | Verify `<org>-cdv-mng-ini` exited `0` and include `replicaSet=rs0` in the URI |
