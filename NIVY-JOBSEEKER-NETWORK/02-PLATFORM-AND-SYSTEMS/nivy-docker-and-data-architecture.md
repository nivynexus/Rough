# NIVY Docker and Data Architecture (Local → VPS)

**Context:** Windows 11 · ~8 GB RAM · all apps in Docker via WSL2  
**Status:** Installation blueprint V1.0 — implement in phases; do not start every service at once.

---

## Design decisions

- One PostgreSQL server; separate databases per app.
- Start with **PostgreSQL + Baserow + n8n** only.
- Baserow owns its schema — do not create custom SQL tables inside the Baserow DB.
- Content calendar can live inside Baserow at first (skip Vikunja until needed).
- Public webhooks and production HTTPS belong on a VPS later.

---

## Core stack (priority)

| Tool | Role | Priority |
|---|---|---|
| Docker Compose | Run services | Required |
| PostgreSQL | Shared DB server | Required |
| Baserow | Applicants, members, jobs, content tables | Required |
| n8n | Automation and integrations | Required |
| Chatwoot | Central inbox (email, WhatsApp official API, etc.) | Phase 2+ |
| listmonk | Email campaigns | Later |
| Postiz | Social scheduling/publishing | Later |
| MinIO | File/media storage | Later |
| Moodle | Courses/LMS | Later |
| Caddy | Domain + HTTPS | VPS |

---

## Databases (initial)

| Database | User | Purpose |
|---|---|---|
| `baserow` | baserow_user | Baserow application data |
| `n8n` | n8n_user | Workflows and credentials |

Add `listmonk`, `chatwoot`, etc. only when those services are installed.

---

## Suggested Baserow business tables (inside Baserow UI)

Applicants · Members · Jobs · Job Applications · Skills · Training Programs · Business Contacts · Communication Consent · Content Library · Content Calendar · Content Categories · Publishing Records · Follow-up Records

Use linked records and status fields. Manage structure in Baserow, not raw SQL.

---

## Folder layout (WSL)

```text
nivy-system/
├── docker-compose.yml
├── .env
├── postgres/init/01-create-databases.sql
├── postgres/backups/
├── baserow/
├── n8n/
├── listmonk/
├── vikunja/
├── postiz/
├── storage/{documents,images,videos}/
└── logs/
```

---

## Install order

1. Docker Desktop + WSL2 + project folders  
2. PostgreSQL  
3. Baserow (prefer official image; external Postgres; internal Redis OK at start)  
4. n8n  
5. Chatwoot / listmonk / Postiz / others one at a time  

---

## 8 GB RAM guidance

- Cap Docker memory roughly 4–5 GB initially.
- Run only core services during development.
- Stop unused containers.
- Expect Windows + Docker overhead; heavy stacks need a VPS.

---

## Local ports (typical)

| App | URL |
|---|---|
| Baserow | http://localhost:8080 |
| n8n | http://localhost:5678 |
| PostgreSQL | internal only |

Do not expose Postgres to the public internet.

---

## Backup and secrets

- Daily Postgres dumps to `postgres/backups/`
- Secrets only in `.env` (never commit real secrets)
- Persistent Docker volumes for data

---

## Roadmap phases (tech)

| Phase | Deliverable |
|---|---|
| 1 | Docker + PostgreSQL + Baserow |
| 2 | n8n + Google Forms/Sheets → Baserow |
| 3 | Email automation + listmonk |
| 4 | Content calendar + publishing tools |
| 5 | Chatwoot + official WhatsApp API |
| 6 | VPS + domain + HTTPS |

Next practical files to add when implementing: `docker-compose.yml`, `.env.example`, `01-create-databases.sql`.
