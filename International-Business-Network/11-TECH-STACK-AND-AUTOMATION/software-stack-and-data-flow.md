# Software Stack, Automation and Data Flow

## Recommended starting stack
| Layer | Tool / approach | Role | Decision |
|---|---|---|---|
| Website | WordPress or maintainable CMS | Main site, landing pages, FAQs | Recommended |
| Forms | Google Forms initially | Business, partner, ambassador, project intake | Existing direction |
| CRM | Odoo CRM | Companies, contacts, leads, activities, pipelines | Preferred direction |
| Automation | Activepieces | Form-to-CRM sync, routing, notifications, tasks | Proposed; test connectors |
| Community | Circle | Private business community | Preferred candidate; trial plan |
| Meetings | Zoom or equivalent | Calls and webinars | Existing direction |
| Shared files | Controlled Google Drive/workspace | Templates and project files | Operational choice |
| Unified inbox | Chatwoot | Website chat and supported channels | Optional when volume warrants |
| Custom portal database | PostgreSQL | Future portal data | Later stage |
| Project management | Odoo Project or selected tool | Tasks, milestones, delivery | Add when needed |

Do not deploy every tool on day one or maintain duplicate CRMs/community platforms.

## Core data flow
Channel / referral → Nivy landing page → form → automation → Odoo CRM → human review → relevant pipeline → follow-up / community / Opportunity Desk → outcome → reporting.

Route business enquiries, delivery partner forms, ambassador applications, and project submissions into separate pipelines. Circle is for approved community access, not the source of truth for commercial pipeline or confidential project records.

## CRM fields
Contact and company; country, timezone, language, currency; business type and service categories; source, campaign and UTM; referral/ambassador ID; funnel and stage; consent/preferences; verification status; owner and next activity; related project; commercial status and restricted eligible-revenue references.

## Automation workflows
A. Business enquiry: validate fields/consent → create/update company and contact → capture source/country/funnel → assign owner → confirmation → human follow-up task.

B. Partner capability: create partner prospect → attach capability details → notify reviewer → create checklist → human decision → add approved partner to capability directory.

C. Ambassador: create applicant and attribution record → review → approve and sign agreement → issue referral ID → validate leads/duplicates → reconcile eligible collected revenue under approved terms.

D. Project submission: create intake record → notify Opportunity Desk → check completeness/authority → request missing information → qualify/decline → restrict confidential details → match only after approval and consent.

E. Member onboarding: record approval → send orientation → grant correct Circle access → create profile tasks → record consent and completion.

## Human controls
Automation must not promise projects or income, approve high-value opportunities without review, verify a business without evidence, share confidential data, sign contracts, set commercial terms, pay commissions without reconciliation, or add people to groups without consent.

## Security and reliability
Use MFA, role-based access, least-privilege accounts, secure secrets storage (never commit keys to GitHub), backups and restore tests, retention/deletion rules, consent/opt-out records, restricted project access, cross-border data review, dummy-record testing, and audit trails.

## Hardware guidance
For Windows 11 with 8 GB RAM, start with hosted website/CRM/community/meeting services. If self-hosting later, use Docker Compose and PostgreSQL where suitable, but add only one or two services at a time and monitor resource use. Keep backups external.

## Decision gates
Validate pricing, integrations, API access, WhatsApp provider/template rules, Odoo workflows/export, Circle trial, Activepieces connector reliability, and whether Chatwoot is actually needed. Record final decisions in the decision log.