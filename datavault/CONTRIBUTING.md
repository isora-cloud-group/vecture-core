# Contributing to `cdv-datavault`

Thank you for contributing to **Isora Cloud Group (ICG)** infrastructure modules.

---

## 1. Architectural Invariants

All pull requests must preserve the invariants defined in `CLAUDE.md`:
1. **Zero Public Ports:** Never expose host ports (`0.0.0.0`, `::`, or loopback) on data engines.
2. **External Pre-Created Networks:** `CDV_INTERNAL_NETWORK` and `DTZ_NETWORK` must remain `external: true`.
3. **1:1 `.env.example` Parity:** Every `${VAR}` in `docker-compose.yml` must exist in `.env.example`, with both `.env.example` and `docker-compose.yml` defaulting to `:latest` (overridable per environment) so the repository stays current without version-only updates.
4. **No Blind `env_file:`:** Inject only explicit keys in `environment:`.
5. **English Only:** All docs, configs, and comments must be written in English.

---

## 2. Contribution Workflow

1. Fork the repository and create a feature branch (`feat/<short-description>` or `fix/<short-description>`).
2. Validate Compose configuration against `.env.example`:
   ```bash
   CDV_PGS_PASSWORD=x CDV_MDB_PASSWORD=x CDV_MDB_ROOT_PASSWORD=x CDV_MNG_ROOT_PASSWORD=x CDV_VLK_PASSWORD=x \
     docker compose --env-file .env.example config --quiet
   ```
3. Update `README.md`, `docs/USER_MANUAL.md`, and `CHANGELOG.md` as needed.
4. Submit a pull request using `.github/PULL_REQUEST_TEMPLATE.md` without committing `.env`, `rclone/`, keys, or `volumes/`.
