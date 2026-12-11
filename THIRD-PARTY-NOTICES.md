# Third-Party Notices — `vecture-core`

> **Informational Notice Only (Not Legal Advice):**  
> This repository packages orchestration manifests and documentation licensed under **Apache-2.0**. Upstream container images pulled at runtime remain governed by their own respective licenses.

---

## Upstream Software Inventory

| Image / Project | Role | Upstream License | Managed Commercial Deployment Flag |
|---|---|---|---|
| `cloudflare/cloudflared` (`2025.2.1`) | Zero Trust Tunnel (`edge-gateway`) | `Apache-2.0` | Standard permissive |
| `jc21/nginx-proxy-manager` (`2.12.3`) | Reverse Proxy & TLS (`edge-gateway`) | `MIT` | Standard permissive |
| `nginx` (`alpine`) | L4 Stream Ambassador (`datavault`) | `2-Clause BSD` | Standard permissive |
| `postgres` (`16-alpine`) | Relational database (`datavault`) | `PostgreSQL License` | Standard permissive |
| `mariadb` (`11.4`) | Relational database (`datavault`) | `GPL-2.0` | Review if redistributed |
| `mongo` (`8.0`) | Document database (`datavault`) | `SSPL v1` | `[LEGAL-REVIEW-REQUIRED]` |
| `valkey/valkey` (`8-alpine`) | In-memory cache & locks (`datavault`) | `BSD-3-Clause` | Standard permissive |
| `rclone/rclone` (`1.76.1`) | FUSE VFS storage layer (`datavault`) | `MIT` | Standard permissive |

---

## Nominative Trademark Notice

Cloudflare, Nginx, Nginx Proxy Manager, PostgreSQL, MariaDB, MongoDB, Valkey, Rclone, and Docker are trademarks or registered trademarks of their respective owners. Their mention in this repository is strictly nominative to identify compatible upstream software.
