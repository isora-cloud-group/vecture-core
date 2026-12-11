# edge-gateway · Vecture Edge Gateway Bridge (`EGB`)

> **«Isolation by design, not by discipline»**

Edge ingress gateway for the **Vecture** architecture (**Isora Cloud Group**) following the `<ORG_NAME>-gtw-<subcomponent>` naming standard:

- `<ORG_NAME>-gtw-cfd`: Cloudflare Tunnel (`cloudflared`), confined strictly to `EDGE_GATEWAY_NETWORK`.
- `<ORG_NAME>-gtw-npm`: Nginx Proxy Manager, bridging `EDGE_GATEWAY_NETWORK` and `DTZ_NETWORK` (admin `:81` bound to `127.0.0.1`).

## Preconditions & Quick Start
```bash
docker network create --subnet 10.10.1.0/24 acme-gtw-edge
docker network create --subnet 10.10.0.0/24 acme-dtz

cd edge-gateway
cp .env.example .env && chmod 600 .env
# Populate CLOUDFLARE_TUNNEL_TOKEN in .env
docker compose up -d
```
