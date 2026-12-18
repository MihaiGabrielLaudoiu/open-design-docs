# Open Design — Kimi Code Web UI (Documentation)

[English](README.md) | [Español](README.es.md)

[![License: AGPL-3.0](https://img.shields.io/badge/License-AGPL--3.0-blue.svg)](LICENSE)
[![Docker](https://img.shields.io/badge/Docker-Compose-2496ED.svg)](https://docker.com)
[![Kimi Code](https://img.shields.io/badge/Kimi%20Code-Web%20UI-orange.svg)](https://github.com/MoonshotAI/Kimi)
[![nginx](https://img.shields.io/badge/nginx-reverse%20proxy-009639.svg)](https://nginx.org)
[![NVIDIA API](https://img.shields.io/badge/NVIDIA%20API-Nemotron%20%2F%20Qwen-76B900.svg)](https://build.nvidia.com)

**Documentation only** — this repository contains docs, architecture diagrams, and sanitized deployment configs for the Open Design service running on the home lab server. The actual Kimi Code web UI (`open-design-kimi`) is a third-party container image.

---

## 🎯 What is Open Design?

**Open Design** is a self-hosted web interface for **Kimi Code** (Moonshot AI's coding agent), accessible via browser at port 7456. It provides:

- **Web-based IDE** — code editing, terminal, file explorer in browser
- **Multi-agent support** — Kimi, OpenCode, Claude, Codex, opencode-container binaries mounted
- **NVIDIA Nemotron/Qwen models** — via NVIDIA API key for free-tier inference
- **Persistent workspace** — data stored in `/home/<user>/docker/open-design/data`
- **Reverse proxy** — nginx terminates TLS, injects Bearer auth token

> ⚠️ **This repo is documentation only.** The actual service runs as Docker containers (`open-design-kimi:latest` + `nginx:alpine`) on the home lab server. Source code for Kimi Code itself is upstream (MoonshotAI).

---

## 🏗 Architecture

```mermaid
flowchart LR
    subgraph Browser["🌐 Browser"]
        UI["Kimi Code Web UI\nPort 7456 (nginx)"]
    end

    subgraph Proxy["🔀 nginx (open-design-nginx)"]
        NGINX["TLS termination\nBearer token injection\nWebSocket upgrade\nProxy to open-design:7456"]
    end

    subgraph App["⚡ open-design (open-design-kimi:latest)"]
        KIMI["Kimi Code Server\nPort 7456 (internal)"]
        BINS["Mounted binaries:\n• kimi (Kimi Code CLI)\n• opencode (OpenCode CLI)\n• claude (Claude Code)\n• codex (OpenAI Codex)\n• npm-global (Node tools)"]
        CONFIG["Mounted configs:\n• .kimi-code\n• .opencode\n• .claude\n• .codex\n• .opencode-container"]
    end

    subgraph Secrets["🔐 Secrets (env vars)"]
        TOKEN["OD_API_TOKEN\n(nginx injects)"]
        NVIDIA["NVIDIA_API_KEY\n(Nemotron/Qwen)"]
    end

    subgraph Data["💾 Persistent Storage"]
        VOL["/home/<user>/docker/open-design/data\n→ /app/.od (workspace)"]
    end

    UI --> NGINX
    NGINX --> KIMI
    KIMI --> BINS
    KIMI --> CONFIG
    KIMI --> TOKEN
    KIMI --> NVIDIA
    KIMI --> VOL
```

**Data flow:**
1. Browser → `https://server:7456` → nginx (port 7456)
2. nginx injects `Authorization: Bearer ${OD_API_TOKEN}` header → proxies to `open-design:7456`
3. Kimi Code serves web UI (React/Vue SPA) + WebSocket for terminal
4. User codes in browser → Kimi spawns agents (kimi, opencode, claude, codex) via mounted binaries
5. Workspace persists in `/app/.od` (mounted from host `/home/<user>/docker/open-design/data`)

---

## 📦 Tech Stack

| Layer | Technology | Purpose |
|-------|------------|---------|
| **Web UI** | Kimi Code (MoonshotAI) | Browser-based coding agent |
| **Reverse Proxy** | nginx:alpine | TLS, auth injection, WebSocket proxy |
| **Container Runtime** | Docker Compose | Multi-container orchestration |
| **Auth** | Bearer token (OD_API_TOKEN) | Injected by nginx, validated by Kimi |
| **LLM Provider** | NVIDIA API (Nemotron 3 Ultra, Qwen 4 35B) | Free-tier inference via API key |
| **Mounted Tools** | kimi, opencode, claude, codex, npm | CLI agents available inside container |
| **Persistent Data** | Bind mount `/data` → `/app/.od` | Workspace survives container restarts |
| **Network** | Custom bridge `open-design-net` | Isolated from other stacks |
| **License** | **AGPL-3.0** (this documentation) | Copyleft for network use |

---

## 🚀 Deployment (sanitized)

### docker-compose.example.yml

```yaml
services:
  open-design:
    image: open-design-kimi:latest
    container_name: open-design
    restart: unless-stopped
    expose:
      - 7456
    environment:
      TZ: Europe/Madrid
      NODE_ENV: production
      NODE_OPTIONS: --max-old-space-size=1536
      OD_BIND_HOST: 0.0.0.0
      OD_ALLOWED_ORIGINS: ""  # comma-separated, or empty for all
      OD_PORT: 7456
      OD_WEB_PORT: 7456
      OD_API_TOKEN: ${OD_API_TOKEN}           # SET IN .env
      OD_CODEX_SANDBOX: ""                    # optional
      NVIDIA_API_KEY: ${NVIDIA_API_KEY}       # SET IN .env
      SSL_CERT_FILE: /etc/ssl/certs/ca-certificates.crt
    volumes:
      - ./data:/app/.od
      - ${KIMI_CLI_PATH}:/usr/local/bin/kimi:ro
      - ${KIMI_CONFIG_DIR}:/home/node/.kimi-code
      - ${OPENCODE_CLI_PATH}:/usr/local/bin/opencode:ro
      - ${OPENCODE_CONFIG_DIR}:/home/node/.opencode
      - ${OPENCODE_CONTAINER_DIR}:/home/node/.local
      - ${OPENCODE_CONFIG_DIR_2}:/home/node/.config/opencode
      - ${CLAUDE_CLI_PATH}:/usr/local/bin/claude:ro
      - ${CLAUDE_CONFIG_DIR}:/home/node/.claude
      - ${CLAUDE_JSON_PATH}:/home/node/.claude.json
      - ${NPM_GLOBAL_DIR}:/opt/npm-global:ro
      - ${CODEX_CONFIG_DIR}:/home/node/.codex
      - /etc/ssl/certs:/etc/ssl/certs:ro
    security_opt:
      - no-new-privileges:true
    mem_limit: 2g
    networks:
      - open-design-net

  nginx:
    image: nginx:alpine
    container_name: open-design-nginx
    restart: unless-stopped
    ports:
      - "7456:7456"
    volumes:
      - ./nginx/default.conf:/etc/nginx/conf.d/default.conf:ro
    depends_on:
      - open-design
    networks:
      - open-design-net

networks:
  open-design-net:
    driver: bridge
```

### .env.example

```bash
# Required
OD_API_TOKEN=your-secure-random-token-here
NVIDIA_API_KEY=nvapi-xxxxxxxxxxxxxxxxxxxxxxxx

# Host paths (adjust to your server)
KIMI_CLI_PATH=/home/<user>/.kimi-code/bin/kimi
KIMI_CONFIG_DIR=/home/<user>/.kimi-code
OPENCODE_CLI_PATH=/home/<user>/.opencode/bin/opencode
OPENCODE_CONFIG_DIR=/home/<user>/.opencode
OPENCODE_CONTAINER_DIR=/home/<user>/.opencode-container/.local
OPENCODE_CONFIG_DIR_2=/home/<user>/.config/opencode
CLAUDE_CLI_PATH=/usr/local/bin/claude
CLAUDE_CONFIG_DIR=/home/<user>/.claude
CLAUDE_JSON_PATH=/home/<user>/.claude.json
NPM_GLOBAL_DIR=/home/<user>/.npm-global
CODEX_CONFIG_DIR=/home/<user>/.codex
```

### nginx/default.conf

```nginx
server {
    listen 7456;
    server_name _;
    location / {
        proxy_pass http://open-design:7456;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header Authorization "Bearer ${OD_API_TOKEN}";
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_read_timeout 86400;
    }
}
```

### Deploy

```bash
# 1. Clone & configure
git clone https://github.com/MihaiGabrielLaudoiu/open-design-docs.git
cd open-design-docs
cp .env.example .env
# Edit .env with your tokens and host paths

# 2. Create data dir
mkdir -p data

# 3. Build/pull images
docker compose pull

# 4. Launch
docker compose up -d

# 5. Access at http://SERVER_IP:7456
```

---

## 🖼 Screenshots (from production server)

| Kimi Code Web UI — Dashboard |
|:----------------------------:|
| ![Open Design Dashboard](docs/screenshots/open-design-dashboard.png) |

> Captured at 1440×900 from live server (port 7456). See `docs/screenshots/` for full-size PNG.

---

## 🔒 Security Notes

- **Bearer token in nginx** — `OD_API_TOKEN` injected by nginx, never exposed to browser
- **NVIDIA API key** — only inside container env, not in logs or client
- **Read-only mounts** — CLI binaries and configs mounted `:ro`
- **No-new-privileges** — container cannot escalate
- **Memory limit** — 2GB max (prevents OOM)
- **Isolated network** — `open-design-net` bridge, no external access except via nginx
- **SSL certs mounted** — system CA certs for HTTPS outbound (NVIDIA API)
- **AGPL-3.0** — this documentation; Kimi Code upstream has its own license

---

## 📁 Repository Structure

```
open-design-docs/
├── docker-compose.example.yml    # Sanitized compose (use with .env)
├── .env.example                  # Placeholders only
├── nginx/
│   └── default.conf              # nginx config (token injected)
├── docs/
│   └── screenshots/
│       └── open-design-dashboard.png
├── LICENSE                       # AGPL-3.0
├── README.md                     # This file (EN)
└── README.es.md                  # Spanish version
```

---

## 📄 License

**GNU Affero General Public License v3.0 (AGPL-3.0)** — for this documentation.

See [LICENSE](LICENSE) for full text. The Kimi Code container image (`open-design-kimi`) is a third-party binary with its own license (MoonshotAI).

---

## 👤 Contact

Mihai Gabriel Laudoiu — github.com/MihaiGabrielLaudoiu

---

## 📅 Origin

- **Started:** November 2026
- **Server:** 192.0.2.10 (home lab)
- **Status:** Running in production (port 7456, nginx + open-design-kimi)

---

## Selector

[English](README.md) | [Español](README.es.md)
