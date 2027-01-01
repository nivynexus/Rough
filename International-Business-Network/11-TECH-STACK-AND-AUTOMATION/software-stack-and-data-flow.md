# Software Stack, Community and Project Portal

## Starting principle
Do not deploy Odoo, a full CRM, or a large automation stack at launch. Start with one community hub, existing communication channels, simple forms, and a self-hosted open-source website/project board. Add software only when real activity creates a clear need.

## Phase 1 — Lean launch stack

| Layer | Starting tool | Role | Status |
|---|---|---|---|
| Main website + project portal | WordPress (self-hosted) | Public website, landing pages, project/tender listings | Recommended starting point |
| Project listing engine | WP Job Manager (free core plugin) | Submit, manage, search and filter listings | MVP candidate; configure for business projects |
| Community hub | Skool or Circle | Member space, discussions, announcements, learning/resources, events | Choose one after trial; Skool is the simple pilot option |
| Public reach | LinkedIn, Facebook, Instagram, YouTube | Awareness, credibility, audience acquisition | Use existing channels |
| Direct communication | WhatsApp Business, WhatsApp Channel, Telegram, email | Enquiries, opt-in updates, follow-up | Use with consent and channel rules |
| Forms | Google Forms initially; WordPress forms later | Business, partner, ambassador and project intake | Keep forms separate by intent |
| Meetings | Zoom or Google Meet | Introductions, webinars, qualification calls | Use existing account |
| Shared documents | Google Drive / controlled workspace | Templates, internal documents, restricted project files | Access-controlled |
| Lightweight tracking | Google Sheets initially | Lead register, project status, follow-up date, referral source | Temporary operational tracker |

Avoid running multiple community platforms at once. Pick one member hub and keep external channels as acquisition/notification routes, not duplicate knowledge bases.

## Community platform decision
- **Skool:** simple all-in-one community, classroom/resources and events experience; suitable for a quick pilot if its current pricing, features, export options and member access model fit.
- **Circle:** another polished community option; compare its current plan limits and pricing before committing.
- **Telegram / WhatsApp:** useful for opt-in announcements and quick communication, but not the main structured knowledge base or confidential project-management system.
- **Facebook / LinkedIn Groups:** useful for discovery and public discussion; do not rely on them as the only member database or project record.

Pilot one community hub with a small founding cohort. Define separate spaces/categories for announcements, business introductions, collaboration requests, learning/events, and approved opportunities. Keep confidential project documents outside open groups.

## Project and tender portal — recommended MVP
Use **WordPress + WP Job Manager free core** as the first portal candidate. It provides searchable/filterable listings, front-end listing submission and management, individual listing pages, categories/locations, and application links or email routing. It is a job-board engine, so configure the listing language and fields for business projects, outsourcing requirements and partner requests. See the separate platform evaluation document before final installation.

Suggested listing types:
1. Business project / client requirement
2. Outsourcing / white-label requirement
3. Delivery partner capability / service listing (only if useful)
4. Collaboration / referral opportunity
5. Tender / Request for Proposal (RFP)

Suggested fields: title, category, country, buyer type, scope summary, required services, budget range and currency (optional/public or private), deadline, delivery timeline, eligibility, required evidence, response method, confidentiality level, contact owner, status, attachments, and terms/disclaimer.

Suggested workflow:
Draft submitted → admin review → approved/published → interested business submits response or proposal → admin checks completeness/eligibility → client/Opportunity Desk shortlists → private introduction → scope and commercial terms agreed → delivery tracking outside public listing → closed / awarded / cancelled.

Do not publish sensitive client information, personal contact details, or confidential tender attachments publicly. Use private forms or controlled document access for responses. Verify the buyer's authority and the opportunity before publication.

## What the MVP does NOT provide automatically
WP Job Manager core is not a full procurement/tender management suite. Do not assume it provides sealed bids, bid encryption, complex evaluation scoring, reverse auctions, contract lifecycle, escrow, dispute resolution, or supplier due diligence. Some advanced application/listing functions may require paid extensions or custom development. Initially route responses to a controlled email/form and manage review in a restricted Sheet.

## Later-stage options
- **OpenProcurement:** specialist open-source e-procurement toolkit for structured procurement and auction workflows. Powerful but much heavier than a simple community project board; evaluate only if Nivy truly needs formal tender procedures, bid stages, auctions and procurement-grade auditability.
- **Mercur:** open-source multi-vendor marketplace foundation; more commerce/vendor-catalog oriented than project tendering. Consider only if Nivy later needs a custom vendor marketplace with listings, offers and transaction logic.
- **Custom portal:** consider only after validating regular project submissions, responses, matching and moderation workload. Build on a maintainable stack and PostgreSQL if requirements justify it.

## Phase 2 — Add tools only when needed
| Need / trigger | Add later | Purpose |
|---|---|---|
| Lead volume and multiple owners become hard to track | CRM (evaluate Odoo or lighter alternatives) | Company/contact history and pipelines |
| Repetitive form-to-sheet/email tasks | Activepieces or n8n | Workflow automation |
| Many channels need one support inbox | Chatwoot | Unified conversations and assignment |
| Member permissions and structured learning need more control | Community platform upgrade or self-hosted community evaluation | Member experience |
| Project responses become too numerous for manual review | Portal application workflow / custom module | Proposals, shortlists, statuses |
| Formal competitive procurement/auction is required | OpenProcurement evaluation | Procurement process engine |

## Simple data flow at launch
LinkedIn / Facebook / YouTube / referrals / email
→ relevant landing page or community invitation
→ Google Form / website form
→ Google Sheet (restricted access) + notification email
→ human review and follow-up
→ approved member invited to one community hub
→ genuine project posted on WordPress portal
→ responses received through controlled form/email
→ qualification and matching
→ written project scope, commercial agreement and delivery
→ outcome and revenue recorded.

## Minimum operational controls
- One unique record ID for every business, member and project.
- Record source/campaign/referrer, country, timezone, contact preference and consent.
- Assign an owner and next follow-up date to every active enquiry.
- Separate public listing information from confidential client/project data.
- Manually approve projects, business profiles and partner claims before publication.
- Keep opt-out and deletion requests visible to the team.
- Use MFA, role-based access, backups and restore tests; never commit passwords, API keys or private documents to GitHub.
- Track opportunity value separately from contracted value, delivered value and collected revenue.

## Hardware and deployment
For Windows 11 with 8 GB RAM, avoid self-hosting many heavy services simultaneously. Start with a managed WordPress host or a lightweight Docker Compose WordPress deployment only if setup/maintenance is comfortable. Back up database and uploads externally. Keep community hosting separate from the website unless a tested integration justifies combining them.

## Decision gates
Before selecting Skool/Circle, confirm pricing, member limits, export/data portability, moderation, events, course/resource features and payment requirements. Before launching WordPress project listings, test guest/member submission, moderation, spam protection, application routing, file permissions, mobile display, backups and email delivery.