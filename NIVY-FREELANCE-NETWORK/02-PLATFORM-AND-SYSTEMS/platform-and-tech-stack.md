# Platform and Technology Architecture

## Recommended initial stack
| Function | Preferred tool | Intended use | Validation required |
|---|---|---|---|
| Community hosting | Circle | Two separate community spaces, member experience, discussions, events | Trial, pricing, roles, privacy, exports, integrations |
| CRM | Odoo | Contacts, organizations, relationship stages, opportunities, projects | Configure access rights, fields, pipelines, automation |
| Application forms | Google Forms | Agency and freelancer applications; project intake | Privacy notice, consent, data minimization |
| Online meetings | Zoom (or equivalent) | Webinars, roundtables, partner meetings | Host controls, registration, attendee privacy |
| Announcements | WhatsApp Channel | Broadcast updates and event reminders | Consent-based subscriptions |
| Acquisition | LinkedIn | Identify and approach relevant international professionals | Outreach policy and platform rules |
| Project collaboration | Slack or Odoo project tools later | Selected delivery teams | Adopt only when actual need exists |
| Website | Nivy website | Public landing pages, explanations, application links | Domain, privacy policy, analytics, form security |

## Community structure
Use one Circle workspace initially, with:
- Private Agency Network spaces.
- Private Freelancer Network spaces.
- Shared event space or event access for selected members.
- Separate onboarding and moderation rules.
- Role-based access so members only see the spaces intended for their membership.

Do not assume every Circle plan includes every permission or workflow. Test the exact plan and configuration before purchase.

## Odoo CRM structure
Suggested models/tags or pipelines:
1. Network Organizations.
2. Agency Members.
3. Freelancer Members.
4. Relationship Follow-ups.
5. Membership Applications and Verification.
6. Business Challenges and Research Insights.
7. Partnership Opportunities.
8. Project Opportunities.
9. Partner Capability and Availability.
10. Project Delivery and Quality.
11. Events and Attendance.

Suggested core fields:
- Record owner, source, country, time zone, category, status, consent/preferences, last interaction, next follow-up, relationship notes.
- For partners: capabilities, portfolio, availability, capacity, preferred model, verification checks.
- For opportunities: source, project owner, consent to Nivy's role, scope, budget, timeline, status, assigned partner, commercial model.

## Data flow
Acquisition channel → application/intake form → Odoo record → review and qualification → Circle access or private follow-up → event/discussion → optional opportunity qualification → agreed partner match → delivery tracking → feedback and retention.

## Minimum viable setup
Start with Circle + Odoo + Forms + Zoom + WhatsApp Channel + LinkedIn. Avoid building a custom portal or adding several overlapping platforms until the pilot demonstrates a clear need.
