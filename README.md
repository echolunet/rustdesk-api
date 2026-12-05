# RustDesk API Server

[![CI](https://github.com/echolunet/rustdesk-api/actions/workflows/ci.yml/badge.svg)](https://github.com/echolunet/rustdesk-api/actions/workflows/ci.yml)
![Go](https://img.shields.io/badge/Go-1.24-00ADD8?logo=go&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)
![RustDesk](https://img.shields.io/badge/RustDesk-Official%20Server-2563EB)

**English** | [简体中文](README_CN.md)

A lightweight, self-hosted RustDesk API server and embedded Web Admin Console built with **Go (Gin + GORM)**, cleanly decoupled from the official `rustdesk/rustdesk-server:latest` (`hbbs` + `hbbr`) with 2FA/email verification, centralized client default policy push (FPS/quality/permissions), SSO/LDAP, and zero-hassle upgrades.

![RustDesk API Web Admin Console (Sanitized Preview)](docs/images/admin-dashboard.png)

---

## Table of Contents

- [Architecture Overview](#architecture-overview)
- [Key Features](#key-features)
- [Quick Deployment](#quick-deployment)
- [Docker Compose Deep Dive](#docker-compose-deep-dive)
- [Client Configuration & QR Import](#client-configuration--qr-import)
- [Client Default Strategy Push (FPS / Quality / Permissions)](#client-default-strategy-push-fps--quality--permissions)
- [Security Configuration (2FA / Email Login Verification)](#security-configuration-2fa--email-login-verification)
- [Updating Official Server & API](#updating-official-server--api)
- [Switching to an External Database (MySQL / PostgreSQL)](#switching-to-an-external-database-mysql--postgresql)
- [HTTPS / WSS & Web Client Hosting](#https--wss--web-client-hosting)
- [Troubleshooting & Testing](#troubleshooting--testing)

---

## Architecture Overview

```text
  RustDesk Desktop / Mobile / Web Clients
          │                       │
          │ HTTP REST / WebAdmin  │ TCP/UDP 21115-21117 & WS 21118-21119
          ▼                       ▼
┌─────────────────────┐   ┌─────────────────────────────────┐
│  rustdesk-api (Go)  │   │  Official rustdesk-server       │
│  - /api/* Client API│   │  - hbbs (ID / Signal / WS 21118)│
│  - /_admin/ Console │   │  - hbbr (Relay / WS 21119)      │
│  - /webclient/ Host │   └────────────────┬────────────────┘
│  - /ws/id & /ws/relay│                   │ Persistent ./data/server
└─────────┬───────────┘                    │ (Auto-generates id_ed25519.pub)
          │ Read-only public key mount     │
          └────────────────────────────────┘
```

---

## Key Features

- **One-Click Docker Deployment & Multi-Arch Pre-built Images**
  - GitHub Actions automatically builds `linux/amd64` and `linux/arm64` images and publishes them to `ghcr.io/echolunet/rustdesk-api:latest`. The default `docker-compose.yml` starts directly without a local Go toolchain or cloning the repo.
  - Includes an interactive installer script `scripts/install.sh` that auto-detects the server's public IP, lets you pick a default FPS (`30 / 60 / 120 FPS`), generates `.env`, and prints the admin URL, initial password, and official public key.
- **Decoupled Official Server & Hassle-Free Upgrades**
  - `hbbs` and `hbbr` run directly on the official `rustdesk/rustdesk-server:latest` image with `-k _` strict public key enforcement enabled by default; keys persist in `./data/server`.
  - Supports manual updates via `./scripts/update.sh` or scheduled automatic tracking via the Watchtower profile without losing keys or data.
  - Built-in **Official Release Center** in the Web Admin Console showing the latest `rustdesk/rustdesk` client and `rustdesk/rustdesk-server` releases and download links.
- **Centralized Client Default Strategy Push (FPS / Quality / Permissions)**
  - Configure default frame rate (`5–120 FPS`), image quality, preferred codec (VP9 / VP8 / H.264 / H.265 / AV1), hardware codec, and session permission toggles via `.env` (e.g., `CLIENT_DEFAULT_FPS=60`) or live in **Settings → Client Strategy**, pushed incrementally to online clients via `/api/heartbeat`.
- **Full RustDesk Client Protocol Compatibility**
  - **Auth & Sessions**: `/api/login`, `/api/logout`, `/api/currentUser` (persistent JWT sessions + short-lived in-memory cache with instant revocation).
  - **Address Books & Tags**: Full Legacy v1 (`/api/ab`, `/api/ab/get`) and Modern v2 personal/shared address books (`/api/ab/personal`, `/api/ab/shared/profiles`, `/api/ab/peers`, `/api/ab/tags/:guid`, `/api/ab/peer/*`, `/api/ab/tag/*`, `/api/ab/settings`) with two-way sync.
  - **Devices & Access Isolation**: `/api/heartbeat`, `/api/sysinfo` (built-in `peer_id + uuid` ownership check rejecting cross-UUID spoofing), `/api/peers`, `/api/devices`, `/api/users`, `/api/device-group/accessible`.
  - **Audit Ingestion**: `/api/audit/conn`, `/api/audit/file`, `/api/audit/alarm`.
- **TOTP 2FA & SMTP Email Login Verification**
  - **TOTP Authenticator**: Works with Google Authenticator, Microsoft Authenticator, and 1Password via QR binding, with 6 single-use recovery codes.
  - **SMTP Email OTP**: Supports `STARTTLS` / `SSL` / unencrypted SMTP with built-in test email sending; supports **Off / New Device Only (with automatic trusted device tracking) / Every Login** policies plus per-user enforcement.
- **Offline Embedded Web Admin Console (`/_admin/`) & SSO / LDAP**
  - Zero external CDN dependencies (pure native HTML/CSS/JS pre-compressed and embedded into a single Go binary, with ETag/Gzip negotiation, light/dark themes, and responsive mobile drawer layout).
  - Supports generic **OIDC**, **GitHub**, **Google**, and **LDAP / Active Directory** (with live connection testing).
  - Built-in `/ws/id` → `hbbs:21118` and `/ws/relay` → `hbbr:21119` WebSocket proxies, production-ready `nginx/rustdesk.conf` HTTPS/WSS template, and an official Flutter Web Client sync script.

---

## Quick Deployment

### Method 1: One-Command Install (Recommended)

Run on any Linux VPS with Docker and Docker Compose v2 installed:

```bash
curl -fsSL https://raw.githubusercontent.com/echolunet/rustdesk-api/main/scripts/install.sh | bash
```

The script automatically detects your public IP, prompts for the default remote frame rate (`60 FPS` / `120 FPS` / `30 FPS` / custom), pulls the official `hbbs`/`hbbr` and pre-built API images, starts the full stack, and outputs the console URL, initial admin password, and official Public Key. If GHCR is unreachable or the image is not yet available, it automatically falls back to building locally from source when `git` is present.

> Non-interactive automated deployment is also supported:
> ```bash
> SERVER_HOST=your.domain.com DEFAULT_FPS=120 NON_INTERACTIVE=1 \
>   curl -fsSL https://raw.githubusercontent.com/echolunet/rustdesk-api/main/scripts/install.sh | bash
> ```

### Method 2: Docker Compose with Pre-built Image

No need to clone the repository or compile Go code—just download the Compose file and environment template:

```bash
mkdir -p rustdesk-api && cd rustdesk-api
curl -fsSLO https://raw.githubusercontent.com/echolunet/rustdesk-api/main/docker-compose.yml
curl -fsSL https://raw.githubusercontent.com/echolunet/rustdesk-api/main/.env.example -o .env
```

Edit `.env` to set your public address and default FPS (adjust other `CLIENT_*` options as needed):

```env
RUSTDESK_ID_SERVER=your.domain.com:21116
RUSTDESK_RELAY_SERVER=your.domain.com:21117
RUSTDESK_API_SERVER=http://your.domain.com:21114
CLIENT_DEFAULT_FPS=60
```

Pull and start:

```bash
docker compose pull && docker compose up -d
```

> **Tip**: After the first push triggers the `Docker Publish` workflow on your fork/repo, set the `rustdesk-api` package visibility to **Public** under GitHub **Packages** so any server can run `docker compose pull` without logging in.

### Method 3: Build Locally from Source

To modify the Go source or build locally, clone the repository and layer [docker-compose.build.yml](docker-compose.build.yml):

```bash
git clone https://github.com/echolunet/rustdesk-api.git
cd rustdesk-api
cp .env.example .env
# Edit .env with your public host and defaults
chmod +x scripts/*.sh
docker compose -f docker-compose.yml -f docker-compose.build.yml up -d --build
```

### Retrieve Initial Admin Password & Official Public Key

```bash
# View the auto-generated initial admin account and random password
docker logs rustdesk-api

# View the official hbbs Ed25519 public key (also visible and copyable on the admin Overview page)
cat ./data/server/id_ed25519.pub
```

Open `http://<YOUR_SERVER_IP>:21114` in your browser (automatically redirects to `/_admin/`), sign in, and change the initial password promptly.

---

## Docker Compose Deep Dive

[docker-compose.yml](docker-compose.yml) uses a dedicated bridge network `rustdesk-net`, unified `json-file` log rotation (`10m` max size, `3` rotated files), and opt-in Compose profiles.

### 1. Services & Profiles

| Service | Container Name | Image Source | Activation | Role & Notes |
| :--- | :--- | :--- | :--- | :--- |
| `hbbs` | `rustdesk-hbbs` | `${RUSTDESK_SERVER_IMAGE:-rustdesk/rustdesk-server:latest}` | Default | Official RustDesk ID & signaling server with `-k _` key enforcement and `watchtower.enable=true` |
| `hbbr` | `rustdesk-hbbr` | `${RUSTDESK_SERVER_IMAGE:-rustdesk/rustdesk-server:latest}` | Default | Official RustDesk relay server with `watchtower.enable=true` |
| `rustdesk-api` | `rustdesk-api` | `${API_IMAGE:-ghcr.io/echolunet/rustdesk-api:latest}` | Default | Custom API backend, `/_admin/` console, `/webclient/` host, and `/ws/*` proxy with `/health` check (`watchtower.enable=false`) |
| `nginx` | `rustdesk-nginx` | `nginx:alpine` | `--profile nginx` | HTTPS/WSS reverse proxy (TLS termination, `80 -> 443` redirect, `/ws/id` and `/ws/relay` forwarding) |
| `watchtower` | `rustdesk-watchtower` | `containrrr/watchtower:latest` | `--profile auto-update` | Periodically checks and updates official `hbbs` and `hbbr` every `WATCHTOWER_INTERVAL` seconds |

### 2. Ports & Firewall Matrix

| Port | Protocol | Service | Purpose |
| :--- | :--- | :--- | :--- |
| `21114` | TCP | `rustdesk-api` | Client REST API, `/_admin/` console, `/webclient/` (configurable via `API_PORT` in `.env`) |
| `21115` | TCP | `hbbs` | Official NAT type test |
| `21116` | TCP & UDP | `hbbs` | ID registration, UDP heartbeat, and TCP hole-punching (**both TCP and UDP must be open**) |
| `21117` | TCP | `hbbr` | Relay traffic forwarding |
| `21118` | TCP | `hbbs` | `hbbs` WebSocket signaling (can stay internal-only behind Nginx HTTPS) |
| `21119` | TCP | `hbbr` | `hbbr` WebSocket relay (can stay internal-only behind Nginx HTTPS) |
| `80` / `443` | TCP | `nginx` | Required only when `--profile nginx` is enabled for HTTPS / WSS |

### 3. Persistent Volumes & Mounts

| Host Path | Container Mount Path | Permissions | Purpose |
| :--- | :--- | :--- | :--- |
| `./data/server` | `/root` (`hbbs`/`hbbr`) / `/data/server` (API) | RW (server) / RO (API) | Persists `id_ed25519` / `id_ed25519.pub` key pair and `hbbs` state; API mounts `:ro` to read the public key |
| `./data/api` | `/app/data` | RW | Persists SQLite database (`rustdesk-api.db` + WAL files) and auto-generated `.jwt_secret` |
| `./data/webclient` | `/app/webclient` | RW | Holds static files for the official Flutter Web Client synced via `scripts/sync-webclient.sh` |
| `./nginx/rustdesk.conf` | `/etc/nginx/conf.d/default.conf` | RO | Reverse proxy config template for the `nginx` profile |
| `./nginx/ssl` | `/etc/nginx/ssl` | RO | `fullchain.pem` and `privkey.pem` SSL certificates for the `nginx` profile |

### 4. Key Environment Variables (`.env`)

- **Images & Endpoints**: `API_IMAGE`, `RUSTDESK_SERVER_IMAGE`, `HBBS_EXTRA_ARGS`, `HBBR_EXTRA_ARGS`, `RUSTDESK_ID_SERVER`, `RUSTDESK_RELAY_SERVER`, `RUSTDESK_API_SERVER`, `API_PORT`, `TZ`
- **Database & Session Security**: `DB_TYPE` (`sqlite` / `mysql` / `postgres`), `DB_DSN`, `JWT_SECRET`, `JWT_EXPIRE_HOURS`, `ADMIN_INIT_USER`, `ADMIN_INIT_PASSWORD`
- **Device Isolation & Address Book Limits**: `ALLOW_ALL_DEVICES_FOR_USERS`, `MAX_PEER_ONE_AB`
- **Client Default Strategy (seeded on first boot, editable live in console)**: `CLIENT_STRATEGY_ENABLED`, `CLIENT_DEFAULT_IMAGE_QUALITY`, `CLIENT_DEFAULT_FPS`, `CLIENT_DEFAULT_QUALITY`, `CLIENT_DEFAULT_CODEC`, `CLIENT_ENABLE_*`, `CLIENT_DIRECT_SERVER`, `CLIENT_VERIFICATION_METHOD`, `CLIENT_APPROVE_MODE`
- **Auto-Update**: `WATCHTOWER_INTERVAL`

### 5. Compose Profiles & Common Operations

```bash
# Start core services only (hbbs + hbbr + rustdesk-api)
docker compose up -d

# Enable built-in Nginx HTTPS reverse proxy (place certs in ./nginx/ssl first)
docker compose --profile nginx up -d

# Enable Watchtower automatic updates for official hbbs/hbbr (combinable with nginx)
docker compose --profile nginx --profile auto-update up -d

# Build and start using local source override
docker compose -f docker-compose.yml -f docker-compose.build.yml up -d --build

# Check container status, health, and live logs
docker compose ps
docker compose logs -f rustdesk-api hbbs hbbr
```

---

## Client Configuration & QR Import

Sign in to the Web Admin Console **Overview** page to configure RustDesk clients in three ways:

1. **Mobile QR Scan**: Open RustDesk App → **Network Settings** → tap the QR icon in the top-right corner and scan the QR code shown in the console.
2. **Desktop One-Click Import**: Copy the one-click import string from the console, or deploy silently via CLI:
   ```bash
   rustdesk --config "<import-config-string>"
   ```
3. **Manual Entry**: Copy the ID Server, Relay Server, API Server, and Public Key from the console into the client's **Network Settings**.

---

## Client Default Strategy Push (FPS / Quality / Permissions)

On first startup, the server seeds the default client strategy from `.env` into the database. You can update it anytime in **Settings → Client Strategy**; saving automatically increments the strategy timestamp, and online clients pull the new policy on their next `/api/heartbeat` (typically within 15 seconds):

| Environment Variable | Default | Description |
| :--- | :--- | :--- |
| `CLIENT_STRATEGY_ENABLED` | `true` | Enable pushing default strategy in heartbeat responses |
| `CLIENT_DEFAULT_IMAGE_QUALITY` | `custom` | Default image quality preset (must be `custom` for custom FPS to apply) |
| `CLIENT_DEFAULT_FPS` | `60` | Default FPS cap (range `5–120`) |
| `CLIENT_DEFAULT_QUALITY` | `75` | Custom image quality percentage (range `10–100`) |
| `CLIENT_DEFAULT_CODEC` | `auto` | Preferred video codec (`auto` / `vp9` / `vp8` / `h264` / `h265` / `av1`) |
| `CLIENT_ENABLE_HWCODEC` / `AUDIO` / `CLIPBOARD` / `FILE_TRANSFER` / `KEYBOARD` / `TUNNEL` / `REMOTE_RESTART` / `RECORD_SESSION` | See `.env.example` | Default toggles for hardware codec, audio, clipboard, file transfer, and session permissions |
| `CLIENT_DIRECT_SERVER` | `false` | Whether to enable direct IP server connections by default |

---

## Security Configuration (2FA / Email Login Verification)

1. **Enable TOTP 2FA**: Open **Security** in the sidebar → click **Enable 2FA** → scan the QR code with your authenticator app, enter the 6-digit code, and safely store the 6 single-use recovery codes.
2. **Enable SMTP Email Verification**: On the same page, configure your SMTP server (`STARTTLS` / `SSL` / unencrypted), send a test email to verify delivery, then choose a global policy (**Off** / **New Device Only** / **Every Login**) or enable per-user **Require Email Verification** under **Users**.
3. **Admin Emergency Reset**: If a user loses their authenticator device, an administrator can click **Reset 2FA** next to that user under **Users**.

---

## Updating Official Server & API

### Update Architecture & Data Safety

- **Fully Decoupled, Independent Upgrades**: `rustdesk-api` (users, devices, address books, 2FA, policies, Web Admin Console) and the official `rustdesk-server` (`hbbs` + `hbbr`) are completely decoupled—you can upgrade **only the official server**, **only the API**, or **both together**.
- **Persistent Isolation (Zero Data Loss, Same Public Key)**:
  - `./data/server` (or the `hbbs`/`hbbr` working directory in non-Docker setups) stores `id_ed25519` / `id_ed25519.pub` and `db_v2.sqlite3`. Keeping this directory means clients **never need to re-import the public key** after upgrades.
  - `./data/api` (`DATA_DIR`) stores `rustdesk-api.db` (or external MySQL/PostgreSQL) and `.jwt_secret`. Newer `rustdesk-api` releases run backward-compatible GORM `AutoMigrate` on boot, preserving all accounts, devices, address books, 2FA bindings, strategies, and active sessions.
- **Automatic Frontend Cache Busting**: The Web Admin Console (`/_admin/`) is embedded inside the `rustdesk-api` binary with automatic `?v=<hash>` asset fingerprinting—just refresh your browser after upgrading the API.
- **Directory Note**: If `scripts/install.sh` fell back to a local source build, the active deployment directory is `/opt/rustdesk-api/src` (pre-built image mode uses `/opt/rustdesk-api`). Always `cd` into the directory containing your `.env` and `./data/` before updating.

### 1. Pre-built Docker Image Mode (GHCR)

#### Using the Built-in Update Scripts

```bash
# Linux / macOS
./scripts/update.sh            # Pull and update official rustdesk/rustdesk-server (hbbs & hbbr) only
./scripts/update.sh --pull-api # Pull latest pre-built rustdesk-api + update official hbbs & hbbr
./scripts/update.sh --all      # Run git pull --ff-only (in git repos), then pull latest API & official server images
```

```powershell
# Windows PowerShell
.\scripts\update.ps1           # Update official hbbs & hbbr only
.\scripts\update.ps1 -PullApi  # Pull latest pre-built rustdesk-api and update official server
```

#### Plain `docker compose` Commands (No Scripts Needed)

```bash
cd /opt/rustdesk-api   # Directory containing docker-compose.yml and .env

# Update official RustDesk Server (hbbs & hbbr) only
docker compose pull hbbs hbbr
docker compose up -d --no-deps hbbs hbbr

# Update rustdesk-api only
docker compose pull rustdesk-api
docker compose up -d --no-deps rustdesk-api

# Update everything and prune dangling images
docker compose pull
docker compose up -d --remove-orphans
docker image prune -f
```

> If the built-in Nginx proxy is enabled, replace `docker compose up -d` with `docker compose --profile nginx up -d`. If `API_IMAGE` or `RUSTDESK_SERVER_IMAGE` is overridden with a custom registry in `.env`, pulls automatically use that registry.

### 2. Local Source Build Mode (`docker-compose.build.yml`)

For deployments cloned via `git clone` or auto-fallback builds in `/opt/rustdesk-api/src`:

#### Using the Built-in Scripts

```bash
# Linux / macOS: git pull + rebuild rustdesk-api + pull latest official hbbs & hbbr
./scripts/update.sh --git-pull --rebuild-api
```

```powershell
# Windows PowerShell
git pull --ff-only
.\scripts\update.ps1 -RebuildApi
```

#### Plain `git` + `docker compose` Commands

```bash
cd /opt/rustdesk-api/src   # Or your cloned repository path

# Update code and rebuild rustdesk-api only
git pull --ff-only origin main
docker compose -f docker-compose.yml -f docker-compose.build.yml build --pull rustdesk-api
docker compose -f docker-compose.yml -f docker-compose.build.yml up -d --no-deps rustdesk-api

# Update official hbbs/hbbr and rebuild rustdesk-api together
git pull --ff-only origin main
docker compose -f docker-compose.yml -f docker-compose.build.yml pull hbbs hbbr
docker compose -f docker-compose.yml -f docker-compose.build.yml up -d --build --remove-orphans
docker image prune -f
```

### 3. Automatic Scheduled Updates for Official `hbbs` & `hbbr` (Watchtower)

```bash
docker compose --profile auto-update up -d
```

Container labels enforce strict scope: only official `hbbs`/`hbbr` containers labeled `com.centurylinklabs.watchtower.enable=true` are checked every `WATCHTOWER_INTERVAL` seconds (default `86400`s / 24h), while `rustdesk-api` defaults to `false` to prevent unattended API changes.

### 4. Native / Non-Docker Deployments (Host Binary / `systemd` / `pm2`)

#### Updating `rustdesk-api` (Rebuild Go Binary)

Workflow: `git pull` → compile static single binary (embedding the latest Web Admin Console) → back up old binary → stop service and replace binary → start service (existing DB and `.jwt_secret` under `DATA_DIR` are preserved and auto-migrated).

```bash
cd /opt/rustdesk-api-src   # Your Go source directory (requires Go 1.24+)
git pull --ff-only origin main

# Compile static single binary
CGO_ENABLED=0 go build -trimpath -ldflags="-s -w" -o rustdesk-api.new ./cmd/server

# Stop service, back up old binary, replace, and restart (systemd example)
sudo systemctl stop rustdesk-api
[ -f /usr/local/bin/rustdesk-api ] && sudo cp /usr/local/bin/rustdesk-api /usr/local/bin/rustdesk-api.bak
sudo mv rustdesk-api.new /usr/local/bin/rustdesk-api
sudo chmod +x /usr/local/bin/rustdesk-api
sudo systemctl start rustdesk-api
sudo systemctl status rustdesk-api --no-pager
```

> If managed by `pm2`, run `pm2 restart rustdesk-api` after replacing the binary.

#### Updating Official RustDesk Server (Native `hbbs` & `hbbr` Binaries)

Workflow: download the latest archive for your architecture from [rustdesk/rustdesk-server Releases](https://github.com/rustdesk/rustdesk-server/releases) → stop `hbbs`/`hbbr` → **replace only the binaries—never delete `id_ed25519`, `id_ed25519.pub`, or `db_v2.sqlite3` in the working directory** → restart with your original flags (e.g., `hbbs -r <PUBLIC_IP>:21117 -k _`, `hbbr -k _`).

```bash
ARCH="amd64"   # Use arm64v8 for ARM64 servers
TMP_DIR="$(mktemp -d)"

curl -fL "https://github.com/rustdesk/rustdesk-server/releases/latest/download/rustdesk-server-linux-${ARCH}.zip" \
  -o "${TMP_DIR}/rustdesk-server.zip"
unzip -o "${TMP_DIR}/rustdesk-server.zip" -d "${TMP_DIR}"

# Stop services (use pm2 stop hbbs hbbr if managed by pm2)
sudo systemctl stop rustdesk-hbbs rustdesk-hbbr

# Replace binaries only (keep id_ed25519* and db_v2.sqlite3 intact)
sudo install -m 755 "$(find "${TMP_DIR}" -type f -name hbbs | head -n1)" /usr/local/bin/hbbs
sudo install -m 755 "$(find "${TMP_DIR}" -type f -name hbbr | head -n1)" /usr/local/bin/hbbr
rm -rf "${TMP_DIR}"

# Restart and verify
sudo systemctl start rustdesk-hbbs rustdesk-hbbr
sudo systemctl status rustdesk-hbbs rustdesk-hbbr --no-pager
```

> On Debian/Ubuntu installations using official `.deb` packages, download the newer `rustdesk-server-hbbs_*.deb` and `rustdesk-server-hbbr_*.deb` from Releases and run `sudo dpkg -i rustdesk-server-hbbs_*.deb rustdesk-server-hbbr_*.deb` to upgrade in place.

#### Updating the Hosted Official Web Client (Optional)

```bash
./scripts/sync-webclient.sh --build-official master
```

### 5. Pre-Upgrade Backup, Verification & Clean Reinstall

```bash
# 1. Back up configuration and persistent data (including public key and database)
tar -czf "rustdesk-backup-$(date +%F).tar.gz" .env data

# 2. Verify API health, container state, and public key consistency after upgrading
curl -fsS http://127.0.0.1:21114/health
docker compose ps
docker logs --tail 50 rustdesk-api
cat ./data/server/id_ed25519.pub
```

> To **wipe all data and perform a clean reinstall** (regenerating `id_ed25519` and clearing all users/devices—requiring clients to re-import the new key), run `docker compose down && rm -rf ./data` before starting again.

---

## Switching to an External Database (MySQL / PostgreSQL)

By default, the API uses pure-Go SQLite in WAL mode (persisted at `./data/api/rustdesk-api.db`). To switch to MySQL or PostgreSQL, update `.env` and run `docker compose up -d`; schema migration and connection pooling are configured automatically:

```env
# MySQL
DB_TYPE=mysql
DB_DSN=rustdesk:password@tcp(mysql:3306)/rustdesk?charset=utf8mb4&parseTime=True&loc=Local

# PostgreSQL
DB_TYPE=postgres
DB_DSN=host=postgres user=rustdesk password=password dbname=rustdesk port=5432 sslmode=disable
```

---

## HTTPS / WSS & Web Client Hosting

1. Place your TLS certificates at `./nginx/ssl/fullchain.pem` and `./nginx/ssl/privkey.pem`.
2. Optionally build or sync the official Flutter Web Client static assets into `./data/webclient`:
   ```bash
   ./scripts/sync-webclient.sh --build-official master
   ```
3. Start the built-in Nginx reverse proxy profile:
   ```bash
   docker compose --profile nginx up -d
   ```
   Once running, access the admin console at `https://your.domain.com/_admin/` and the Web Client at `https://your.domain.com/webclient/`, and update `RUSTDESK_API_SERVER` in `.env` to `https://your.domain.com`.

---

## Troubleshooting & Testing

### Signed In & Devices Visible in Console, but Remote Connection Fails ("Failed to connect via rendezvous server")

Login and device inventory use `21114/TCP` (`rustdesk-api`), whereas establishing remote desktop sessions relies on official `hbbs` / `hbbr`. Check in order:

1. **Cloud Security Group & Host Firewall**: Make sure **`21115/TCP`, `21116/TCP`, `21116/UDP`, and `21117/TCP`** are all open (the most common issue is opening only `21114` or forgetting `21116/UDP` / `21116/TCP`). Test reachability from your workstation:
   ```powershell
   # Windows PowerShell
   Test-NetConnection <YOUR_SERVER_IP> -Port 21115
   Test-NetConnection <YOUR_SERVER_IP> -Port 21116
   Test-NetConnection <YOUR_SERVER_IP> -Port 21117
   ```
2. **Verify Both Controlling and Controlled Clients Show Green "Ready"**: Both sides must use the exact same ID Server (bare IP or `IP:21116`, without `http://`), Relay Server, and `Key` (matching `id_ed25519.pub` on the console Overview page; if `./data/server` was wiped, update the key on both sides).
3. **Inspect `hbbs` / `hbbr` Status and `-r` Relay Flag**:
   ```bash
   docker compose ps
   docker inspect --format '{{.Config.Cmd}}' rustdesk-hbbs
   docker logs --tail 50 rustdesk-hbbs
   docker logs --tail 50 rustdesk-hbbr
   ```
   Confirm both containers are `Up` and that `hbbs`'s `-r` argument points to your public IP/domain (e.g. `x.x.x.x:21117`), not `localhost:21117`.
4. **Docker Bridge Source-IP Masquerading**: If all ports are open and both clients show "Ready" yet `hbbs` logs show every client IP as `172.x.0.1`, switch `hbbs`/`hbbr` in `docker-compose.yml` to `network_mode: host` (removing `ports:` and `networks:`) to bypass Docker NAT rewriting.

### Official OSS `hbbs` vs. Forked `hbbs`

- This project uses the **official upstream `rustdesk/rustdesk-server:latest`** image with `-k _` strict key enforcement by default to stay up to date with official security and compatibility fixes.
- The open-source `hbbs` does not enforce signaling-layer `MUST_LOGIN` (a commercial Pro / community fork feature). All account auth, device ACL isolation, address books, 2FA/email verification, SSO/LDAP, and auditing are implemented in the API layer. If you require signaling-layer `MUST_LOGIN`, simply replace `RUSTDESK_SERVER_IMAGE` in `.env` with a compatible image.

### Running Tests

```bash
# With Go 1.24+ installed locally
go test -v ./...

# Or run the test stage via Docker
docker build --target test .
```
