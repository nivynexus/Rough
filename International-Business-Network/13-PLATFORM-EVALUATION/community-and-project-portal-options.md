# Community and Open-Source Project Portal Options

## Executive recommendation

For Nivy's first launch, use **one simple hosted community hub (trial Skool and Circle, then choose one)** and **WordPress + WP Job Manager free core** for the public project/opportunity board. Keep intake and administration manual with Google Forms, restricted Google Sheets, email and controlled Drive folders. Do not start with Odoo.

This is a practical MVP, not the final enterprise architecture. Validate the workflows with real businesses before investing in a custom portal.

## 1. Community hub comparison

| Platform | Type | Best use | Considerations |
|---|---|---|---|
| Skool | Hosted proprietary SaaS | Fast setup for community, classroom/resources, discussions and events | Easy to start; check current plan cost, member limits, export/ownership and moderation options |
| Circle | Hosted proprietary SaaS | More structured branded community, spaces and events | Compare current plan limits, pricing, integrations and data export |
| Telegram | Messaging/community channel | Opt-in announcements and quick updates | Not ideal as the canonical business directory, structured learning library or confidential project workspace |
| WhatsApp Business / Channel | Messaging and opt-in broadcast | Direct support and important announcements | Not a complete community knowledge base; follow opt-in and platform messaging rules |
| Facebook / LinkedIn Groups | Social community/discovery | Public discussion and audience discovery | Platform-controlled reach and data; do not make them the only member record |

**Decision:** trial Skool and Circle with a small test group. Choose one, based on actual ease of use, cost, moderation, mobile experience, event/course needs, member limits and data portability. Do not run both as parallel official communities. Use Telegram/WhatsApp Channels as notification routes, not as the core record system.

Official sites: [Skool](https://www.skool.com/), [Circle](https://circle.so/).

## 2. Project / tender portal comparison

### A. WordPress + WP Job Manager — recommended MVP

- Open-source WordPress plugin; free core is GPLv3.
- Searchable and filterable listings.
- Front-end forms for users to submit and manage listings.
- Individual listing pages, categories and application links/email routing.
- Can be adapted from job listings to business project requirements, outsourcing requests and RFP summaries using suitable fields and templates.
- Familiar WordPress administration and broad hosting ecosystem.

**Limitations:** the free core is a job-board/listing tool, not a complete tender-management system. Do not assume encrypted/sealed bids, reverse auctions, formal evaluation scoring, contract lifecycle, escrow or dispute resolution. Some advanced application workflows are paid extensions or require customization. For the MVP, route responses to a controlled form/email and manage review manually.

Official sources: [WP Job Manager on WordPress.org](https://wordpress.org/plugins/wp-job-manager/), [source repository](https://github.com/Automattic/WP-Job-Manager).

### B. OpenProcurement — specialist future option, not the first launch choice

- Open-source e-procurement toolkit designed for goods/services procurement for public authorities and private entities.
- Includes procurement process/API components and auction modules; supports structured procurement data and competitive procedures.
- Better fit if Nivy later needs formal tender workflows, controlled bidding stages, evaluation and auctions.

**Limitations:** this is a procurement toolkit, not a simple plug-and-play community website. It requires technical implementation, frontend integration and process design. Its architecture and workflow are heavier than Nivy's initial project board. Evaluate only when real tender volume and governance requirements justify it.

Official sources: [OpenProcurement](https://openprocurement.io/en/), [GitHub organisation](https://github.com/openprocurement).

### C. Mercur — possible later marketplace foundation

- Open-source multi-vendor marketplace platform built on Medusa.
- Stronger fit for vendor onboarding, seller/vendor panels, product/service catalogues, offers and marketplace commerce logic.
- Could become relevant if Nivy evolves into a full business services marketplace with vendor listings and transactional workflows.

**Limitations:** it is commerce/vendor-marketplace oriented, not a ready-made tender/RFP and project bidding portal. It would need custom project/tender workflows. Not recommended as the first Nivy portal.

Official source: [Mercur GitHub repository](https://github.com/mercurjs/mercur).

### D. Getlancer / smaller GitHub freelance marketplace projects — do not select without a technical audit

Some projects advertise bidding, quote and freelancer marketplace features. However, code age, dependency health, license terms, security, documentation, maintenance and production readiness vary widely. In particular, legacy AngularJS stacks or dual/commercial licensing may create maintenance or legal issues. Treat these as research candidates, not ready-to-deploy recommendations.

## 3. Suggested Nivy portal design

Start with one WordPress website and add these public sections:

1. Browse Projects & Opportunities
2. Outsourcing / White-label Requirements
3. Business RFPs / Commercial Tenders
4. Partnership & Collaboration Requests
5. Submit a Project
6. Submit a Proposal / Register Interest

Recommended public listing fields:
- Project ID and title
- Category / required service
- Country and timezone
- Public scope summary and expected outcomes
- Budget range and currency (only if approved for disclosure)
- Deadline and expected start
- Eligibility / capability requirements
- Response method and status
- Public disclaimer and verification label

Keep buyer identity, contact details, detailed specifications, confidential files and submitted proposals private where appropriate.

## 4. Manual MVP workflow

1. Business submits a project using a private intake form.
2. Nivy checks the business identity, authority, scope, budget context, timeline and legitimacy.
3. Admin creates a public-safe listing in WordPress and assigns a unique project ID.
4. Interested businesses submit a response through a controlled form/email.
5. Nivy checks capability, evidence, conflicts and completeness.
6. Suitable parties are shortlisted and introduced only with consent.
7. The parties agree scope, price, milestones, confidentiality, payment and dispute terms in writing.
8. Nivy records status: Open → Reviewing → Shortlisted → In Discussion → Awarded / Closed / Cancelled.

For confidential or high-value projects, use invite-only circulation and private document access rather than a public listing.

## 5. Selection checklist before installation

### Community
- Current monthly/annual price and plan restrictions
- Member limits and admin/moderator seats
- Discussion spaces, events, learning resources
- Mobile usability and notifications
- Data export and account ownership
- Privacy, moderation and member removal controls

### Project portal
- Guest and registered-user submission
- Admin approval before publication
- Custom project fields and categories
- File upload restrictions and private access
- Application/response route and email delivery
- Spam protection and moderation queue
- Search/filter by category, country, budget and status
- Edit, close, extend and archive listing
- Mobile display, backups and restore
- Security updates, plugin compatibility and support
- Ability to export all listings and responses

Run a test with dummy businesses and dummy projects before opening the portal publicly.

## 6. When to upgrade

| Trigger | Upgrade |
|---|---|
| Community needs more structured learning/events | Reassess Skool/Circle plan or platform |
| Google Sheets has duplicate records or missed follow-ups | Introduce a CRM |
| Repetitive email/form tasks consume time | Add Activepieces or n8n |
| Many inboxes need team assignment | Add Chatwoot |
| Project applications and shortlists become hard to manage | Add portal application workflow/custom module |
| Nivy needs sealed bids, audit-ready evaluation or reverse auctions | Evaluate OpenProcurement or another specialist e-procurement system |
| Nivy needs vendor catalogues, offers and marketplace transactions | Evaluate Mercur or a custom marketplace |

## 7. Important distinction

Nivy's initial portal is a **private commercial project and opportunity exchange**, not automatically a government procurement portal or legally regulated tender platform. Use “project opportunity”, “RFP” or “commercial tender” according to the actual process. Do not claim a listing is verified, funded, awarded or guaranteed unless evidence supports that exact claim. Apply appropriate contracts, privacy controls, tax review and cross-border compliance before handling live transactions.
