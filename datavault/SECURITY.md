# Security Policy — `cdv-datavault`

- **Repository:** `cdv-datavault`
- **Security Operations:** `security@isora.com.co`
- **General Contact:** `contact@isora.com.co`
- **Revision:** `1.0.0`
- **Status:** Active

---

## 1. Supported Versions

| Version | Supported | Notes |
|---|---|---|
| `1.0.x` | :white_check_mark: | Current production baseline (`PostgreSQL 16`, `MariaDB 11.4`, `MongoDB 8.0`, `Valkey 8`, `Rclone 1.76.1`) |

---

## 2. Reporting a Vulnerability

Do **not** report security vulnerabilities through public GitHub issues or pull requests.

Send vulnerability reports to **`security@isora.com.co`** with:
- Affected engine/component and version tags.
- Steps to reproduce and potential impact.

---

## 3. Response Timeline

The response targets below are **voluntary, non-binding operational goals** and do not constitute a commercial SLA:
- **Initial acknowledgment:** within 72 hours.
- **Triage & severity assessment:** within 7 business days.
- **Remediation / advisory:** coordinated with reporter prior to public disclosure.

---

## 4. Operational Security Guidelines

1. **Zero Public Ports:** Never publish `0.0.0.0`, `::`, or host ports for data engines.
2. **Pre-Created Network Isolation:** Keep `CDV_INTERNAL_NETWORK` strictly `--internal` and attach only `<org>-cdv-amb` to `DTZ_NETWORK`.
3. **Secret & KeyFile Hygiene:** Keep `.env` at `0600`, never commit `.env`, `rclone/`, `*.key`, or `volumes/`, and keep `mongo.key` at `0400` (`999:999`).
4. **FUSE Least Privilege:** Confine `SYS_ADMIN` and `/dev/fuse` strictly to `<org>-cdv-rcl` with `cap_drop: [ALL]`.
