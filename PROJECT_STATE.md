# PROJECT_STATE.md

> **Single Source of Truth** - Diese Datei definiert den aktuellen Stand des Projekts.

**Letzte Aktualisierung:** 2026-01-23
**Version:** 0.1.0

---

## 1. Projekt-Ziel

Ein MCP Server, der Lead Builder und Cloud Agents Funktionen als Tools fuer AI-Clients verfuegbar macht, inkl. Ops-Aufgaben (Health, Logs, Deploy, Read-Only DB).

---

## 2. Scope

### MVP (Phase 1)
- [x] MCP Tools fuer Lead Builder (Campaigns, Leads, Communications, Housing, Candidates, Relocation, Deals)
- [x] MCP Tools fuer Cloud Agents (Chat, Agents Status, Tasks)
- [x] Brain Tools (Ingest, Search, Stats)
- [x] Ops Tools (Health, PM2, Logs, Server Stats, DB Query read-only)

### Phase 2 (Spaeter)
- [ ] MCP Tool-Paritaet mit allen Lead Builder Endpoints
- [ ] Formalisierte Auth-Story fuer MCP Clients
- [ ] End-to-end Tests fuer zentrale Tools

### Out of Scope
- UI/Frontend Entwicklung
- Aenderung der Backend- oder DB-Contracts

---

## 3. Tech-Stack Entscheidungen

| Bereich | Entscheidung | Begruendung |
|---------|--------------|------------|
| **Deployment** | Node Service (TBD) | MCP Server laeuft als Prozess |
| **Database** | None (remote sqlite read-only) | Zugriff via SSH + sqlite3 |
| **Auth** | Token pass-through | CA/Brain nutzt Bearer Token |
| **UI** | None | MCP-only |
| **Sprache** | TypeScript (Node.js) | MCP SDK + zod |

---

## 4. Freeze (NICHT aendern ohne Genehmigung)

Diese Entscheidungen sind eingefroren und duerfen NUR mit expliziter Genehmigung (`AENDERUNG ERLAUBT: ...`) geaendert werden:

- API-Pfade & Namen → `CONTRACTS/api_contract.md`
- DB-Tabellen/Felder → `CONTRACTS/data_contract.md`
- Auth-Mechanismus fuer produktive Tools
- Core Tool-Namen (lb_*, ca_*, brain_*, audit_*, ops_*)

---

## 5. Aktueller Stand

| Komponente | Status | Notizen |
|------------|--------|---------|
| **Repo** | erstellt | MCP Server in `mcp/src/server.ts` |
| **Backend** | complete | Lead Builder extern |
| **Frontend** | – | nicht vorgesehen |
| **Database** | schema | remote sqlite (read-only) |
| **Auth** | implementiert | CA/Brain via Bearer Token |
| **Tests** | – | noch keine MCP Tests |
| **Docs** | partial | PROJECT_BRIEF + Runbook |
| **Deployment** | – | Host/Service noch offen |

---

## 6. Naechster Step

> Aktueller Runbook-Step: **Step 1**

**Was jetzt zu tun ist:**
1. Env Variablen in `.env.example` fuer MCP dokumentieren
2. Minimal-Tests fuer `lb_health`, `ca_health`, `brain_search` anlegen

---

## 7. Offene Fragen

| # | Frage | Status | Antwort |
|---|-------|--------|---------|
| 1 | Wo laeuft der MCP Server (Host/Service)? | offen | TBD |
| 2 | Welche Tokens werden fuer Brain/Audit genutzt? | offen | TBD |
| 3 | Gibt es Rate Limits fuer MCP Calls? | offen | TBD |

---

## 8. Risiken

| Risiko | Severity | Mitigation |
|--------|----------|------------|
| SSH Zugriff wird missbraucht | high | Key-Management, audit, least-privilege |
| Read-only DB Query wird missbraucht | medium | SELECT-only enforced |
| Hardcoded Base URLs | medium | Konfig via ENV |

---

## 9. Team & Kontakt

| Rolle | Name | Kontakt |
|-------|------|---------|
| **Owner** | TBD | TBD |
| **Dev** | TBD | TBD |

---

## Changelog

| Datum | Aenderung | Autor |
|-------|----------|-------|
| 2026-01-23 | Initialer Projektstand aus JSON Sessions | assistant |
