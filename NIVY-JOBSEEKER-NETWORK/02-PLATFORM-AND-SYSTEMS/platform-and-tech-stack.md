# Platform and Technology Architecture — Jobseeker Network

**Status:** Updated for Career & Placement operations (Architecture V1.0)  
**Related:** [nivy-docker-and-data-architecture.md](nivy-docker-and-data-architecture.md) · [inbound-outbound-automation-blueprint.md](inbound-outbound-automation-blueprint.md)

---

## Recommended stack (phased)

| Function | Preferred tool | Intended use | Phase |
|---|---|---|---|
| Database | PostgreSQL | Shared server; separate DB per app | 1 |
| Operational CRM / tables | Baserow | Applicants, members, jobs, content, consent | 1 |
| Automation | n8n | Forms → CRM, email, status, sync | 1–2 |
| Omnichannel inbox | Chatwoot | Email, official WhatsApp API, Telegram, web chat | 2+ |
| Email campaigns | listmonk | Newsletters and consented campaigns | 3 |
| Social scheduling | Postiz | Multi-platform publishing | 4 |
| File storage | MinIO or Drive (early) | Documents, media | 4 |
| LMS | Moodle | Courses (optional) | Later |
| Community discussion | WhatsApp Community + Channel | Member talk + announcements | Ongoing |
| Knowledge hub | Notion / site | Permanent guides and libraries | Ongoing |
| Payments | Razorpay (if courses sold) | Course fees | Later |
| Hosting | Docker Compose → VPS + Caddy | Local first, then production HTTPS | 1 → 6 |

Earlier Circle + Odoo direction remains relevant for **agency/freelancer professional networks**. For **jobseeker intake and CRM volume**, Baserow + n8n + Chatwoot is the active working direction.

---

## Data flow (jobseeker)

Google Forms / website / social → n8n → Baserow (applicant/member record) → status and follow-ups → Chatwoot conversations → consented email/WhatsApp → community invite → optional training/course path.

Outbound content: Content library → calendar → approval → Postiz/publish → engagement returns to Chatwoot/CRM.

---

## Minimum viable setup (8 GB RAM laptop)

1. PostgreSQL + Baserow + n8n  
2. Google Forms/Sheets integration via n8n  
3. WhatsApp Community for humans; automate only after consent and templates are ready  
4. Add Chatwoot when inbox volume justifies it  
5. Defer listmonk, Postiz, Moodle until core data flow works or move to VPS  

---

## WhatsApp policy

Use **Meta official Cloud API** only. No unofficial WhatsApp Web bots. Opt-in and template rules required for business-initiated messages.

---

## Claims and safety

Do not automate or publish guaranteed job/income claims. Keep human approval on bulk messaging and sensitive status changes.
