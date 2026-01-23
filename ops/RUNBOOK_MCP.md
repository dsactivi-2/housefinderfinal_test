# RUNBOOK: Lead AI Housefinder MCP

> Vollstaendiges Runbook, um den MCP Server von 0 bis Production aufzubauen und zu betreiben.

---

## 0. Pflichtlektuere (bevor Start)

- `ops/POLICY.md`
- `MASTER_RUNBOOK.md`
- `capabilities.yml`
- `PRODUCTION_CHECKLIST.md`
- `CONTRACTS/api_contract.md`
- `CONTRACTS/data_contract.md`

---

## 1. Ziel und Scope (festschreiben)

Ziel: MCP Server, der Lead Builder und Cloud Agents Funktionen als Tools fuer AI-Clients bereitstellt, inkl. Ops-Aufgaben.

Nicht erlaubt ohne Freigabe:
- Contract-Aenderungen an API/DB
- Tool-Namen-Aenderungen
- Zugriff auf Schreiboperationen in DB (nur SELECT)

Dokumente, die aktualisiert werden muessen:
- `docs/PROJECT_BRIEF.md`
- `PROJECT_STATE.md`

---

## 2. Repo Bootstrapping (falls neu)

Pflichtdateien pruefen:
- `.env.example` (keine Secrets)
- `README.md`
- `PROJECT_STATE.md`
- `docs/PROJECT_BRIEF.md`
- `ops/POLICY.md`
- `PRODUCTION_CHECKLIST.md`
- `capabilities.yml`

---

## 3. Architektur und Komponenten

Komponenten:
- MCP Server: `mcp/src/server.ts`
- Lead Builder Backend: HTTP + SSH (remote)
- Cloud Agents Backend: HTTP + SSH (remote)

MCP Transport:
- stdio (MCP SDK)

---

## 4. Konfiguration (ENV)

Pflichtvariablen:
| Variable | Zweck |
|----------|------|
| `LB_BACKEND_BASE` | Lead Builder Backend Base URL |
| `LB_SSH_HOST` | SSH Host fuer Lead Builder |
| `CA_BACKEND_BASE` | Cloud Agents Backend Base URL |
| `CA_SSH_HOST` | SSH Host fuer Cloud Agents |
| `SSH_KEY` | Pfad zum SSH Key |

Optional:
- `LOG_LEVEL` (falls Logging erweitert wird)

`.env.example` muss alle Variablen enthalten (ohne echte Werte).

---

## 4.1 Security & Secrets (Pflicht)

- SSH Key nur als Dateipfad in `SSH_KEY`, niemals im Repo
- Keys regelmaessig rotieren (z.B. alle 90 Tage)
- SSH User mit least-privilege (nur notwendige Rechte)
- Host Allow-List: nur `LB_SSH_HOST` und `CA_SSH_HOST`
- Tokens (Brain/Audit) nie loggen oder speichern
- Zugriff auf Deploy/DB Tools nur fuer Admins
- MCP fuehrt keine direkten DB-Writes aus (nur SELECT)
- Alle Writes (z.B. Leads erstellen) laufen ueber Backend-API Tools

---

## 5. Tool Inventar (Soll-Zustand)

### Lead Builder Tools (lb_*)
- Health, PM2, Logs, Deploy, Stats
- Campaigns, Leads, Communications, Sources, Templates
- Vermieter, Housing, Candidates, Relocation, Negotiations, Deals
- Agent: Search Housing, Trigger Call
- Read-Only DB Query

### Cloud Agents Tools (ca_*)
- Health, PM2, Logs, Deploy, Server Stats
- Agents Status, Tasks List
- Read-Only DB Query

### Brain Tools
- Ingest Text, Search, Stats (Bearer Token)

### Audit/Ops
- Audit Events List (Bearer Token)
- Ops Events, Ops Stats

Wenn ein Tool fehlt:
1. In `mcp/src/server.ts` ergaenzen
2. Tool in Doku aufnehmen
3. Minimal-Test ergaenzen

---

## 5.1 Rate-Limits, Timeouts, Retries

- Default HTTP Timeout: 10s
- Default SSH Timeout: 30s
- Retries: max 2 bei transienten Fehlern (HTTP 502/503/504)
- Rate-Limit (MCP): 60 req/min pro Client (Empfehlung)
- Tool-spezifische Limits dokumentieren (z.B. Deploy max 3/h)

---

## 6. Implementierung (MCP Server)

### 6.1 Struktur
- `mcp/src/server.ts` definiert alle Tools
- Helper:
  - `sshExec()` fuer SSH Kommandos
  - `httpJson()` fuer HTTP Calls

### 6.2 Sicherheitsregeln
- DB Queries nur `SELECT`
- Keine Secrets ins Logging
- Keine Shell Injection (Command Escaping)

### 6.3 Fehlerhandling
- Alle Tool Calls geben strukturierte JSON Ergebnisse zurueck
- Fehlertext ohne sensitive Daten

---

## 6.4 Observability

- Strukturierte Logs (JSON) in Production
- Correlation ID pro Tool-Call (Header/Request ID)
- Audit-Trail fuer kritische Tools (Deploy, DB Query, SSH)

---

## 6.5 Access Policy (Prod)

| Tool-Gruppe | Wer darf | Hinweis |
|-------------|----------|--------|
| Health/Logs/Stats | Ops | read-only |
| Deploy | Admin/Ops | Freigabe erforderlich |
| DB Query | Admin | nur SELECT |
| Brain/Audit | Admin | Token erforderlich |

---

## 7. Tests (Pflicht)

Minimaler Testumfang:
- `lb_health` returns ok
- `ca_health` returns ok
- `brain_search` valid response with token
- `lb_db_query` rejects non-SELECT

Testarten:
- Unit Tests fuer Helper Funktionen
- HTTP Tests fuer wichtige Tools

Tests dokumentieren in `capabilities.yml` (pro Funktion).

---

## 7.1 Testplan pro Tool (Beispiel)

Jedes Tool braucht:
- Happy Path (200/ok)
- Edge Case (leere Daten, limit=0)
- Failure Case (Timeout/Unauthorized)

Beispiel Payloads:
- `lb_health`: `{ "baseUrl": "http://..." }`
- `ca_health`: `{ "baseUrl": "http://..." }`
- `brain_search`: `{ "token": "JWT...", "query": "example" }`
- `lb_db_query`: `{ "query": "SELECT 1" }`

---

## 8. Lokaler Start (Dev)

```
cd mcp
npm install
npx tsx src/server.ts
```

Smoke Tests:
- `lb_health`
- `ca_health`

---

## 9. Production Setup

### 9.1 Prozessmanager
Empfohlen: pm2 oder systemd.

Beispiel (pm2):
```
pm2 start "npx tsx src/server.ts" --name lead-ai-housefinder-mcp
pm2 save
```

### 9.2 Monitoring
- Health Checks regelmaessig pruefen
- Log Rotation aktivieren
- Alerting bei Fehlern

---

## 10. CI/CD (Empfohlen)

- Lint Gate (z.B. `npm run lint`)
- Tests Gate (z.B. `npm test`)
- Build Gate (falls vorhanden)
- Smoke Test gegen `/health` der Backends

---

## 11. Release & Versioning

- SemVer (MAJOR.MINOR.PATCH) fuer MCP Server
- Releases taggen (`vX.Y.Z`) und Changelog pflegen
- Release Notes mit Breaking Changes

---

## 12. SLOs/SLAs

- Availability Ziel (z.B. 99.5%)
- P95 Latenz Ziel fuer Tool Calls (z.B. 2s)
- Error Budget dokumentieren und tracken

---

## 13. Concurrency & Capacity

- Max. parallele SSH Calls (z.B. 5)
- Max. parallele HTTP Calls (z.B. 20)
- Backoff/Queueing bei Lastspitzen

---

## 14. Config Source of Truth

- Prod-ENVs in Secret Manager oder CI Secrets
- Aenderungen nur via Pull Request + Review
- Keine Secrets in Docs oder Repo

---

## 15. Security Reviews

- Dependency Scans (monatlich)
- SAST/Lint Security Checks (pro Release)
- Review der SSH/Token Policies (quartalsweise)

---

## 16. Rollback

### Lead Builder
- Letztes Release per `git checkout <tag>` auf Server
- `pm2 restart` des betroffenen Service

### Cloud Agents
- Gleiches Vorgehen wie Lead Builder

Rollback dokumentieren:
- Zeit, Version, Grund, Ergebnis

---

## 17. Backup/Restore (Backends)

> Obwohl der MCP selbst read-only ist, muessen Backup/Restore-Prozesse fuer die Backends dokumentiert sein.

Backup:
- Lead Builder DB regelmaessig sichern (Snapshot/SQL Dump)
- Cloud Agents DB regelmaessig sichern
- Backups versionieren und pruefen

Restore:
1. Betroffene Umgebung identifizieren
2. Letztes gueltiges Backup auswaehlen
3. DB restore ausfuehren
4. Service neu starten
5. Smoke Checks (Health + Stichproben via `lb_db_query`/`ca_db_query`)

---

## 18. Operations

### Health Checks
- `lb_health`
- `ca_health`

### Logs & Status
- `lb_pm2_status`, `lb_pm2_logs`
- `ca_pm2_status`, `ca_pm2_logs`
- `lb_server_stats`, `ca_server_stats`

### Deployments
- Lead Builder: `lb_deploy`
- Cloud Agents: `ca_deploy`

### Read-Only DB
- `lb_db_query`
- `ca_db_query`

---

## 19. Incident Ablauf (Kurz)

1. Health Checks ausfuehren
2. PM2 Status pruefen
3. Logs sammeln (Errors zuerst)
4. Server Stats pruefen (Disk/CPU/RAM)
5. Bei Bedarf: Deploy oder Restart ausloesen
6. Findings dokumentieren (Zeitpunkt, Tool Output, naechste Schritte)

---

## 20. Production Checklist (Auszug)

- [ ] Alle Tools vorhanden und dokumentiert
- [ ] .env.example vollstaendig
- [ ] Read-only DB Query enforced
- [ ] Health/Logs/Deploy funktionieren
- [ ] Tests gruen
- [ ] Secrets nicht im Repo

---

## 21. UI/UX + Frontend ↔ Backend Verbindung

> Optional, falls eine UI fuer die MCP Tools oder das Lead Builder System existiert.

### UI/UX Scope
- UI zeigt MCP Tool-Katalog, Parameter und Beispielaufrufe
- States: loading, empty, error, success
- Role-based access fuer sensitive Tools (Deploy, DB Query)

### Frontend ↔ Backend Contracts
- API Pfade aus `CONTRACTS/api_contract.md`
- Request/Response Felder muessen exakt matchen
- Keine stillen Aenderungen

### Swagger/OpenAPI
- OpenAPI 3.x Spezifikation gepflegt
- `/api-docs` erreichbar
- Auth Scheme dokumentiert (Bearer)
- Beispiele fuer Requests/Responses vorhanden

### Design/UX Assets
- Grundlayout und Komponenten in `docs/ARCHITECTURE.md` oder Design-Doku festhalten
- Screenshots in `guides/assets/` ablegen (falls UI vorhanden)

---

## 22. Contract Verification (Pflicht bei UI)

- Frontend API Calls gegen `CONTRACTS/api_contract.md` pruefen
- Backend Routes gegen `CONTRACTS/api_contract.md` pruefen
- Datenfelder Frontend ↔ Backend ↔ DB matchen

Pruefung: `docs/CONTRACT_VERIFICATION.md`
