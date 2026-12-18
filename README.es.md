# Open Design — Kimi Code Web UI (Documentación)

[English](README.md) | [Español](README.es.md)

[![License: AGPL-3.0](https://img.shields.io/badge/License-AGPL--3.0-blue.svg)](LICENSE)
[![Docker](https://img.shields.io/badge/Docker-Compose-2496ED.svg)](https://docker.com)
[![Kimi Code](https://img.shields.io/badge/Kimi%20Code-Web%20UI-orange.svg)](https://github.com/MoonshotAI/Kimi)
[![nginx](https://img.shields.io/badge/nginx-reverse%20proxy-009639.svg)](https://nginx.org)
[![NVIDIA API](https://img.shields.io/badge/NVIDIA%20API-Nemotron%20%2F%20Qwen-76B900.svg)](https://build.nvidia.com)

**Solo documentación** — este repositorio contiene docs, diagramas de arquitectura, y configs de despliegue sanitizadas para el servicio Open Design que corre en el servidor home lab. La UI web real de Kimi Code (`open-design-kimi`) es una imagen de contenedor de terceros.

---

## 🎯 Qué es Open Design

**Open Design** es una interfaz web auto-hospedada para **Kimi Code** (agente de coding de Moonshot AI), accesible via navegador en el puerto 7456. Proporciona:

- **IDE basado en web** — edición de código, terminal, explorador de archivos en el navegador
- **Soporte multi-agente** — Kimi, OpenCode, Claude, Codex, binarios opencode-container montados
- **Modelos NVIDIA Nemotron/Qwen** — via NVIDIA API key para inferencia free-tier
- **Workspace persistente** — datos almacenados en `/home/<user>/docker/open-design/data`
- **Proxy reverso** — nginx termina TLS, inyecta token Bearer de auth

> ⚠️ **Este repo es solo documentación.** El servicio real corre como contenedores Docker (`open-design-kimi:latest` + `nginx:alpine`) en el servidor home lab. El código fuente de Kimi Code es upstream (MoonshotAI).

---

## 🏗 Arquitectura

```mermaid
flowchart LR
    subgraph Browser["🌐 Navegador"]
        UI["Kimi Code Web UI\nPuerto 7456 (nginx)"]
    end

    subgraph Proxy["🔀 nginx (open-design-nginx)"]
        NGINX["Terminación TLS\nInyección token Bearer\nProxy WebSocket\nProxy a open-design:7456"]
    end

    subgraph App["⚡ open-design (open-design-kimi:latest)"]
        KIMI["Kimi Code Server\nPuerto 7456 (interno)"]
        BINS["Binarios montados:\n• kimi (Kimi Code CLI)\n• opencode (OpenCode CLI)\n• claude (Claude Code)\n• codex (OpenAI Codex)\n• npm-global (herramientas Node)"]
        CONFIG["Configs montadas:\n• .kimi-code\n• .opencode\n• .claude\n• .codex\n• .opencode-container"]
    end

    subgraph Secrets["🔐 Secretos (env vars)"]
        TOKEN["OD_API_TOKEN\n(nginx inyecta)"]
        NVIDIA["NVIDIA_API_KEY\n(Nemotron/Qwen)"]
    end

    subgraph Data["💾 Almacenamiento Persistente"]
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

**Flujo de datos:**
1. Navegador → `https://server:7456` → nginx (puerto 7456)
2. nginx inyecta header `Authorization: Bearer ${OD_API_TOKEN}` → proxia a `open-design:7456`
3. Kimi Code sirve UI web (React/Vue SPA) + WebSocket para terminal
4. Usuario codea en navegador → Kimi spawnea agentes (kimi, opencode, claude, codex) via binarios montados
5. Workspace persiste en `/app/.od` (montado desde host `/home/<user>/docker/open-design/data`)

---

## 📦 Stack Tecnológico

| Capa | Tecnología | Propósito |
|------|------------|-----------|
| **Web UI** | Kimi Code (MoonshotAI) | Agente de coding basado en navegador |
| **Proxy Reverso** | nginx:alpine | TLS, inyección auth, proxy WebSocket |
| **Runtime Contenedor** | Docker Compose | Orquestación multi-contenedor |
| **Auth** | Bearer token (OD_API_TOKEN) | Inyectado por nginx, validado por Kimi |
| **Proveedor LLM** | NVIDIA API (Nemotron 3 Ultra, Qwen 4 35B) | Inferencia free-tier via API key |
| **Herramientas Montadas** | kimi, opencode, claude, codex, npm | CLIs de agentes disponibles en contenedor |
| **Datos Persistentes** | Bind mount `/data` → `/app/.od` | Workspace sobrevive reinicios |
| **Red** | Bridge custom `open-design-net` | Aislado de otros stacks |
| **Licencia** | **AGPL-3.0** (esta documentación) | Copyleft para uso en red |

---

## 🚀 Despliegue (sanitizado)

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
      OD_ALLOWED_ORIGINS: ""  # comma-separated, o vacío para todos
      OD_PORT: 7456
      OD_WEB_PORT: 7456
      OD_API_TOKEN: ${OD_API_TOKEN}           # SET IN .env
      OD_CODEX_SANDBOX: ""                    # opcional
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
# Requeridos
OD_API_TOKEN=your-secure-random-token-here
NVIDIA_API_KEY=nvapi-xxxxxxxxxxxxxxxxxxxxxxxx

# Rutas en host (ajustar a tu servidor)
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

### Desplegar

```bash
# 1. Clonar y configurar
git clone https://github.com/MihaiGabrielLaudoiu/open-design-docs.git
cd open-design-docs
cp .env.example .env
# Editar .env con tus tokens y rutas de host

# 2. Crear directorio data
mkdir -p data

# 3. Build/pull imágenes
docker compose pull

# 4. Lanzar
docker compose up -d

# 5. Acceder en http://SERVER_IP:7456
```

---

## 🖼 Capturas (desde servidor en producción)

| Kimi Code Web UI — Dashboard |
|:----------------------------:|
| ![Open Design Dashboard](docs/screenshots/open-design-dashboard.png) |

> Capturada a 1440×900 desde servidor real (puerto 7456). Ver `docs/screenshots/` para PNG a tamaño completo.

---

## 🔒 Notas de Seguridad

- **Token Bearer en nginx** — `OD_API_TOKEN` inyectado por nginx, nunca expuesto al navegador
- **NVIDIA API key** — solo dentro del env del contenedor, no en logs ni cliente
- **Montajes solo-lectura** — binarios CLI y configs montados `:ro`
- **No-new-privileges** — contenedor no puede escalar privilegios
- **Límite memoria** — 2GB máx (previene OOM)
- **Red aislada** — bridge `open-design-net`, sin acceso externo salvo via nginx
- **Certs SSL montados** — CA certs del sistema para HTTPS saliente (NVIDIA API)
- **AGPL-3.0** — esta documentación; Kimi Code upstream tiene su propia licencia

---

## 📁 Estructura del Repositorio

```
open-design-docs/
├── docker-compose.example.yml    # Compose sanitizado (usar con .env)
├── .env.example                  # Solo placeholders
├── nginx/
│   └── default.conf              # Config nginx (token inyectado)
├── docs/
│   └── screenshots/
│       └── open-design-dashboard.png
├── LICENSE                       # AGPL-3.0
├── README.md                     # Este archivo (EN)
└── README.es.md                  # Versión en español
```

---

## 📄 Licencia

**GNU Affero General Public License v3.0 (AGPL-3.0)** — para esta documentación.

Ver [LICENSE](LICENSE) para texto completo. La imagen de contenedor Kimi Code (`open-design-kimi`) es un binario de terceros con su propia licencia (MoonshotAI).

---

## 👤 Contacto

Mihai Gabriel Laudoiu — github.com/MihaiGabrielLaudoiu

---

## 📅 Origen

- **Inicio:** Noviembre 2026
- **Servidor:** 192.0.2.10 (home lab)
- **Estado:** Corriendo en producción (puerto 7456, nginx + open-design-kimi)

---

## Selector

[English](README.md) | [Español](README.es.md)
