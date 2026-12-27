# 🤖 homelab-bot

**English** | [Português (BR)](README.pt-BR.md)

![Node.js 22](https://img.shields.io/badge/Node.js-22-339933?logo=node.js&logoColor=white)
![TypeScript 5.7](https://img.shields.io/badge/TypeScript-5.7-3178C6?logo=typescript&logoColor=white)
![discord.js 14](https://img.shields.io/badge/discord.js-14-5865F2?logo=discord&logoColor=white)
![Vitest](https://img.shields.io/badge/Vitest-27%20passing-6E9F18?logo=vitest&logoColor=white)
![Docker Non-Root](https://img.shields.io/badge/Docker-non--root-2496ED?logo=docker&logoColor=white)
![Socket Proxy](https://img.shields.io/badge/docker--socket--proxy-read--only%20(POST%3D0)-10B981)

![homelab-bot — Read-Only Homelab Observability & Local Automation](docs/images/hero-banner.svg)

> **A lightweight, read-only Discord bot for self-hosted homelab observability, hysteresis-driven incident alerting, and 100% local receipt processing** — engineered with zero published host ports, no direct `docker.sock` mount, and strict memory guardrails.

---

## Why Does This Exist?

Running a home server full of databases, reverse proxies, and self-hosted apps shouldn't require exposing admin dashboards to the internet, burning gigabytes of RAM on heavy monitoring stacks, or handing a chat bot root access via `/var/run/docker.sock`.

**`homelab-bot`** brings production LiveOps discipline to a single-node Linux homelab:

- **Read-only by construction:** Inspects containers, streams NDJSON events, and tails logs strictly through `tecnativa/docker-socket-proxy` (`POST: 0`, `32m` cap) plus `:ro` host telemetry mounts.
- **Actionable alerts, zero noise:** A hysteresis state machine (`src/services/alert-state.ts`) filters flapping metrics, suppresses ephemeral backup/buildx containers, and routes mentions by service criticality tier.
- **Privacy-first automation:** Parses PDF and image receipts 100% locally (`unpdf` + shell-free `execFile('tesseract', ...)`), matches them against pending bills in [`finance-tracker`](https://github.com/lennontsky/finance-tracker), and archives them straight to your own storage volume.

---

## Visual Tour

### Live Health Dashboard (`/status`)
*Single consolidated Discord embed pulling kernel metrics, thermal zones, `smartd` state files, container health, and nightly backup status — zero privileged binaries inside the container.*

![Discord /status dashboard and read-only telemetry sources](docs/images/tour-status.svg)

### Incident Alerting, Auto-Recovery & On-Demand Logs
*Critical services trigger immediate mentions on crash loops, `unhealthy`, or `OOMKilled` events with a one-click **`Ver ultimos logs`** button that fetches demuxed, ANSI-stripped stdout/stderr ephemerally via `docker-socket-proxy` (`POST=0`).*

![Container crash-loop alert, auto-recovery, and ephemeral log tail](docs/images/tour-alerts-logs.svg)

### 100% Local Receipt OCR & Interactive Bill Matching
*Dropping a PDF or image receipt in `#financas-pf` or `#financas-pj` archives it locally, extracts amount/date/recipient offline, scores pending bills, and presents native confirm, edit, ad-hoc, and cancel controls.*

![100% local receipt OCR pipeline and interactive Discord embed](docs/images/tour-receipt-ocr.svg)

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
- **Bounded footprint:** Hard `mem_limit: 256m` on the bot (~`40 MiB` idle RSS) and `mem_limit: 32m` on the proxy.

---

## Security & Design Highlights

- **Non-root multi-stage container:** Built on `node:22-alpine`, pruned to production dependencies, and executed as **`USER node`** (`Dockerfile`).
- **Read-only Docker access (`tecnativa/docker-socket-proxy`):** Exposes only `CONTAINERS: 1`, `EVENTS: 1`, `INFO: 1`, `PING: 1` with **`POST: 0`**, eliminating container mutations, `exec`, or host escalation paths (`docker-compose.yml`).
- **Shell-free local OCR:** Image receipts run via `child_process.execFile('tesseract', ...)` (zero shell interpolation) with strict `timeout` and `maxBuffer` guards; PDFs are parsed in-process via `unpdf` (`src/services/receipt-parser.ts`).
- **Strict authorization whitelist & fail-fast config:** Every message, slash command, autocomplete, button, select menu, and modal is checked against an exact Guild / Channel / User whitelist (`isAuthorizedContext` / `isAuthorizedAlertsContext`). Environment variables are validated at startup with **Zod** (`src/config.ts`), supporting single-user or dual-user deployments (`HOMELAB_NAME`, `DISCORD_USER_PRIMARY`, optional `DISCORD_USER_SECONDARY`).
- **Alert state machine with hysteresis (`src/services/alert-state.ts`):** Requires consecutive breaches (default `3`) before firing and consecutive healthy readings (`2`) before announcing recovery; escalates `warn → crit`, stays quiet on downgrades, and enforces per-event cooldowns (`30m`).
- **Slot-indexed `smartd` parser (`src/services/host-metrics.ts`):** Maps `ata-smart-attribute.<slot>.*` entries by their real `.id` field (falling back cleanly when `.id` is absent), strips `smartd.` prefixes, and decodes 48-bit temperatures via `% 256` without bitwise truncation — zero `sudo` required.
- **Reboot & silent-outage detection:** Persists kernel `boot_id` across container restarts to distinguish real reboots from redeploys; daily backup log parser acts as a **dead-man's switch** (`src/services/backup-checker.ts`); optional external heartbeat client (`src/services/heartbeat.ts`) forces IPv4 with `agent: false` and `Connection: close` plus bounded retry and nested cause error formatting.
- **Demuxed Docker log reader (`src/services/docker-client.ts`):** Decodes Docker's 8-byte multiplexed stdout/stderr frame headers, strips ANSI escape codes, and falls back gracefully for TTY containers.

---

## Commands & Automated Workflows

> *Note: Runtime Discord command names, descriptions, and embeds are localized in `pt-BR` to match the operator's household channels, while architecture docs and codebase standards are written in English.*

### Observability (`DISCORD_CHANNEL_ALERTS`)

| Trigger | Access | Description |
| --- | --- | --- |
| `/status` | Authorized users | Consolidated embed: uptime, load average, CPU temp, RAM/Swap, `/` & `/mnt/storage` usage, S.M.A.R.T. health, container summary, and latest backup status |
| `/logs <container> [linhas]` | Authorized users | Read-only tail (`5–80` lines) with live container autocomplete (filters ephemeral containers) |
| **`Ver ultimos logs`** button | Alert embeds | Fetches the last `35` log lines ephemerally directly from any container alert |
| **Event & polling monitor** | Automatic | Detects container crash loops, `unhealthy`, `OOMKilled`, host reboots (`boot_id`), gateway outages `>= 60s`, resource threshold breaches, and daily backup failures |

### Finance Automation (`DISCORD_CHANNEL_PF` / `DISCORD_CHANNEL_PJ`)

| Trigger | Scope Mapping | Description |
| --- | --- | --- |
| **Receipt upload (PDF/image)** | `#pf` → `personal`, `#pj` → `business` | Archives file to `<scope>/<YYYY>/<MM>/`, extracts amount/date/recipient locally, ranks best-matching pending bill/debt, and presents native confirm/edit/ad-hoc/cancel controls |
| `/gasto` · `/receita` | Channel-scoped | Guided slash command with amount, description, payment method, optional date, and category select menu |
| **Daily due-bills cron** | `REMINDER_CRON` | Posts upcoming/overdue unpaid bills and debt installments within `REMINDER_DAYS_AHEAD` (silent when nothing is due) |

---

## Tech Stack

| Layer | Technology |
| --- | --- |
| **Runtime & Language** | Node.js `>=22`, TypeScript `5.7` (`strict` + `noUncheckedIndexedAccess`), ESM |
| **Discord Framework** | `discord.js` v14 (Slash Commands, Autocomplete, Buttons, Select Menus, Modals) |
| **Validation & Scheduling** | Zod `3.24`, `node-cron`, `dotenv` |
| **Local Extraction / OCR** | `unpdf` (PDF in-process), `tesseract-ocr` (`por` language pack via `execFile`) |
| **Container & Isolation** | Multi-stage `node:22-alpine` (`USER node`), `tecnativa/docker-socket-proxy` (`POST=0`) |
| **Testing & CI** | Vitest `3.x`, GitHub Actions (`ubuntu-latest`, `permissions: contents: read`) |

---

## Project Structure

```text
homelab-bot/
├── .github/workflows/ci.yml           # Least-privilege CI (typecheck, build, test)
├── docs/
│   ├── homelab-architecture.md        # Reference single-node homelab blueprint
│   └── images/                        # Sanitized vector showcase visuals
├── src/
│   ├── config.ts                      # Fail-fast Zod env schema & auth whitelist
│   ├── index.ts                       # Discord client bootstrap & graceful shutdown
│   ├── register-commands.ts           # Guild slash command sync utility
│   ├── handlers/
│   │   ├── observability-commands.ts  # /status, /logs, autocomplete & log button
│   │   ├── receipt-flow.ts            # Local receipt ingestion & interactive flow
│   │   └── slash-commands.ts          # /gasto and /receita quick entry flows
│   ├── jobs/
│   │   ├── due-bills-reminder.ts      # Daily unpaid bills cron notifier
│   │   └── observability-monitor.ts   # Event stream, polling, reboot & backup monitors
│   ├── services/
│   │   ├── alert-state.ts             # Hysteresis tracker & boot_id state store
│   │   ├── backup-checker.ts          # Dead-man's switch backup log parser
│   │   ├── bill-matcher.ts            # Fuzzy scoring against pending bills & debts
│   │   ├── docker-client.ts           # Read-only HTTP/NDJSON client + frame demuxer
│   │   ├── finance-api.ts             # Typed client for Finance Tracker API
│   │   ├── heartbeat.ts               # IPv4 no-keepalive external ping with retry
│   │   ├── host-metrics.ts            # /proc, /sys, statfs & smartd .ata.state parser
│   │   ├── receipt-parser.ts          # unpdf & shell-free Tesseract OCR extractor
│   │   ├── receipt-storage.ts         # Deterministic volume archiving & cleanup
│   │   └── service-catalog.ts         # Criticality tiers & ephemeral container filter
│   └── utils/format.ts                # BRL currency, timezone date & text helpers
├── Dockerfile
├── docker-compose.yml
└── package.json
```

---

## Running with Docker Compose & Local Development

### 1. Discord Setup

1. Create an application in the [Discord Developer Portal](https://discord.com/developers/applications) and generate a Bot Token.
2. Under **Bot → Privileged Gateway Intents**, enable **`Message Content Intent`**.
3. Under **OAuth2 → URL Generator**, select scopes `bot` and `applications.commands` with permissions: `View Channels`, `Send Messages`, `Embed Links`, `Attach Files`, and `Read Message History`.
4. Invite the bot to your private guild and collect the required IDs.

> **Troubleshooting (`DiscordAPIError[50001]: Missing Access`):** Ensure the invite URL included `applications.commands` and that `DISCORD_CLIENT_ID` and `DISCORD_GUILD_ID` match the target app and server.

### 2. Production Deploy (Docker Compose)

```bash
git clone https://github.com/lennontsky/homelab-bot.git /opt/homelab-bot
cd /opt/homelab-bot
cp .env.example .env
# Fill in tokens, IDs, and member UUIDs (leave DISCORD_USER_SECONDARY empty for single-user mode)
chmod 600 .env

sudo mkdir -p /mnt/storage/comprovantes
sudo chown -R 1000:1000 /mnt/storage/comprovantes

docker network create homelab_net || true
docker compose up -d --build
docker logs -f homelab_bot
```

### 3. Local Development

```bash
cp .env.example .env
# Point FINANCE_API_URL to your reachable endpoint:
#   Tailscale example: http://100.64.0.10:4343
#   LAN example:       http://192.168.1.10:4343
#   RECEIPTS_DIR=./comprovantes

pnpm install --frozen-lockfile
pnpm typecheck
pnpm build
pnpm test
pnpm dev
```

Slash commands sync automatically to `DISCORD_GUILD_ID` on startup (or manually via `pnpm register`).

---

## Environment Variables

| Variable | Required | Default | Description |
| --- | :---: | --- | --- |
| `HOMELAB_NAME` | No | `homelab` | Server display name shown in embeds and alerts |
| `DISCORD_TOKEN` | **Yes** | — | Bot token from Discord Developer Portal |
| `DISCORD_CLIENT_ID` | **Yes** | — | Application client ID for guild command sync |
| `DISCORD_GUILD_ID` | **Yes** | — | Private guild whitelist ID |
| `DISCORD_CHANNEL_PF` | **Yes** | — | Personal finance channel ID (`personal` scope) |
| `DISCORD_CHANNEL_PJ` | **Yes** | — | Business finance channel ID (`business` scope) |
| `DISCORD_CHANNEL_ALERTS` | No | *(disabled)* | Observability & alerts channel ID |
| `DISCORD_USER_PRIMARY` | **Yes** | — | Primary authorized Discord User ID (tagged on critical alerts) |
| `DISCORD_USER_SECONDARY` | No | *(none)* | Optional second authorized Discord User ID |
| `DISCORD_USER_PRIMARY_LABEL` | No | `Member A` | Display label for primary member |
| `DISCORD_USER_SECONDARY_LABEL` | No | `Member B` | Display label for secondary member |
| `FINANCE_MEMBER_PRIMARY` | **Yes** | — | UUID mapped to primary user in Finance Tracker |
| `FINANCE_MEMBER_SECONDARY` | No | *(none)* | Optional UUID mapped to secondary user |
| `FINANCE_API_URL` | No | `http://finance_tracker_app:4343` | Internal Finance Tracker base URL |
| `DOCKER_PROXY_URL` | No | `http://homelab_docker_proxy:2375` | Read-only `docker-socket-proxy` URL |
| `RECEIPTS_DIR` | No | `/data/comprovantes` | Persistent receipt archive directory |
| `TESSERACT_BIN` | No | `tesseract` | Path to Tesseract OCR binary |
| `HEARTBEAT_URL` | No | *(disabled)* | Optional external heartbeat endpoint (e.g., Healthchecks.io) |
| `HEARTBEAT_INTERVAL_SEC` | No | `60` | Heartbeat ping interval (`30–3600s`) |
| `REMINDER_CRON` / `BACKUP_CHECK_CRON` | No | `0 8 * * *` / `30 3 * * *` | Schedules for bill reminders & backup dead-man's switch |
| `MONITOR_POLL_INTERVAL_SEC` | No | `60` | Host & container polling interval (`15–600s`) |

*(Optional threshold overrides `ALERT_RAM_*`, `ALERT_SWAP_*`, `ALERT_DISK_*`, `ALERT_CPU_TEMP_*`, `ALERT_CONSECUTIVE_BREACHES`, and `ALERT_COOLDOWN_MINUTES` are documented in [`.env.example`](.env.example).)*

---

## Testing & CI

CI ([`.github/workflows/ci.yml`](.github/workflows/ci.yml)) runs on every push and pull request to `main` with least-privilege permissions (`contents: read`): `pnpm install --frozen-lockfile`, `pnpm typecheck`, `pnpm build`, and `pnpm test`.

| Test Suite | Coverage |
| --- | --- |
| `src/config.spec.ts` | Zod env validation, defaults, UUID checks, single/dual-user authorization |
| `src/services/alert-state.spec.ts` | Hysteresis breaches, severity escalation, recovery hysteresis, event cooldowns |
| `src/services/backup-checker.spec.ts` | Latest-run isolation, warning/error/stale dead-man's switch evaluation |
| `src/services/docker-client.spec.ts` | Multiplexed frame demuxing, ANSI stripping, TTY fallback |
| `src/services/heartbeat.spec.ts` | Error cause formatting, IPv4 retry and failure propagation |
| `src/services/host-metrics.spec.ts` | `/proc/meminfo`, `uptime`, `loadavg`, slot-indexed `smartd` `.ata.state` parsing, formatters |
| `src/services/receipt-parser.spec.ts` | BRL currency parsing, future-date clamping, receipt regex extraction, bill matching |
| `src/jobs/due-bills-reminder.spec.ts` | Due-window filtering and month-boundary rollover |

---

## Infrastructure Documentation

- [`docs/homelab-architecture.md`](./docs/homelab-architecture.md) — Reference single-node homelab architecture covering network segmentation (`homelab_net`, Tailscale `100.64.0.10`, `homelab.example.ts.net`, LAN `192.168.1.10`), read-only observability, criticality tiers, alerting strategy, and operational hardening.

---

## 🌌 Other Projects in the Ecosystem

This repository is part of my **Self-Hosted Universe** portfolio — local-first apps with serious engineering under the hood:

| Project | What It Does |
| --- | --- |
| [**`health-tracker`**](https://github.com/lennontsky/health-tracker) | Local-first PWA for family health, mood, medications, sleep, habits, plants, and shared calendar |
| [**`finance-tracker`**](https://github.com/lennontsky/finance-tracker) | Personal (PF) and business (PJ) finances, payment simulator, debts, and optional pixel-art celebrations |
| **`homelab-bot`** *(you are here)* | Read-only homelab observability, hysteresis alerting, and local receipt automation over Discord |
| [**`tab-finder`**](https://github.com/lennontsky/tab-finder) | Local web tool for discovering, downloading, and organizing Guitar Pro tabs and practice plans |
