<div align="center">
  <img src="docs/icon.png" alt="DoorKing Gate Manager" width="96" />
  <h1>DoorKing Gate Manager — Docker Stack</h1>
  <p><em>Turnkey self-hosted Docker Compose stack running prebuilt multi-arch (<code>ARM64</code> &amp; <code>x64</code>) GHCR images with PostgreSQL 18 and Caddy 2 (Post-Quantum TLS 1.3).</em></p>
  <p>
    <a href="https://github.com/rouing/doorking-api/actions/workflows/docker.yml"><img src="https://img.shields.io/github/actions/workflow/status/rouing/doorking-api/docker.yml?branch=main&style=flat-square&logo=docker&logoColor=white&label=api%20image" alt="API Image Build" /></a>
    <a href="https://github.com/rouing/doorking-webui/actions/workflows/docker.yml"><img src="https://img.shields.io/github/actions/workflow/status/rouing/doorking-webui/docker.yml?branch=main&style=flat-square&logo=docker&logoColor=white&label=web-ui%20image" alt="Web UI Image Build" /></a>
    <a href="https://github.com/rouing/doorking-mcp/actions/workflows/docker.yml"><img src="https://img.shields.io/github/actions/workflow/status/rouing/doorking-mcp/docker.yml?branch=main&style=flat-square&logo=docker&logoColor=white&label=mcp%20image" alt="MCP Image Build" /></a>
    <a href="https://github.com/rouing/doorking-docker/tags"><img src="https://img.shields.io/github/v/tag/rouing/doorking-docker?style=flat-square&label=version&color=0078D4" alt="Version" /></a>
    <a href="https://github.com/rouing/doorking-docker/commits/main"><img src="https://img.shields.io/github/last-commit/rouing/doorking-docker?style=flat-square&color=2EA44F" alt="Last Commit" /></a>
    <a href="LICENSE"><img src="https://img.shields.io/github/license/rouing/doorking-docker?style=flat-square&color=blue" alt="License: MIT" /></a>
  </p>
  <p>
    <img src="https://img.shields.io/badge/Docker%20Compose-v2-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker Compose v2" />
    <img src="https://img.shields.io/badge/PostgreSQL-18-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL 18" />
    <img src="https://img.shields.io/badge/Caddy-2%20%C2%B7%20PQ%20TLS%201.3-1F88C0?style=flat-square&logo=caddy&logoColor=white" alt="Caddy 2 PQ TLS 1.3" />
    <img src="https://img.shields.io/badge/Arch-ARM64%20%C2%B7%20x64-0078D4?style=flat-square" alt="Arch ARM64 · x64" />
  </p>
</div>

---

Self-host the complete DoorKing Gate Manager stack in minutes using prebuilt multi-arch (`linux/amd64` and `linux/arm64`) container images from GitHub Container Registry, backed by PostgreSQL 18 and a Caddy 2.10+ reverse proxy.

> **Need to build from source or customize frontend build args?** Use [**`rouing/doorking-docker-dev`**](https://github.com/rouing/doorking-docker-dev) if you want to build directly from source submodules or bake custom `VITE_FIREBASE_*` build arguments into `web-ui`.

---

## What's Included

`docker-compose.yml` brings up five services behind a single public origin:

| Service  | Image                                                         | Internal Port         | Purpose                                                                                                             |
| -------- | ------------------------------------------------------------- | --------------------- | ------------------------------------------------------------------------------------------------------------------- |
| `proxy`  | `caddy:2.11.9-alpine` _(digest-pinned)_                       | `80`, `443` (TCP/UDP) | Same-origin HTTPS edge proxy with automatic Let's Encrypt certificates, HTTP/3, and post-quantum TLS 1.3            |
| `api`    | `ghcr.io/rouing/doorking-api:${DOORKING_API_TAG:-latest}`     | `8080`                | Fastify REST API, DKS Cloud sync engine, SSE event stream, and Dahua/Amcrest P2P camera capture (`ffmpeg` included) |
| `web-ui` | `ghcr.io/rouing/doorking-webui:${DOORKING_WEBUI_TAG:-latest}` | `8080`                | React 19 Progressive Web App served by Caddy                                                                        |
| `mcp`    | `ghcr.io/rouing/doorking-mcp:${DOORKING_MCP_TAG:-latest}`     | `8081`                | Stateless Model Context Protocol (MCP) Streamable HTTP Resource Server (`@rouing/doorking-mcp`)                     |
| `db`     | `postgres:18-alpine` _(digest-pinned)_                        | `5432`                | PostgreSQL 18 database (`doorking` user and database) with healthcheck-gated startup                                |
| `cloud`  | `ghcr.io/rouing/doorking-cloud:${DOORKING_CLOUD_TAG:-latest}` | `8090`                | Optional Playwright sidecar (`--profile cloud`) for DK Cloud edits on Series 30 SOAP gates; reachable only by `api` |

All application images are published for both `linux/amd64` (x86_64 servers) and `linux/arm64` (Raspberry Pi 4/5, AWS Graviton, Apple Silicon, Ampere).

---

## Architecture & Same-Origin Routing

Caddy (`Caddyfile`) serves the entire stack under your primary hub hostname (`PUBLIC_HOST`, e.g. `gate.example.com`) and any verified per-gate custom domains (`community.example.org`) so browser sessions, WebAuthn passkeys, OAuth 2.1 flows, and Server-Sent Events work without cross-origin configuration:

- **TLS & Zero-Restart On-Demand Custom Domains**: Caddy 2.10+ automatically provisions Let's Encrypt certificates (`cert_issuer acme`) and enables TLS 1.3 with NIST FIPS 203 post-quantum hybrid key exchange (`X25519MLKEM768`) and HTTP/3 (`443/udp`). Verified per-gate custom domains configured in **System Settings → Custom Domain** acquire HTTPS certificates on first visit via Caddy On-Demand TLS (`https:// { tls { on_demand } }`) gated by `http://api:8080/internal/caddy/ask` (`INTERNAL_HOSTS=api:8080`, never publicly routed).
- **Optional Alexa Smart Home TLS**: Let's Encrypt works for web, mobile, and MCP; if you enable the optional [Amazon Alexa Smart Home Skill](https://github.com/rouing/doorking-alexa), switch the Alexa linking host to a non-Let's-Encrypt CA (such as ZeroSSL) because Amazon disallows Let's Encrypt for Account Linking.
- **Security Headers**: Sets `Strict-Transport-Security`, `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, `Referrer-Policy: same-origin`, and strips the `Server` response header.

| Path Match                                                                                                                                                                                | Upstream      | Notes                                                                                                                                                                                                                                                                                  |
| ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `/internal`, `/internal/*`                                                                                                                                                                | _(blocked)_   | Returns `404` at the edge; internal-only endpoints (such as `/internal/caddy/ask`, `/internal/allowed-hosts`, and `/internal/mcp/verify-token`) are never publicly routed                                                                                                              |
| `/api`, `/api/*`, `/.well-known/assetlinks.json`, `/.well-known/oauth-authorization-server`, `/authorize`, `/token`, `/register`, `/revoke`, `/oauth/*`, `/download`, `/help`, `/privacy` | `api:8080`    | OAuth 2.1 Authorization Server, DCR, and consent UI; `flush_interval -1` and `stream_close_delay 5m` enabled for SSE updates, MJPEG live camera streams, ESP32-P4 Serial Bridge WebSocket upgrades (`/api/bridge/v1`), and bridge OTA binary streams (`/api/bridge/v1/ota/:releaseId`) |
| `/mcp`, `/mcp/*`, `/.well-known/oauth-protected-resource`, `/.well-known/oauth-protected-resource/*`                                                                                      | `mcp:8081`    | Stateless MCP Resource Server with `flush_interval -1` enabled for Streamable HTTP SSE transport and RFC 9728 metadata                                                                                                                                                                 |
| `/*` (all other paths)                                                                                                                                                                    | `web-ui:8080` | React SPA assets (including `/approve` bridge console approval) and service worker                                                                                                                                                                                                     |

---

## Requirements

- Docker Engine 24+ with the Docker Compose v2 plugin (`docker compose`)
- A public DNS `A`/`AAAA` record pointing your hostname (for example `gate.example.com`) to your server (`203.0.113.10`) with ports `80/tcp`, `443/tcp`, and `443/udp` open if using Caddy's built-in Let's Encrypt HTTPS
- A DoorKing DKS Cloud account and your gate's system phone number and 4-digit master code

---

## Quick Start

1. **Clone the repository and create your `.env` file:**

   ```sh
   git clone https://github.com/rouing/doorking-docker.git
   cd doorking-docker
   cp .env.example .env && chmod 600 .env
   ```

2. **Edit `.env`** and set at minimum a strong `POSTGRES_PASSWORD`, your `PUBLIC_HOST` (for example `gate.example.com`), and optionally `PUBLIC_IP` (for apex `A`/`AAAA` custom domain verification):

   ```dotenv
   POSTGRES_PASSWORD=change-me-to-a-long-random-password
   PUBLIC_HOST=gate.example.com
   PUBLIC_IP=203.0.113.10
   TZ=America/Chicago
   ```

3. **Start the stack:**

   ```sh
   docker compose up -d
   ```

4. **Complete first-time setup:**

   Fetch the one-time setup code printed by the `api` container on initial startup:

   ```sh
   docker compose logs api | grep -i setup
   ```

   Open `https://gate.example.com` in your browser, enter the setup code to create the first administrator account, and add your gate under **Gates → Add Gate**.

---

## Configuration Reference (`.env`)

All environment variables from `.env.example`:

| Variable                     | Default in `.env.example`             | Required | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| ---------------------------- | ------------------------------------- | -------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `POSTGRES_PASSWORD`          | `change-me-to-a-long-random-password` | **Yes**  | Password for the PostgreSQL `doorking` role (passed to `api` via discrete `PGHOST`/`PGPORT`/`PGDATABASE`/`PGUSER`/`PGPASSWORD` variables so any special characters work without URL-encoding; `DATABASE_URL` remains supported for external/managed PostgreSQL). `docker-compose.yml` refuses to start if unset.                                                                                                                                                                                                                                             |
| `PUBLIC_HOST`                | `gate.example.com`                    | **Yes**  | Primary public hostname (without `https://`) used for outgoing email links, TLS certificates, WebAuthn RP ID, OIDC SSO callbacks, and MCP OAuth URLs (`MCP_PUBLIC_URL=https://${PUBLIC_HOST}`).                                                                                                                                                                                                                                                                                                                                                              |
| `CUSTOM_DOMAINS_ENABLED`     | `true`                                | No       | Enable per-gate custom domain bindings (`gate_domains`) and **System Settings → Custom Domain** (`true` / `false`).                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| `PUBLIC_IP`                  | _(empty)_                             | No       | Public IPv4/IPv6 address of this host (for example `203.0.113.10`); automatically populates `server.customDomains.aTargets` for single-host apex `A`/`AAAA` custom domain DNS verification.                                                                                                                                                                                                                                                                                                                                                                  |
| `CUSTOM_DOMAIN_CNAME_TARGET` | _(defaults to `PUBLIC_HOST`)_         | No       | Optional override for the expected CNAME target hostname shown in **System Settings → Custom Domain** and checked during DNS verification (defaults to `PUBLIC_HOST`).                                                                                                                                                                                                                                                                                                                                                                                       |
| `CUSTOM_DOMAIN_A_TARGETS`    | _(defaults to `PUBLIC_IP`)_           | No       | Optional comma-separated IPv4/IPv6 addresses allowed for apex/A/AAAA custom domain DNS verification on multi-IP or load-balanced deployments (for example `203.0.113.10,2001:db8::10`; overrides `PUBLIC_IP` when set).                                                                                                                                                                                                                                                                                                                                      |
| `CUSTOM_DOMAIN_REQUIRE_TXT`  | `true`                                | No       | Require `_doorking-verify.<domain>` DNS TXT ownership verification (`doorking-verify=<token>`) before promoting a custom domain to `verified`. Set `true` for multi-tenant anti-hijack protection; `false` is only appropriate for single-operator / single-tenant deployments.                                                                                                                                                                                                                                                                              |
| `CADDY_SITE`                 | _(defaults to `PUBLIC_HOST`)_         | No       | Optional override for the site address block in `Caddyfile` (defaults to `${PUBLIC_HOST}`). Verified per-gate custom domains are served automatically by the `https://` On-Demand TLS block without editing `CADDY_SITE` or restarting Caddy. Set to `:80` (and remove the `https://` block) if terminating TLS on an upstream reverse proxy.                                                                                                                                                                                                                |
| `MCP_PUBLIC_URL`             | `https://${PUBLIC_HOST}`              | No       | Explicit external HTTPS URL advertised by the `mcp` service in RFC 9728 `/.well-known/oauth-protected-resource` and `/.well-known/oauth-protected-resource/mcp` metadata.                                                                                                                                                                                                                                                                                                                                                                                    |
| `MCP_TRUST_PROXY`            | `true` _(commented out)_              | No       | Defaults to `true` so MCP rate limiting uses the client IP reported by the bundled Caddy proxy. This is per client only when clients connect directly to Caddy; behind another reverse proxy, clients share that proxy's IP and rate limit. Set `false` only if exposing the `mcp` container directly without a reverse proxy.                                                                                                                                                                                                                               |
| `EDGE_BIND_IP`               | `0.0.0.0`                             | No       | Host IP address on which Caddy binds its published ports (for example `127.0.0.1` when behind a host-level proxy).                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| `EDGE_HTTP_PORT`             | `80`                                  | No       | Host TCP port mapped to container port `80`.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| `EDGE_HTTPS_PORT`            | `443`                                 | No       | Host TCP and UDP port mapped to container port `443`.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| `TZ`                         | `America/Chicago`                     | No       | IANA timezone passed to `db`, `api`, `mcp`, and `proxy` for scheduled transfers, hold-open schedules, holidays, and camera timestamps.                                                                                                                                                                                                                                                                                                                                                                                                                       |
| `DKS_SEND_OLD_STAMP`         | _(empty; commented out)_              | No       | DKS Cloud send stamps in the `api` service. On by default: a DKS Cloud send carries the board's last send stamp and writes a new one, so other DoorKing software can tell the board was changed. Set `false` to send no stamps (the old behaviour), then run `docker compose up -d api`. Empty or unset means on.                                                                                                                                                                                                                                            |
| `DKS_ENABLE_1812_WRITES`     | `false` _(commented out)_             | No       | Lets the `api` service send changes to DoorKing 1812 boards (`true` / `false`). Leave `false` until you have verified sending on your own 1812 hardware. While `false`, sending to a 1812 gate (manual send or scheduled send) is refused and the clients disable **Send**, but you can still edit and save the working copy. Applies to gates with the `series1812` system family only; Series 30 and Series 4E gates are unaffected. Run `docker compose up -d api` after changing it.                                                                     |
| `BRIDGE_ENABLED`             | `false` _(commented out)_             | No       | Set `true` to enable **Gate-Owned Serial Bridges** (`connType: "serial_bridge"`): accepts outbound ESP32-P4 WebSocket connections at `wss://${PUBLIC_HOST}/api/bridge/v1`, enables **System Settings → Bridge devices** (`/api/gates/:phone/bridges`), Protocomm Security 2 one-time local sign-in grants and offline break-glass user reveal, `/approve` USB-C console device-code sign-in approval, and one-click GitHub Releases bridge firmware OTA pull (`GET /api/bridge/ota-releases/github-latest` & `POST /api/bridge/ota-releases/github-import`). |
| `BRIDGE_OTA_GITHUB_TOKEN`    | _(empty; commented out)_              | No       | Optional GitHub token (fine-grained PAT with `Contents: Read-only`) for higher rate limits when checking or pulling bridge firmware from GitHub Releases.                                                                                                                                                                                                                                                                                                                                                                                                    |
| `ALEXA_CLIENT_ID`            | _(empty; commented out)_              | No       | Optional OAuth client ID for the [Amazon Alexa Smart Home Skill](https://github.com/rouing/doorking-alexa). Disabled (`404 ALEXA_DISABLED`) unless configured here or in a mounted `config.json` (empty env vars do not override `config.json`; clear both and recreate `api` to disable). Enabling Alexa Account Linking requires a non-Let's-Encrypt TLS CA (for example ZeroSSL) in Caddy.                                                                                                                                                                |
| `ALEXA_CLIENT_SECRET`        | _(empty; commented out)_              | No       | Optional OAuth client secret for Amazon Alexa Account Linking. Disabled unless configured here or in a mounted `config.json` (empty env vars do not override `config.json`).                                                                                                                                                                                                                                                                                                                                                                                 |
| `ALEXA_REDIRECT_URIS`        | _(empty; commented out)_              | No       | Optional comma-separated allowlist of Amazon Alexa Account Linking redirect URIs.                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| `ALEXA_LWA_CLIENT_ID`        | _(empty; commented out)_              | No       | Optional Login with Amazon (LWA) client ID for proactive Alexa event reporting.                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| `ALEXA_LWA_CLIENT_SECRET`    | _(empty; commented out)_              | No       | Optional Login with Amazon (LWA) client secret for proactive Alexa event reporting.                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| `DOORKING_ALLOW_WRITES`      | `false`                               | No       | Enables database write tools in the `mcp` server (`true` / `false`).                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| `DOORKING_ALLOW_PHYSICAL`    | `false`                               | No       | Enables physical gate transfer and relay control tools in the `mcp` server (`true` / `false`).                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| `DOORKING_API_TAG`           | `latest`                              | No       | Image tag for `ghcr.io/rouing/doorking-api`.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| `DOORKING_WEBUI_TAG`         | `latest`                              | No       | Image tag for `ghcr.io/rouing/doorking-webui`.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| `DOORKING_MCP_TAG`           | `latest`                              | No       | Image tag for `ghcr.io/rouing/doorking-mcp`.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |

---

## Optional Customization

### Mounting `config.json` (Platform SMTP, FCM Push, Android App Links)

Most per-gate settings—including **Custom Domains**, **Community Branding**, **Outbound Email** (Platform SMTP fallback or per-gate Bring-Your-Own SMTP with AES-256-GCM encrypted credentials under **System Settings → Outbound Email**), and **OpenID Connect Single Sign-On**—are configured directly in the web UI under **System Settings**.

To provide a host-level `config.json` inside the `api` container (for example to configure the default Platform SMTP transport, Firebase Cloud Messaging via `push.fcmServiceAccountPath`, Web Push VAPID keys, or a self-hosted Android APK path via `android.apkPath`) without editing `docker-compose.yml`, create a `docker-compose.override.yml`:

```yaml
services:
  api:
    environment:
      DOORKING_CONFIG: /data/config.json
    volumes:
      - ./config.json:/data/config.json:ro
```

Lock permissions on the file before starting:

```sh
chmod 600 config.json
docker compose up -d
```

See the [`doorking-api` bare-metal & configuration guide](https://github.com/rouing/doorking-api/blob/main/docs7/install/bare-metal.mdx) for the full `config.json` schema and environment variable reference.

### Running Behind an External TLS Reverse Proxy

If you already terminate HTTPS on Cloudflare Tunnel, Tailscale Serve, Traefik, nginx, or HAProxy:

1. In `.env`, disable Caddy's automatic HTTPS listener and bind HTTP to localhost (or your internal interface):

   ```dotenv
   PUBLIC_HOST=gate.example.com
   CADDY_SITE=:80
   EDGE_BIND_IP=127.0.0.1
   EDGE_HTTP_PORT=8088
   ```

2. Point your external reverse proxy at `http://127.0.0.1:8088` and ensure it forwards `Host`, `X-Forwarded-For`, and `X-Forwarded-Proto: https` headers, with response buffering disabled on `/api/*` and `/mcp*` for SSE streaming and WebSocket `Upgrade` / `Connection` headers passed through on `/api/bridge/v1` (with no `3xx` redirects) when `BRIDGE_ENABLED=true`.

### Persistent Volumes

Docker Compose creates four named volumes so data survives container upgrades. The `mcp` service is stateless and has no `mcp-data` volume; OAuth 2.1 clients, grants (`oauth_grants.grant_data`), and tokens (`dkm_` / `dkr_`) live in PostgreSQL inside `pgdata`.

| Volume          | Mounted At               | Contents                                                                                                         |
| --------------- | ------------------------ | ---------------------------------------------------------------------------------------------------------------- |
| `pgdata`        | `db:/var/lib/postgresql` | PostgreSQL 18 database cluster (including OAuth 2.1 clients, grants, and tokens)                                 |
| `doorking-data` | `api:/data`              | Captured camera snapshots/clips, imported/uploaded Serial Bridge OTA firmware binaries, and API persistent state |
| `caddy-data`    | `proxy:/data`            | ACME TLS certificates and private keys                                                                           |
| `caddy-config`  | `proxy:/config`          | Caddy runtime state                                                                                              |

---

## Day-2 Operations

### Upgrading to the Latest Release

Pull the newest images from GitHub Container Registry and recreate updated containers:

```sh
docker compose pull
docker compose up -d
```

Note that `api` and `cloud` both set `stop_grace_period: 330s` so an in-progress gate transfer can finish cleanly before the container stops.

### Optional DK Cloud Sidecar (`--profile cloud`)

`doorking-cloud` is an optional Playwright sidecar for sending edits to opted-in Series 30 SOAP gates using the gate's existing DKS login. Pulls and live relays stay on SOAP. It is off by default and sits on the internal `cloud-internal` network, reachable only by `api`.

Real cloud sends are not yet usable and are refused (`CLOUD_APB_LABELS_UNVERIFIED`) until portal labels are verified against a live portal.

To start the sidecar alongside the stack:

1. Generate a 64-character hex token with `openssl rand -hex 32`.
2. Set `CLOUD_SIDECAR_URL=http://cloud:8090` and `CLOUD_SIDECAR_TOKEN=<token>` in `.env`.
3. Optionally tune `CLOUD_MAX_SESSIONS` (default `8`), `CLOUD_SESSION_IDLE_MS` (default `600000`), `CLOUD_GRID_READ_TIMEOUT_MS` (default `180000`), `CLOUD_APPLY_STEP_TIMEOUT_MS` (default `60000`), `CLOUD_CARD_NOTES_OWNER_TIMEOUT_MS` (default `30000`), `CLOUD_TRIGGER_TIMEOUT_MS` (default `60000`), or pin `DOORKING_CLOUD_TAG`.
4. Run `docker compose --profile cloud up -d`.

> **MCP OAuth 2.1 upgrade note:** Deployments upgrading from an earlier `doorking-mcp` v1 setup (which stored registered clients in a local `mcp-data` volume) require remote MCP clients to re-authorize once. OAuth 2.1 clients, grants, and tokens are now stored in PostgreSQL (`pgdata`), and any leftover `mcp-data` volume is unused and can be deleted once you confirm the new stack works.

### Pinning Specific Versions

To lock a production deployment to specific image tags instead of `latest`, set the tag variables in `.env`:

```dotenv
DOORKING_API_TAG=v1.4.0
DOORKING_WEBUI_TAG=v1.4.0
DOORKING_MCP_TAG=v1.4.0
```

Then run `docker compose pull && docker compose up -d`.

### Inspecting Logs & Service Health

```sh
# Check container status and healthchecks
docker compose ps

# Follow logs across all services (or specify `api`, `mcp`, `web-ui`, `proxy`, `db`)
docker compose logs -f api
```

### Backing Up & Restoring PostgreSQL

Create a compressed database dump from the running `db` container:

```sh
docker compose exec -T db pg_dump -U doorking -d doorking -Fc > doorking-$(date +%F).dump
```

Restore a custom-format dump into the `db` container:

```sh
docker compose exec -T db pg_restore -U doorking -d doorking --clean --if-exists < doorking-2026-12-03.dump
```

---

## Contributing

Issues and pull requests are welcome:

1. Fork this repository and create a feature branch.
2. Run the local checks matching `.github/workflows/ci.yml`:

   ```sh
   yq eval . docker-compose.yml > /dev/null
   docker compose --env-file .env.example config --quiet
   docker run --rm \
     -v "$PWD/Caddyfile:/etc/caddy/Caddyfile:ro" \
     caddy:2.11.9-alpine \
     caddy validate --config /etc/caddy/Caddyfile --adapter caddyfile
   npx --yes prettier@3.10.3 --check README.md docker-compose.yml
   ```

   If you edit `.github/workflows/`, also run `actionlint`.

3. Verify that `.env.example`, `docker-compose.yml`, `Caddyfile`, and `README.md` stay synchronized and contain no private hostnames, IP addresses, or secrets.

To skip formatting-only commits in `git blame`:

```sh
git config blame.ignoreRevsFile .git-blame-ignore-revs
```

---

## Related Repositories

| Repository                                                                      | Description                                                                                                                                       |
| ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| [`rouing/doorking-api`](https://github.com/rouing/doorking-api)                 | Headless Fastify REST API, PostgreSQL 18 store, DKS Cloud SOAP & direct transports, Series 30 / 4E / 1812 binary codecs, and OpenAPI docs         |
| [`rouing/doorking-webui`](https://github.com/rouing/doorking-webui)             | React 19 + Material 3 (`floor/material`) + Vite 8 PWA with Web Serial (`local_serial`) and live bridge provisioning                               |
| [`rouing/doorking-mcp`](https://github.com/rouing/doorking-mcp)                 | REST-backed MCP server (`@rouing/doorking-mcp`) with stdio & Streamable HTTP, OAuth 2.1, and per-relay scopes                                     |
| [`rouing/doorking-protocol`](https://github.com/rouing/doorking-protocol)       | Shared browser-safe TypeScript package (`@rouing/doorking-protocol`) for Series 30/4E & 1812 byte streams, bridge-host helpers, and API contracts |
| [`rouing/doorking-android`](https://github.com/rouing/doorking-android)         | Native Kotlin + Jetpack Compose Material 3 app for Android, Wear OS widgets, Android Auto, and AppFunctions                                       |
| [`rouing/doorking-win`](https://github.com/rouing/doorking-win)                 | Native Windows 11 WinUI 3 + Windows App SDK + .NET 10 desktop client (ARM64 & x64)                                                                |
| [`rouing/doorking-lora-bridge`](https://github.com/rouing/doorking-lora-bridge) | ESP32-P4 Rev 3.x RS-232/LoRa USB-to-WSS bridge firmware (ESP-IDF v6.1.1; `p4-eth`, `p4-wifi6`, `p4-nano`)                                         |
| **[`rouing/doorking-docker`](https://github.com/rouing/doorking-docker)**       | Public Docker Compose + Caddy On-Demand TLS deployment consuming multi-arch GHCR images                                                           |

---

## Disclaimer

DoorKing Gate Manager is an independent open-source project and is not affiliated with, endorsed by, or sponsored by DoorKing, Inc. (DKS). DoorKing® and DKS® are registered trademarks of DoorKing, Inc.

---

## License

Licensed under the [MIT License](LICENSE).

_Last reviewed: 2026-12-29_
