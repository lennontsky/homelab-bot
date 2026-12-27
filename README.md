# homelab-bot

[![CI](https://github.com/<your-username>/homelab-bot/actions/workflows/ci.yml/badge.svg)](https://github.com/<your-username>/homelab-bot/actions/workflows/ci.yml)
![Node.js](https://img.shields.io/badge/node-%3E%3D22-339933?logo=node.js&logoColor=white)
![TypeScript](https://img.shields.io/badge/typescript-5.7-3178C6?logo=typescript&logoColor=white)
![Docker](https://img.shields.io/badge/docker-read--only%20proxy-2496ED?logo=docker&logoColor=white)

A lightweight, **read-only**, self-hosted Discord bot built with **Node.js 22**, **TypeScript**, and **discord.js v14** for homelab observability, hysteresis-driven incident alerting, and 100% local receipt processing — designed to run inside a strictly isolated internal Docker network with zero exposed ports.

---

## Architecture

```mermaid
flowchart LR
  Discord["Discord Gateway & Slash Commands"] <--> Bot["homelab-bot (Node 22 · USER node · 256m cap)"]

  subgraph InternalNet["Internal Docker Network (homelab_net)"]
    Bot --> Proxy["docker-socket-proxy (tecnativa · POST=0 · 32m cap)"]
    Bot --> Finance["Finance Tracker API (http://finance_tracker_app:4343)"]
  end

  Proxy --> Sock["/var/run/docker.sock (ro)"]
  Bot --> HostMetrics["Host Telemetry (ro: /proc · /sys/thermal · smartmontools)"]
  Bot --> BackupLog["Backup Log Checker (/host/backup-cron.log · ro)"]
  Bot --> StateVol["Persistent State Volume (/data/state/boot_id)"]
  Bot --> Heartbeat["Optional External Heartbeat (HEARTBEAT_URL)"]
```

- **Zero published ports:** Both `homelab-bot` and `docker-socket-proxy` communicate solely over the internal `homelab_net` bridge and outbound HTTPS/WSS.
- **No direct Docker socket mount in the app container:** All container inspection, event streaming (NDJSON), and log reads go through `tecnativa/docker-socket-proxy` with `POST: 0`.
- **Single-node friendly:** Runs with a hard `256m` memory cap on the bot and `32m` on the proxy.

---

## Security & Design Highlights

- **Non-root multi-stage container:** Built on `node:22-alpine`, pruned to production dependencies, and executed as **`USER node`** (`Dockerfile`).
- **Read-only Docker access (`tecnativa/docker-socket-proxy`):** Configured with `CONTAINERS: 1`, `EVENTS: 1`, `INFO: 1`, `PING: 1`, and **`POST: 0`** — preventing mutations, container exec, or privilege escalation even if the bot process were compromised (`docker-compose.yml`).
- **Shell-free local OCR:** Receipt images are processed locally via `node:child_process` **`execFile('tesseract', ...)`** (no shell interpolation) with strict `timeout` and `maxBuffer` guards; PDFs are parsed in-process with `unpdf` (`src/services/receipt-parser.ts`). No receipt ever leaves the host.
- **Strict authorization whitelist & fail-fast config:** Every message, slash command, autocomplete, button, select menu, and modal is validated against an exact Guild / Channel / User whitelist (`isAuthorizedContext` / `isAuthorizedAlertsContext`). Environment variables are validated at startup with **Zod** (`src/config.ts`). Supports single-user or dual-user deployments with configurable display labels (`HOMELAB_NAME`, `DISCORD_USER_PRIMARY`, `DISCORD_USER_SECONDARY`).
- **Alert state machine with hysteresis (`src/services/alert-state.ts`):**
  - Requires consecutive breaches (default `3`) before firing alerts and consecutive healthy readings (`2`) before announcing recovery.
  - Handles severity escalation (`ok → warn → crit`), suppresses duplicate noise on steady/downgraded states, and enforces per-key cooldowns on event-driven alerts (e.g., crash loops).
  - Filters ephemeral backup/buildx containers (`src/services/service-catalog.ts`) and routes mentions strictly by criticality tier (`critical` / `important` / `secondary`).
- **Reboot & silent-outage detection:**
  - Persists kernel `boot_id` across container restarts to detect real host reboots vs. routine container redeploys.
  - Daily backup log parser acts as a **dead-man's switch** detecting missing, stale, warning, or failed backup runs (`src/services/backup-checker.ts`).
  - External heartbeat client (`src/services/heartbeat.ts`) forces IPv4 with `agent: false` and `Connection: close` plus bounded retry and nested-cause error formatting to catch full host/ISP outages.
- **Demuxed Docker log reader (`src/services/docker-client.ts`):** Correctly decodes Docker's 8-byte multiplexed stdout/stderr frame headers, strips ANSI escape codes, and falls back gracefully for TTY containers.

---

## Commands & Automated Workflows

> *Note: Runtime Discord command names, descriptions, and embeds are currently localized in `pt-BR` to match the operator's household channels, while code architecture and documentation are maintained in English.*

### Observability (`DISCORD_CHANNEL_ALERTS`)

| Trigger | Access | Description |
| --- | --- | --- |
| `/status` | Authorized users | Consolidated embed: uptime, load average, CPU temp, RAM/Swap, `/` & `/mnt/storage` usage, S.M.A.R.T. health, container summary, and latest backup status |
| `/logs <container> [linhas]` | Authorized users | Read-only tail (`5–80` lines) with live container autocomplete (filters ephemeral containers) |
| **`📋 Ver últimos logs`** button | Alert embeds | Fetches the last `35` log lines ephemerally directly from any container alert |
| **Event & polling monitor** | Automatic | Detects container crash loops, `unhealthy`, `OOMKilled`, host reboots (`boot_id`), gateway outages `>= 60s`, resource threshold breaches, and daily backup failures |

### Finance Automation (`DISCORD_CHANNEL_PF` / `DISCORD_CHANNEL_PJ`)

| Trigger | Scope Mapping | Description |
| --- | --- | --- |
| **Receipt upload (PDF/image)** | `#pf` → `personal`, `#pj` → `business` | Archives file to `<scope>/<YYYY>/<MM>/`, extracts amount/date/recipient locally, ranks best-matching pending bill/debt, and presents native confirm/edit/ad-hoc/cancel controls |
| `/gasto` · `/receita` | Channel-scoped | Guided slash command with amount, description, payment method, optional date, and category select menu |
| **Daily due-bills cron** | `REMINDER_CRON` | Posts upcoming/overdue unpaid bills and debt installments within `REMINDER_DAYS_AHEAD` (silent when nothing is due) |

---

## Running with Docker Compose

### 1. Discord Setup

1. Create an application in the [Discord Developer Portal](https://discord.com/developers/applications) and generate a Bot Token.
2. Under **Bot → Privileged Gateway Intents**, enable **`Message Content Intent`**.
3. Under **OAuth2 → URL Generator**, select scopes `bot` and `applications.commands` with permissions: `View Channels`, `Send Messages`, `Embed Links`, `Attach Files`, and `Read Message History`.
4. Invite the bot to your private guild and collect the required IDs.

> **Troubleshooting (`DiscordAPIError[50001]: Missing Access`):** Ensure the invite URL included `applications.commands` and that `DISCORD_CLIENT_ID` and `DISCORD_GUILD_ID` match the target app and server.

### 2. Deploy

```bash
git clone https://github.com/<your-username>/homelab-bot.git /opt/homelab-bot
cd /opt/homelab-bot
cp .env.example .env
# Fill in tokens, IDs, and member UUIDs (leave DISCORD_USER_SECONDARY empty for single-user mode)
chmod 600 .env

sudo mkdir -p /mnt/storage/comprovantes
sudo chown -R 1000:1000 /mnt/storage/comprovantes

# Ensure the external network exists
docker network create homelab_net || true

docker compose up -d --build
docker logs -f homelab_bot
```

Slash commands are synced automatically to `DISCORD_GUILD_ID` on startup (or manually via `pnpm register`).

---

## Local Development & Testing

```bash
cp .env.example .env
# Configure IDs and point FINANCE_API_URL to your reachable endpoint:
#   Tailscale example: http://100.64.0.10:4343
#   LAN example:       http://192.168.1.10:4343
#   RECEIPTS_DIR=./comprovantes

pnpm install --frozen-lockfile
pnpm typecheck
pnpm build
pnpm test
pnpm dev
```

### Automated Verification (Vitest + GitHub Actions)

CI (`.github/workflows/ci.yml`) runs on every push and PR to `main` with least-privilege permissions (`contents: read`): `pnpm install --frozen-lockfile`, `pnpm typecheck`, `pnpm build`, and `pnpm test`.

| Test Suite | Coverage |
| --- | --- |
| `src/config.spec.ts` | Zod env validation, defaults, UUID checks, single/dual-user authorization |
| `src/services/alert-state.spec.ts` | Hysteresis breaches, severity escalation, recovery hysteresis, event cooldowns |
| `src/services/backup-checker.spec.ts` | Latest-run isolation, warning/error/stale dead-man's switch evaluation |
| `src/services/docker-client.spec.ts` | Multiplexed frame demuxing, ANSI stripping, TTY fallback |
| `src/services/heartbeat.spec.ts` | Error cause formatting, IPv4 retry and failure propagation |
| `src/services/host-metrics.spec.ts` | `/proc/meminfo`, `uptime`, `loadavg`, `smartd` `.ata.state` parsing, formatters |
| `src/services/receipt-parser.spec.ts` | BRL currency parsing, future-date clamping, receipt regex extraction, bill matching |
| `src/jobs/due-bills-reminder.spec.ts` | Due-window filtering and month-boundary rollover |

---

## Infrastructure Documentation

- [`docs/homelab-architecture.md`](./docs/homelab-architecture.md) — Reference single-node homelab architecture covering network segmentation (`homelab_net`, Tailscale `100.64.0.10`, `homelab.example.ts.net`, LAN `192.168.1.10`), read-only observability, criticality tiers, alerting strategy, and operational hardening.
