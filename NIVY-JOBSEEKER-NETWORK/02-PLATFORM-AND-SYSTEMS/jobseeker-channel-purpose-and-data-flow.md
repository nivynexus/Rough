# Jobseeker Channels — Purpose, Routing and Data Flow

**Status:** Working channel architecture; channel availability and integrations to be validated.

## 1. Core principle

Social and messaging platforms are discovery, communication and community channels. They are not the master application database. Structured applications and registrations should flow to the website/forms and then to an access-controlled CRM.

## 2. Channel roles

| Channel | Primary purpose | Suitable content / action |
|---|---|---|
| Website | Central information and transaction hub | Job details, career guidance, forms, courses, employer registration, FAQs |
| Facebook Page | Public awareness and official updates | Career explainers, session announcements, live sessions, links to forms |
| Main Facebook Group | Cross-domain discussion community | Q&A, peer support, assignments, resume/interview discussion and topic categories |
| Instagram | Discovery among students and young jobseekers | Reels, carousels, stories, short tips and clear registration CTA |
| YouTube | Long-form learning and trust | Full classes, career videos, live sessions and playlists |
| One WhatsApp Channel | Broadcast announcements | Job alerts, government notification summaries, free-session reminders and key announcements |
| WhatsApp Community | Member interaction | Q&A, discussion and topic-based groups when operationally needed |
| One Telegram Channel | Resource distribution | Job details, PDFs, practice sheets, learning resources and announcements |
| Telegram Group | Discussion | Questions and peer learning associated with the main community |
| LinkedIn | Professional and employer-facing credibility | Workplace skills, recruiter/employer engagement, institute partnerships and career content |
| Email | Formal, personal and international communication | Application updates, detailed inquiries, confirmations and consented follow-up |
| Phone / WhatsApp | Individual clarification | Only when the candidate requests or consents to contact |

## 3. Launch community structure

Start with:
- One main Facebook Group for all jobseeker domains.
- One main WhatsApp Channel for announcements.
- One main Telegram Channel for resources and announcements.
- One shared community identity with multiple domain categories.

Do not launch separate communities for each domain at the beginning. Create a separate domain group only after a category has sufficient active members, recurring discussions and a moderator. Possible later groups include IT & Computer Science, Digital Marketing, Accounting & Finance and Technical Careers.

## 4. Route by intent

- **Apply for a private job:** job detail page → job application form → CRM/application record.
- **Ask about an international opportunity:** official email or website inquiry form; follow-up by call/WhatsApp/Telegram only when requested and appropriate.
- **Receive government notifications:** subscribe to the relevant alert list/channel; every notification links to the official notice and application portal.
- **Attend free career guidance:** session information → short registration form → confirmation and reminder.
- **Join free learning:** topic/activity registration or community join link.
- **Ask a quick question:** social DM or messaging channel → human response / inbox → CRM only when a durable candidate record is needed.
- **Employer hiring inquiry:** employer form → verification → recruiter/CRM workflow.
- **Training institute partnership:** partner inquiry form → review → meeting and written proposal.

## 5. System flow

**Inbound:** Website / Google Forms / email / WhatsApp / Telegram / social DMs → shared inbox where appropriate → human triage → CRM → intent-specific workflow.

**Outbound:** Approved content library → content calendar → review → publish/schedule → platform engagement → qualified inquiry → form/CRM.

**Job workflow:** Employer requirement → verification → job record → approval → publish job page → applications → screening → employer-authorized shortlist and status updates.

**Government notification workflow:** Official source check → eligibility summary → official links → publication → correction/expiry review.

## 6. Working software direction

The repository's current working architecture identifies PostgreSQL, Baserow, n8n, Chatwoot (when volume justifies it), official WhatsApp Cloud API, and later email/social scheduling tools. Treat these as phased working choices, not proof that services are installed or connected.

For the initial 8 GB Windows 11 computer:
- Keep the first local stack minimal.
- Start with PostgreSQL, Baserow and n8n only if the computer remains responsive.
- Use Google Forms/Sheets during the simplest pilot if that reduces setup burden.
- Add Chatwoot when multiple inbound channels and staff handling justify it.
- Defer resource-heavy services and production messaging automation until moved to suitable hosting.
- Never use unofficial WhatsApp Web automation for bulk outreach.

## 7. Data and safety

- Maintain one candidate master profile and link applications to it.
- Track source channel and campaign for attribution.
- Keep employer, candidate and training-partner records logically separated.
- Use role-based access and audit sensitive actions.
- Never store live personal records, resumes, identity documents or credentials in GitHub.
- Respect opt-in, opt-out and platform messaging rules.
- Keep a human approval step for job publication and bulk outbound messages.
