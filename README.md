# 🤖 homelab-bot

**Português (BR)** | [English](README.en.md)

![Node.js 22](https://img.shields.io/badge/Node.js-22-339933?logo=node.js&logoColor=white)
![TypeScript 5.7](https://img.shields.io/badge/TypeScript-5.7-3178C6?logo=typescript&logoColor=white)
![discord.js 14](https://img.shields.io/badge/discord.js-14-5865F2?logo=discord&logoColor=white)
![Vitest](https://img.shields.io/badge/Vitest-27%20passing-6E9F18?logo=vitest&logoColor=white)
![Docker Non-Root](https://img.shields.io/badge/Docker-non--root-2496ED?logo=docker&logoColor=white)
![Socket Proxy](https://img.shields.io/badge/docker--socket--proxy-read--only%20(POST%3D0)-10B981)

![homelab-bot — Observabilidade Somente Leitura e Automação Local](docs/images/hero-banner.svg)

> **Bot Discord leve e somente leitura para observabilidade de homelab, alertas com histerese e leitura 100% local de comprovantes** — projetado sem portas expostas no host, sem montagem direta de `docker.sock` e com limite rígido de memória.

---

## Por que isso existe?

Manter um servidor doméstico com bancos de dados, proxies reversos e serviços self-hosted não deveria exigir expor painéis administrativos na internet, gastar gigabytes de RAM com stacks pesadas de monitoramento nem dar acesso root a um bot via `/var/run/docker.sock`.

O **`homelab-bot`** traz práticas de produção/LiveOps para um homelab Linux single-node:

- **Somente leitura por construção:** inspeciona containers, consome stream NDJSON de eventos e lê logs exclusivamente via `tecnativa/docker-socket-proxy` (`POST: 0`, teto de `32m`) + mounts `:ro` de telemetria do host.
- **Alertas acionáveis, zero ruído:** uma máquina de estados com histerese (`src/services/alert-state.ts`) filtra oscilações, ignora containers efêmeros de backup/buildx e menciona apenas conforme a criticidade do serviço.
- **Automação com privacidade total:** lê PDFs e imagens de comprovantes 100% localmente (`unpdf` + `execFile('tesseract', ...)` sem shell), sugere a conta pendente no [`finance-tracker`](https://github.com/lennontsky/finance-tracker) e arquiva tudo no seu próprio volume.

---

## Tour Visual

### Painel de Saúde ao Vivo (`/status`)
*Um único embed consolidado no Discord reunindo métricas do kernel, temperatura da CPU, arquivos `.ata.state` do `smartd`, saúde dos containers e status do último backup — sem nenhum binário privilegiado dentro do container.*

![Painel /status no Discord e fontes de telemetria somente leitura](docs/images/tour-status.svg)

### Alertas de Incidente, Recuperação e Logs sob Demanda
*Serviços críticos marcam o operador em *crash loop*, `unhealthy` ou `OOMKilled` com o botão **`Ver ultimos logs`**, que busca stdout/stderr demultiplexados e sem códigos ANSI em resposta efêmera via `docker-socket-proxy` (`POST=0`).*

![Alerta de crash loop, recuperação automática e tail efêmero de logs](docs/images/tour-alerts-logs.svg)

### OCR 100% Local de Comprovantes & Match Interativo
*Ao enviar um PDF ou imagem em `#financas-pf` ou `#financas-pj`, o bot arquiva o arquivo no volume local, extrai valor/data/recebedor offline, ranqueia contas pendentes e oferece botões nativos de confirmação, edição, lançamento avulso e cancelamento.*

![Pipeline 100% local de OCR de comprovantes e embed interativo no Discord](docs/images/tour-receipt-ocr.svg)

---

## Arquitetura

```mermaid
flowchart LR
  Discord["Discord Gateway & Slash Commands"] <--> Bot["homelab-bot (Node 22 · USER node · 256m cap)"]

  subgraph InternalNet["Rede Docker Interna (homelab_net)"]
    Bot --> Proxy["docker-socket-proxy (tecnativa · POST=0 · 32m cap)"]
    Bot --> Finance["Finance Tracker API (http://finance_tracker_app:4343)"]
  end

  Proxy --> Sock["/var/run/docker.sock (ro)"]
  Bot --> HostMetrics["Telemetria do Host (ro: /proc · /sys/thermal · smartmontools)"]
  Bot --> BackupLog["Checador de Backup (/host/backup-cron.log · ro)"]
  Bot --> StateVol["Volume de Estado Persistente (/data/state/boot_id)"]
  Bot --> Heartbeat["Heartbeat Externo Opcional (HEARTBEAT_URL)"]
```

- **Zero portas publicadas:** `homelab-bot` e `docker-socket-proxy` se comunicam apenas pela rede interna `homelab_net` e conexões de saída HTTPS/WSS.
- **Pegada controlada:** `mem_limit: 256m` no bot (~`40 MiB` em idle) e `mem_limit: 32m` no proxy.

---

## Destaques de Segurança e Engenharia

- **Container multi-stage non-root:** imagem `node:22-alpine`, podada para dependências de produção e executada como **`USER node`** (`Dockerfile`).
- **Acesso Docker somente leitura (`tecnativa/docker-socket-proxy`):** libera apenas `CONTAINERS: 1`, `EVENTS: 1`, `INFO: 1`, `PING: 1` com **`POST: 0`**, bloqueando mutações, `exec` ou escalação de privilégio (`docker-compose.yml`).
- **OCR local sem shell:** imagens passam por `child_process.execFile('tesseract', ...)` (sem interpolação de shell) com limites de `timeout` e `maxBuffer`; PDFs são extraídos em processo com `unpdf` (`src/services/receipt-parser.ts`).
- **Whitelist estrita e config fail-fast:** toda mensagem, comando slash, autocomplete, botão, select menu e modal passa por validação exata de Guild / Canal / Usuário (`isAuthorizedContext` / `isAuthorizedAlertsContext`). Variáveis de ambiente são validadas na inicialização com **Zod** (`src/config.ts`), suportando 1 ou 2 usuários (`HOMELAB_NAME`, `DISCORD_USER_PRIMARY`, `DISCORD_USER_SECONDARY` opcional).
- **Máquina de estados com histerese (`src/services/alert-state.ts`):** exige leituras consecutivas (`3` por padrão) para disparar alertas e `2` leituras saudáveis para notificar recuperação; escala `warn → crit`, silencia rebaixamentos e aplica cooldown por evento (`30m`).
- **Parser `smartd` indexado por slot (`src/services/host-metrics.ts`):** mapeia `ata-smart-attribute.<slot>.*` pelo campo real `.id` (com fallback por índice quando ausente), remove prefixo `smartd.` e decodifica temperaturas de 48 bits via `% 256` sem truncamento bitwise — zero necessidade de `sudo`.
- **Detecção de reboot e quedas silenciosas:** persiste o `boot_id` do kernel entre restarts do container; parser diário do log de backup funciona como ***dead-man's switch*** (`src/services/backup-checker.ts`); cliente de heartbeat externo opcional (`src/services/heartbeat.ts`) força IPv4 com `agent: false` e `Connection: close`, retry limitado e log detalhado de `code`/`cause`.
- **Leitor demultiplexado de logs Docker (`src/services/docker-client.ts`):** decodifica os cabeçalhos binários de 8 bytes (stdout/stderr), remove códigos ANSI e faz fallback limpo para containers com TTY.

---

## Comandos e Fluxos Automatizados

### Observabilidade (`DISCORD_CHANNEL_ALERTS`)

| Gatilho | Acesso | Descrição |
| --- | --- | --- |
| `/status` | Usuários autorizados | Embed consolidado: uptime, load average, temp CPU, RAM/Swap, uso de `/` e `/mnt/storage`, saúde S.M.A.R.T., containers e último backup |
| `/logs <container> [linhas]` | Usuários autorizados | Tail somente leitura (`5–80` linhas) com autocomplete ao vivo (filtra containers efêmeros) |
| Botão **`Ver ultimos logs`** | Embeds de alerta | Busca as últimas `35` linhas em resposta efêmera direto do alerta |
| **Monitor de eventos & polling** | Automático | Detecta crash loops, `unhealthy`, `OOMKilled`, reboots (`boot_id`), quedas do gateway `>= 60s`, estouro de métricas e falha/atraso de backup |

### Automação Financeira (`DISCORD_CHANNEL_PF` / `DISCORD_CHANNEL_PJ`)

| Gatilho | Escopo | Descrição |
| --- | --- | --- |
| **Upload de comprovante (PDF/imagem)** | `#pf` → `personal`, `#pj` → `business` | Arquiva em `<escopo>/<AAAA>/<MM>/`, extrai valor/data/recebedor localmente, ranqueia contas/dívidas pendentes e exibe controles nativos |
| `/gasto` · `/receita` | Escopo do canal | Lançamento guiado com valor, descrição, meio de pagamento, data opcional e seleção de categoria |
| **Lembrete diário de vencimentos** | `REMINDER_CRON` | Notifica contas e parcelas vencendo em `REMINDER_DAYS_AHEAD` ou atrasadas (silencioso quando não há pendências) |

---

## Stack Técnica

| Camada | Tecnologia |
| --- | --- |
| **Runtime & Linguagem** | Node.js `>=22`, TypeScript `5.7` (`strict` + `noUncheckedIndexedAccess`), ESM |
| **Framework Discord** | `discord.js` v14 (Slash Commands, Autocomplete, Botões, Select Menus, Modais) |
| **Validação & Agendamento** | Zod `3.24`, `node-cron`, `dotenv` |
| **Extração / OCR Local** | `unpdf` (PDF em processo), `tesseract-ocr` (idioma `por` via `execFile`) |
| **Container & Isolamento** | Multi-stage `node:22-alpine` (`USER node`), `tecnativa/docker-socket-proxy` (`POST=0`) |
| **Testes & CI** | Vitest `3.x`, GitHub Actions (`ubuntu-latest`, `permissions: contents: read`) |

---

## Estrutura do Projeto

```text
homelab-bot/
├── .github/workflows/ci.yml           # CI de mínimo privilégio (typecheck, build, test)
├── docs/
│   ├── homelab-architecture.md        # Arquitetura de referência do homelab single-node
│   └── images/                        # Visuais vetoriais sanitizados do README
├── src/
│   ├── config.ts                      # Schema Zod fail-fast e whitelist de autorização
│   ├── index.ts                       # Bootstrap do cliente Discord e shutdown limpo
│   ├── register-commands.ts           # Sincronização manual de slash commands na guild
│   ├── handlers/
│   │   ├── observability-commands.ts  # /status, /logs, autocomplete e botão de logs
│   │   ├── receipt-flow.ts            # Leitura local de comprovantes e fluxo interativo
│   │   └── slash-commands.ts          # Lançamentos rápidos /gasto e /receita
│   ├── jobs/
│   │   ├── due-bills-reminder.ts      # Cron diário de contas em aberto
│   │   └── observability-monitor.ts   # Stream de eventos, polling, reboot e backup
│   ├── services/
│   │   ├── alert-state.ts             # Histerese de alertas e persistência de boot_id
│   │   ├── backup-checker.ts          # Dead-man's switch do log diário de backup
│   │   ├── bill-matcher.ts            # Pontuação fuzzy contra contas e dívidas pendentes
│   │   ├── docker-client.ts           # Cliente HTTP/NDJSON read-only + demux de frames
│   │   ├── finance-api.ts             # Cliente tipado da API do Finance Tracker
│   │   ├── heartbeat.ts               # Ping externo IPv4 sem keep-alive com retry
│   │   ├── host-metrics.ts            # Parser de /proc, /sys, statfs e smartd .ata.state
│   │   ├── receipt-parser.ts          # Extrator unpdf e Tesseract OCR sem shell
│   │   ├── receipt-storage.ts         # Arquivamento determinístico e remoção no cancelamento
│   │   └── service-catalog.ts         # Criticidade e filtro de containers efêmeros
│   └── utils/format.ts                # Moeda BRL, datas com timezone e normalização
├── Dockerfile
├── docker-compose.yml
└── package.json
```

---

## Como Rodar (Docker Compose e Desenvolvimento Local)

### 1. Configuração no Discord

1. Crie a aplicação no [Discord Developer Portal](https://discord.com/developers/applications) e gere o Token do Bot.
2. Em **Bot → Privileged Gateway Intents**, habilite **`Message Content Intent`**.
3. Em **OAuth2 → URL Generator**, marque `bot` e `applications.commands` com permissões: `View Channels`, `Send Messages`, `Embed Links`, `Attach Files` e `Read Message History`.
4. Adicione o bot ao servidor privado e colete os IDs necessários.

> **Troubleshooting (`DiscordAPIError[50001]: Missing Access`):** garanta que o convite incluiu o escopo `applications.commands` e que `DISCORD_CLIENT_ID` e `DISCORD_GUILD_ID` batem com a aplicação e servidor corretos.

### 2. Deploy em Produção (Docker Compose)

```bash
git clone https://github.com/lennontsky/homelab-bot.git /opt/homelab-bot
cd /opt/homelab-bot
cp .env.example .env
# Preencha tokens, IDs e UUIDs (deixe DISCORD_USER_SECONDARY vazio para modo 1 usuário)
chmod 600 .env

sudo mkdir -p /mnt/storage/comprovantes
sudo chown -R 1000:1000 /mnt/storage/comprovantes

docker network create homelab_net || true
docker compose up -d --build
docker logs -f homelab_bot
```

### 3. Desenvolvimento Local

```bash
cp .env.example .env
# Aponte FINANCE_API_URL para o endpoint acessível:
#   Exemplo Tailscale: http://100.64.0.10:4343
#   Exemplo LAN:       http://192.168.1.10:4343
#   RECEIPTS_DIR=./comprovantes

pnpm install --frozen-lockfile
pnpm typecheck
pnpm build
pnpm test
pnpm dev
```

Os comandos slash são sincronizados automaticamente em `DISCORD_GUILD_ID` na inicialização (ou manualmente via `pnpm register`).

---

## Variáveis de Ambiente

| Variável | Obrigatória | Padrão | Descrição |
| --- | :---: | --- | --- |
| `HOMELAB_NAME` | Não | `homelab` | Nome exibido nos embeds e alertas |
| `DISCORD_TOKEN` | **Sim** | — | Token do bot no Discord Developer Portal |
| `DISCORD_CLIENT_ID` | **Sim** | — | Client ID da aplicação para sincronização de comandos |
| `DISCORD_GUILD_ID` | **Sim** | — | ID do servidor privado autorizado |
| `DISCORD_CHANNEL_PF` | **Sim** | — | Canal de finanças pessoais (escopo `personal`) |
| `DISCORD_CHANNEL_PJ` | **Sim** | — | Canal de finanças empresariais (escopo `business`) |
| `DISCORD_CHANNEL_ALERTS` | Não | *(desativado)* | Canal de observabilidade e alertas |
| `DISCORD_USER_PRIMARY` | **Sim** | — | ID do usuário primário (mencionado em alertas críticos) |
| `DISCORD_USER_SECONDARY` | Não | *(nenhum)* | ID opcional do segundo usuário autorizado |
| `DISCORD_USER_PRIMARY_LABEL` | Não | `Member A` | Rótulo de exibição do membro primário |
| `DISCORD_USER_SECONDARY_LABEL` | Não | `Member B` | Rótulo de exibição do membro secundário |
| `FINANCE_MEMBER_PRIMARY` | **Sim** | — | UUID mapeado ao usuário primário no Finance Tracker |
| `FINANCE_MEMBER_SECONDARY` | Não | *(nenhum)* | UUID opcional mapeado ao segundo usuário |
| `FINANCE_API_URL` | Não | `http://finance_tracker_app:4343` | URL interna da API do Finance Tracker |
| `DOCKER_PROXY_URL` | Não | `http://homelab_docker_proxy:2375` | URL do `docker-socket-proxy` somente leitura |
| `RECEIPTS_DIR` | Não | `/data/comprovantes` | Diretório persistente de comprovantes |
| `TESSERACT_BIN` | Não | `tesseract` | Caminho do binário Tesseract OCR |
| `HEARTBEAT_URL` | Não | *(desativado)* | Endpoint opcional de heartbeat externo (ex.: Healthchecks.io) |
| `HEARTBEAT_INTERVAL_SEC` | Não | `60` | Intervalo do heartbeat (`30–3600s`) |
| `REMINDER_CRON` / `BACKUP_CHECK_CRON` | Não | `0 8 * * *` / `30 3 * * *` | Agendamentos de lembretes e checagem de backup |
| `MONITOR_POLL_INTERVAL_SEC` | Não | `60` | Intervalo de polling de host e containers (`15–600s`) |

*(Os limites opcionais `ALERT_RAM_*`, `ALERT_SWAP_*`, `ALERT_DISK_*`, `ALERT_CPU_TEMP_*`, `ALERT_CONSECUTIVE_BREACHES` e `ALERT_COOLDOWN_MINUTES` estão documentados em [`.env.example`](.env.example).)*

---

## Testes e CI

O workflow [`.github/workflows/ci.yml`](.github/workflows/ci.yml) executa em todo push e PR para `main` com permissões mínimas (`contents: read`): `pnpm install --frozen-lockfile`, `pnpm typecheck`, `pnpm build` e `pnpm test`.

| Suíte de Testes | Cobertura |
| --- | --- |
| `src/config.spec.ts` | Validação Zod, defaults, UUIDs e autorização para 1 ou 2 usuários |
| `src/services/alert-state.spec.ts` | Histerese, escalonamento, recuperação e cooldown de eventos |
| `src/services/backup-checker.spec.ts` | Isolamento da última execução, warning/error/stale do dead-man's switch |
| `src/services/docker-client.spec.ts` | Demux de frames multiplexados, remoção de ANSI e fallback TTY |
| `src/services/heartbeat.spec.ts` | Formatação de `cause`, retry IPv4 e propagação de falha |
| `src/services/host-metrics.spec.ts` | `/proc/meminfo`, `uptime`, `loadavg`, parser `smartd` `.ata.state` por slot e formatadores |
| `src/services/receipt-parser.spec.ts` | Parse BRL, clamp de data futura, extração de comprovantes e match de contas |
| `src/jobs/due-bills-reminder.spec.ts` | Janela de vencimentos e virada de mês |

---

## Documentação de Infraestrutura

- [`docs/homelab-architecture.md`](./docs/homelab-architecture.md) — Arquitetura de referência single-node cobrindo segmentação de rede (`homelab_net`, Tailscale `100.64.0.10`, `homelab.example.ts.net`, LAN `192.168.1.10`), observabilidade somente leitura, tiers de criticidade, estratégia de alertas e hardening operacional.

---

## 🌌 Outros projetos do ecossistema

Este repositório faz parte do meu portfólio **Universo Self-Hosted** — apps locais com engenharia séria por baixo do capô:

| Projeto | O que faz |
| --- | --- |
| [**`health-tracker`**](https://github.com/lennontsky/health-tracker) | PWA local-first de saúde, humor, medicamentos, sono, hábitos, plantas e calendário familiar |
| [**`finance-tracker`**](https://github.com/lennontsky/finance-tracker) | Finanças familiares (PF) e empresariais (PJ), simulador de pagamentos, dívidas e efeitos pixel art opcionais |
| **`homelab-bot`** *(você está aqui)* | Observabilidade somente leitura, alertas com histerese e automação local de comprovantes via Discord |
| [**`tab-finder`**](https://github.com/lennontsky/tab-finder) | Ferramenta web local para buscar, baixar e organizar tablaturas de Guitar Pro e trilhas de estudo |
