## Description

<!-- Describe your changes and the problem they solve. -->

## Type of Change

- [ ] Bug fix
- [ ] New feature / hardening improvement
- [ ] Documentation update
- [ ] Configuration / `.env.example` update

## Checklist

- [ ] Preserves zero public ports (no `0.0.0.0`, `::`, or host port bindings)
- [ ] Preserves 1:1 `.env.example` parity with `docker-compose.yml` (no blind `env_file:`)
- [ ] Validated `docker compose --env-file .env.example config --quiet`
- [ ] Documentation (`README.md`, `docs/USER_MANUAL.md`, `CHANGELOG.md`) updated in English
- [ ] Zero secrets, `.env` files, `rclone/` configs, keys, or `volumes/` included in the diff
