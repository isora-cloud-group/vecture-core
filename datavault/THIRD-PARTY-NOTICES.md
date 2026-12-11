# Third-Party Notices — `cdv-datavault`

> **Informational Notice Only (Not Legal Advice):**  
> This repository packages orchestration manifests and documentation licensed under **Apache-2.0**. Upstream container images pulled at runtime remain governed by their own respective licenses.

---

## Upstream Software Inventory

| Image / Project | Role | Upstream License | Managed Commercial Deployment Flag |
|---|---|---|---|
| `postgres` (`postgres:latest`) | Relational database (`cdv-pgs`) | `PostgreSQL License` | Standard permissive |
| `mariadb` (`mariadb:latest`) | Relational database (`cdv-mdb`) | `GPL-2.0` | Review if redistributed |
| `mongo` (`mongo:latest`) | Document database (`cdv-mng`, `cdv-mng-ini`) | `SSPL v1` | `[LEGAL-REVIEW-REQUIRED]` |
| `valkey/valkey` (`valkey/valkey:latest`) | In-memory cache & locks (`cdv-vlk`) | `BSD-3-Clause` | Standard permissive |
| `rclone/rclone` (`rclone/rclone:latest`) | FUSE VFS storage layer (`cdv-rcl`) | `MIT` | Standard permissive |
| `nginx` (`nginx:latest`) | L4 Stream Ambassador (`cdv-amb`) | `2-Clause BSD` | Standard permissive |

---

## Nominative Trademark Notice

PostgreSQL, MariaDB, MongoDB, Valkey, Rclone, Nginx, and Docker are trademarks or registered trademarks of their respective owners. Their mention in this repository is strictly nominative to identify compatible upstream software.
