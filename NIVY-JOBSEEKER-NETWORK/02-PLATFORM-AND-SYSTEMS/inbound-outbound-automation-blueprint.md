# Inbound and Outbound Automation Blueprint

**Status:** Architecture V1.0 for jobseeker + community operations  
**Automation hub:** n8n  
**Master CRM data:** Baserow (contacts, leads, consent, status)  
**Conversations:** Chatwoot

---

## A. Inbound system (messages and leads)

**Channels in:** Email, WhatsApp (official Meta Cloud API), Telegram, web chat, other connected inboxes  

**Flow:**

1. Message arrives in **Chatwoot** (central inbox).
2. **n8n + AI** (external API initially): classify intent, draft reply, route to human when needed.
3. Contact upserted in **Baserow CRM** (name, phone, email, source, interest, consent, status).
4. Nurture via email / official WhatsApp templates / SMS where consent exists.
5. Move suitable people toward **community** then optional **course/training** paths.

**Human remains responsible for** sensitive decisions, selection, and high-stakes replies.

---

## B. Outbound and marketing system

1. **Content library** in Baserow + file storage  
2. **Content calendar** (topics, dates, platforms, status)  
3. **AI + n8n** for drafting and repurposing (human approval before publish)  
4. **Postiz** (or equivalent) for scheduling on supported networks  
5. Engagement returns as inbound → Chatwoot → CRM  

Separate path: CRM segments → campaigns (listmonk / WhatsApp templates) → replies back into Chatwoot.

---

## C. Course / training sales path (optional later)

Interested leads in CRM → consented promotion → course site/LMS (e.g. Moodle) → payment (e.g. Razorpay) → enrollment → progress tracking.

No automatic aggressive selling without consent and clear offers.

---

## D. Software map

| Software | Role |
|---|---|
| Chatwoot | Omnichannel inbox |
| n8n | Workflows and sync |
| Baserow | CRM and operational tables |
| PostgreSQL | Databases |
| listmonk | Email campaigns |
| Postiz | Social scheduling |
| Moodle | LMS (later) |
| MinIO | Media/files (later) |
| Docker | Hosting stack |

---

## E. WhatsApp rules

- Use **Meta official Cloud API** only (no unofficial WhatsApp Web automation).
- Respect opt-in, template rules, and the customer-care window.
- Chatwoot handles threads; Baserow holds the durable CRM record; n8n syncs.

---

## F. Abuse and risk controls

Watch for: fake applicants, fake jobs, bulk messaging without consent, data leaks, wrong status changes, bad automated sends, credential leaks.

Controls: role-based access, consent fields, duplicate checks, approval before bulk send, audit logs, backups, strong secrets management.

---

## G. What to run first on 8 GB RAM

Chatwoot + PostgreSQL + Baserow + n8n only when needed. Add Postiz, listmonk, Moodle later or on a VPS.
