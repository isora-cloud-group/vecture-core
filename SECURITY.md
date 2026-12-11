# Security Policy — `vecture-core`

- **Repository:** `vecture-core`
- **Security Operations:** `security@isora.com.co`
- **General Contact:** `contact@isora.com.co`
- **Revision:** `1.0.6`
- **Status:** Active

---

## 1. Supported Versions

| Version | Supported | Notes |
|---|---|---|
| `1.0.x` | :white_check_mark: | Current production baseline (`EGB` + `CDV`) |

---

## 2. Reporting a Vulnerability

Do **not** report security vulnerabilities through public GitHub issues or pull requests.

Send vulnerability reports to **`security@isora.com.co`** with:
- Affected module (`edge-gateway` or `datavault`), component, and image tags.
- Steps to reproduce and potential impact.

---

## 3. Response Timeline

The response targets below are **voluntary, non-binding operational goals** and do not constitute a commercial SLA:
- **Initial acknowledgment:** within 72 hours.
- **Triage & severity assessment:** within 7 business days.
- **Remediation / advisory:** coordinated with reporter prior to public disclosure.

---

## 4. Operational Security Guidelines

1. **Zero Public Ports:** Never set `ADMIN_BIND_IP=0.0.0.0`; keep NPM admin `:81` on `127.0.0.1` or private management VPN.
2. **Strict Network Boundaries:** Keep `CDV_INTERNAL_NETWORK` `--internal`, keep `gtw-cfd` off `DTZ_NETWORK`, and expose CDV engines only via `cdv-amb`.
3. **Secret & KeyFile Hygiene:** Keep `.env` at `0600`, never commit `.env`, `rclone/`, `*.key`, or `volumes/`, and keep `mongo.key` at `0400` (`999:999`).
4. **Least Privilege:** Maintain `cap_drop: [ALL]` on `gtw-cfd` and `cdv-rcl` (confining `SYS_ADMIN` + `/dev/fuse` strictly to `cdv-rcl`).
