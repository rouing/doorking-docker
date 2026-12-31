<div align="center">
  <img src="docs/icon.png" alt="DoorKing Gate Manager" width="96" />
  <h1>DoorKing Gate Manager — Docker Stack</h1>
  <p><em>Self-hosted Docker Compose and Kubernetes stack running multi-arch (<code>ARM64</code> &amp; <code>x64</code>) GHCR images with PostgreSQL 18 and Caddy 2.</em></p>
  <p>
    <a href="https://github.com/rouing/doorking-api/actions/workflows/docker.yml"><img src="https://img.shields.io/github/actions/workflow/status/rouing/doorking-api/docker.yml?branch=main&amp;style=flat-square&amp;logo=docker&amp;logoColor=white&amp;label=api" alt="API Image Build" /></a>
    <a href="https://github.com/rouing/doorking-webui/actions/workflows/docker.yml"><img src="https://img.shields.io/github/actions/workflow/status/rouing/doorking-webui/docker.yml?branch=main&amp;style=flat-square&amp;logo=docker&amp;logoColor=white&amp;label=web-ui" alt="Web UI Image Build" /></a>
    <a href="https://github.com/rouing/doorking-mcp/actions/workflows/docker.yml"><img src="https://img.shields.io/github/actions/workflow/status/rouing/doorking-mcp/docker.yml?branch=main&amp;style=flat-square&amp;logo=docker&amp;logoColor=white&amp;label=mcp" alt="MCP Image Build" /></a>
    <a href="https://doorking-docs.docs7.io/deploy/docker-compose-and-caddy"><img src="https://img.shields.io/badge/Docs-Docs7-0090ff?style=flat-square" alt="Documentation" /></a>
    <img src="https://img.shields.io/github/last-commit/rouing/doorking-docker?style=flat-square&amp;color=2EA44F" alt="Last commit" />
    <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue?style=flat-square" alt="MIT License" /></a>
  </p>
  <p>
    <img src="https://img.shields.io/badge/Docker%20Compose-v2-2496ED?style=flat-square&amp;logo=docker&amp;logoColor=white" alt="Docker Compose v2" />
    <img src="https://img.shields.io/badge/PostgreSQL-18-4169E1?style=flat-square&amp;logo=postgresql&amp;logoColor=white" alt="PostgreSQL 18" />
    <img src="https://img.shields.io/badge/Caddy-2.11.9-1F88C0?style=flat-square&amp;logo=caddy&amp;logoColor=white" alt="Caddy 2.11.9" />
    <img src="https://img.shields.io/badge/Arch-ARM64%20%C2%B7%20x64-0078D4?style=flat-square" alt="Arch ARM64 · x64" />
  </p>
</div>

---

## Overview

`doorking-docker` deploys the DoorKing Gate Manager stack behind a single public origin using prebuilt `linux/amd64` and `linux/arm64` GHCR images. It ships `docker-compose.yml`, a digest-pinned `caddy:2.11.9-alpine` proxy (`Caddyfile`), `postgres:18-alpine`, and starter Kubernetes manifests in [`k8s/`](k8s/).

Serving every service under one hostname (such as `gate.example.com`) keeps browser sessions, passkeys, OAuth 2.1 flows, SSE streams, and ESP32-P4 bridge WebSockets same-origin.

## Documentation

- **Docker Compose & Caddy:** [doorking-docs.docs7.io/deploy/docker-compose-and-caddy](https://doorking-docs.docs7.io/deploy/docker-compose-and-caddy)
- **Kubernetes Manifests (`k8s/`):** [doorking-docs.docs7.io/deploy/kubernetes-manifests](https://doorking-docs.docs7.io/deploy/kubernetes-manifests)
- **Bare-Metal Install:** [doorking-api.docs7.io/install/bare-metal](https://doorking-api.docs7.io/install/bare-metal)
- **AI Agent Index:** [doorking-docs.docs7.io/llms.txt](https://doorking-docs.docs7.io/llms.txt)

## Features

- **Single-origin routing:** Proxies `/api/*`, OAuth 2.1, and bridge WebSockets to `api:8080`, `/mcp/*` to `mcp:8081`, and `/*` to `web-ui:8080`; returns `404` on `/internal/*`.
- **Automatic & On-Demand TLS:** Let's Encrypt with HTTP/3 and post-quantum TLS 1.3. Per-gate custom domains verify via `/internal/caddy/ask` on the `api` container.
- **Multi-arch GHCR images:** Supports x86_64, Raspberry Pi 4/5, Graviton, Apple Silicon, and Ampere without local builds.
- **Healthcheck-gated PostgreSQL 18:** Internal-only `db` network with durable volumes.
- **Starter `k8s/` manifests:** `namespace.yaml`, `api.yaml`, `mcp.yaml`, `web-ui.yaml`, `ingress.yaml`, and `httproute.yaml`.
- **Hardened defaults:** `HSTS`, `nosniff`, `DENY`, `same-origin`, stripped `Server` header, and `seccomp.json`.

## Requirements

- Docker Engine 24+ with Docker Compose v2 (`docker compose`)
- Public DNS `A`/`AAAA` record (e.g. `gate.example.com` -> `203.0.113.10`) with ports `80/tcp`, `443/tcp`, and `443/udp` open
- DoorKing DKS Cloud account (or compatible transport), gate phone number, and 4-digit master code

## Quick Start

```sh
git clone https://github.com/rouing/doorking-docker.git
cd doorking-docker
cp .env.example .env && chmod 600 .env
# Edit .env: set POSTGRES_PASSWORD, PUBLIC_HOST=gate.example.com, PUBLIC_IP=203.0.113.10
docker compose up -d
docker compose logs api | grep -i setup
```

Open `https://gate.example.com` and enter the printed setup code to create the first admin account. For Kubernetes, apply [`k8s/`](k8s/) using the [Kubernetes Manifests guide](https://doorking-docs.docs7.io/deploy/kubernetes-manifests).

## Development & Tests

```sh
yq eval . docker-compose.yml > /dev/null
docker compose --env-file .env.example config --quiet
docker run --rm -v "$PWD/Caddyfile:/etc/caddy/Caddyfile:ro" \
  caddy:2.11.9-alpine caddy validate --config /etc/caddy/Caddyfile --adapter caddyfile
npx --yes prettier@3.10.3 --check README.md docker-compose.yml
```

Upgrade with `git pull && docker compose pull && docker compose up -d`.

## Contributing

Keep `.env.example`, `docker-compose.yml`, `Caddyfile`, `k8s/`, and `README.md` in sync. Use RFC 2606 domains (`gate.example.com`) and RFC 5737 IPs (`203.0.113.10`) only.

## Related Repositories

| Repository                                                                      | Docs                                                                   | Description                                                            |
| ------------------------------------------------------------------------------- | ---------------------------------------------------------------------- | ---------------------------------------------------------------------- |
| [`rouing/doorking-api`](https://github.com/rouing/doorking-api)                 | [Docs](https://doorking-api.docs7.io)                                  | Fastify REST API, PostgreSQL 18, Series 30/4E/1812 codecs, OpenAPI 3.1 |
| [`rouing/doorking-webui`](https://github.com/rouing/doorking-webui)             | [Docs](https://doorking-docs.docs7.io/web-ui/overview)                 | React 19 + `floor/material` + Vite 8 PWA with Web Serial               |
| [`rouing/doorking-mcp`](https://github.com/rouing/doorking-mcp)                 | [Docs](https://doorking-mcp.docs7.io)                                  | `@rouing/doorking-mcp` stdio & Streamable HTTP server                  |
| [`rouing/doorking-protocol`](https://github.com/rouing/doorking-protocol)       | [Docs](https://doorking-protocol.docs7.io)                             | Browser-safe `@rouing/doorking-protocol` stream & contract package     |
| [`rouing/doorking-android`](https://github.com/rouing/doorking-android)         | [Docs](https://doorking-docs.docs7.io/android/overview)                | Kotlin + Compose app for Android, Wear OS, and Android Auto            |
| [`rouing/doorking-win`](https://github.com/rouing/doorking-win)                 | [Docs](https://doorking-docs.docs7.io/windows/overview)                | Windows 11 WinUI 3 + .NET 10 desktop client (ARM64 & x64)              |
| [`rouing/doorking-lora-bridge`](https://github.com/rouing/doorking-lora-bridge) | [Docs](https://doorking-docs.docs7.io/bridge/overview-and-variants)    | ESP32-P4 RS-232/LoRa USB-to-WSS bridge firmware (ESP-IDF v6.1.1)       |
| **[`rouing/doorking-docker`](https://github.com/rouing/doorking-docker)**       | [Docs](https://doorking-docs.docs7.io/deploy/docker-compose-and-caddy) | Docker Compose + Caddy TLS deployment with GHCR images                 |
| [`rouing/doorking-alexa`](https://github.com/rouing/doorking-alexa)             | [Docs](https://doorking-docs.docs7.io/alexa/overview)                  | Stateless AWS Lambda (`nodejs26.x`, `arm64`) Alexa Smart Home v3       |
| [`rouing/doorking-docs`](https://github.com/rouing/doorking-docs)               | [Docs](https://doorking-docs.docs7.io)                                 | Unified Docs7 portal for the DoorKing Gate Manager ecosystem           |

## Disclaimer

DoorKing Gate Manager is an independent open-source project and is not affiliated with, endorsed by, or sponsored by DoorKing, Inc. (DKS).

## License

Licensed under the [MIT License](LICENSE).

_Last reviewed: 2026-12-31_
