# PROJECT_BRIEF: Lead AI Housefinder MCP

> MCP server that exposes Lead Builder and Cloud Agents operations to AI clients.

## 1. Projekt-Uebersicht

| Feld | Wert |
|------|------|
| **Name** | Lead AI Housefinder MCP |
| **Owner** | TBD |
| **Status** | active |
| **Criticality** | HIGH |
| **Start** | 2026-01-18 |
| **MVP Target** | TBD |

## 2. Zweck

Dieses Projekt stellt MCP-Tools bereit, um:
- Lead Builder Workflows (Campaigns, Leads, Communications, Housing, Candidates, Relocation) per Tool aufzurufen
- Ops-Aufgaben (Health, Logs, Deploy, Server Stats, DB Read-Only) remote zu steuern
- Cloud Agents Funktionen (Chat, Tasks, Brain, Audit/Ops) an AI-Clients anzubinden

## 3. Architektur

### Komponenten
```
lead-ai-housefinder-mcp/
├── mcp/
│   └── src/server.ts        # MCP Server
├── backend/                 # Lead Builder Backend (separat betrieben)
└── cloud-agents/            # Cloud Agents Backend (separat betrieben)
```

### Tech Stack
| Komponente | Technologie |
|------------|-------------|
| **MCP Server** | Node.js, TypeScript |
| **SDK** | @modelcontextprotocol/sdk |
| **Validation** | zod |
| **Transport** | stdio |
| **Ops** | SSH + HTTP |

### Architektur-Diagramm
```
AI Client → MCP Server → Lead Builder Backend
                     → Cloud Agents Backend
                     → SSH (pm2, sqlite3)
```

## 4. Capabilities

Siehe: `mcp/src/server.ts` (Tool-Definitionen).

## 5. Endpoints (Backend-Aufrufe)

### Lead Builder Backend (LB)
- `/health`
- `/v1/dashboard/stats`
- `/v1/campaigns`, `/v1/campaigns/{id}/stats`
- `/v1/leads`
- `/v1/communications`
- `/v1/templates`
- `/v1/sources`
- `/v1/vermieter`
- `/v1/housing`
- `/v1/candidates`
- `/v1/relocation`
- `/v1/negotiations`
- `/v1/deals`
- `/v1/agents/search-housing`
- `/v1/agents/trigger-call`

### Cloud Agents Backend (CA)
- `/health`
- `/api/chat/send`
- `/api/agents/status`
- `/api/tasks`
- `/api/brain/ingest/text`
- `/api/brain/search`
- `/api/brain/stats`
- `/api/audit/events`

## 6. Abhaengigkeiten

### Externe Abhaengigkeiten
- Lead Builder Backend (HTTP + SSH)
- Cloud Agents Backend (HTTP + SSH)
- SSH Key mit Zugriff auf die Server
- Netzwerkzugriff auf die Base URLs

### Integrationen
- Lead Builder (via `LB_BACKEND_BASE` + `LB_SSH_HOST`)
- Cloud Agents (via `CA_BACKEND_BASE` + `CA_SSH_HOST`)

## 7. Deployment

| Environment | Host | Hinweis |
|-------------|------|--------|
| Development | lokal | MCP Server via `npx tsx src/server.ts` |
| Production | remote | MCP Server als Prozess/Service |

## 8. Kontakt

| Rolle | Name | Email |
|-------|------|-------|
| **Owner** | TBD | TBD |
| **Dev** | TBD | TBD |
