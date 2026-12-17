# Nivy International Network
**Working title:** Nivy International Network  
**Status:** Rough master blueprint — approved core model; implementation details pending  
**Owner/operator:** Nivy

## 1. Executive summary
Nivy International Network is a centrally managed international business networking and collaboration ecosystem with two distinct communities:
1. **Nivy Agency Network** — agency owners, firms, and business service providers.
2. **Nivy Freelancer Network** — independent freelancers and specialist professionals.

The two communities have separate identities, membership criteria, discussions, and engagement activities. They share a central operating backbone for administration, CRM, opportunity intake, partner matching, project coordination, and selected joint events.

## 2. Mission
Help international agencies and independent professionals build meaningful relationships, exchange practical knowledge, solve business and delivery challenges, and discover mutually agreed collaboration opportunities.

## 3. Core objectives
- Build a trusted international network of agencies and freelancers.
- Develop useful professional relationships rather than vanity member counts.
- Understand recurring market needs and member challenges.
- Facilitate knowledge sharing, learning, and problem-solving.
- Collect and qualify genuine project and partnership opportunities.
- Match opportunities with suitable, consenting delivery partners.
- Build long-term relationships and a reliable partner ecosystem around Nivy.

## 4. Brand architecture
```text
NIVY INTERNATIONAL NETWORK
|
+-- Nivy Agency Network
|   +-- Agency owners, firms, service providers
|   +-- Agency growth, operations, client acquisition
|   +-- White-label, outsourcing, referrals, joint ventures
|
+-- Nivy Freelancer Network
|   +-- Independent freelancers and specialists
|   +-- Skills, delivery, pricing, career and business growth
|   +-- Freelance projects and team collaboration
|
+-- Nivy Central Operations
    +-- Community administration and moderation
    +-- Central CRM and relationship management
    +-- Opportunity and project intake desk
    +-- Partner verification and matching
    +-- Project coordination and quality processes
    +-- Reporting, learning and improvement
```

## 5. Shared principles
1. Value before promotion.
2. Trust, transparency, and professional conduct.
3. Voluntary participation and consent-based introductions.
4. Privacy by default; no public exposure of private contact details.
5. Clear project ownership, roles, scope, pricing, and payment terms.
6. No spam, misleading profiles, fake opportunities, or unauthorized solicitation.
7. Nivy may coordinate opportunities where the project owner has explicitly agreed to Nivy's role.
8. Members remain free to maintain their own professional relationships and clients.

## 6. Initial operating decisions
| Area | Working decision |
|---|---|
| Parent network | Nivy International Network |
| Community 1 | Nivy Agency Network |
| Community 2 | Nivy Freelancer Network |
| Community platform | Circle — preferred candidate; validate trial, pricing, permissions, and feature fit |
| Member acquisition | LinkedIn as primary channel; other communities and events as supporting channels |
| CRM | Odoo |
| Forms | Google Forms initially |
| Meetings | Zoom or equivalent |
| Announcements | WhatsApp Channel |
| Membership | Free at launch; application and verification process |
| Project intake | Nivy Central Opportunity Desk |
| Launch approach | Small pilot, then scale |

## 7. Member journey
Discover Nivy → review community purpose → submit application → verification → community access → profile completion → introductions and engagement → events and discussions → optional collaboration/opportunity submission → consent-based matching → feedback and retention.

## 8. Operating model
- Community conversations and member activity take place in the relevant private community spaces.
- Important relationship and opportunity records are maintained in Odoo.
- Public/community discussions are kept separate from confidential commercial negotiations.
- Nivy qualifies projects before accepting or allocating them.
- A project is routed to a partner only after the relevant parties agree to the commercial and delivery arrangement.

## 9. Success measures
Track quality and outcomes, not only membership:
- Applications, approved members, and verified profiles.
- Active members and meaningful interactions.
- Event registrations and attendance.
- Member satisfaction and retention.
- Qualified collaboration requests.
- Qualified project opportunities and accepted engagements.
- Partner match success, delivery quality, and repeat work.
- Revenue and contribution margin from Nivy-managed engagements.

## 10. Implementation status
This is a planning baseline, not a claim that the platform, pricing, legal terms, integrations, or operating processes are already configured. Validate those items in a pilot before public launch.

## Related documents
- [Agency Network charter](01-AGENCY-NETWORK.md)
- [Freelancer Network charter](02-FREELANCER-NETWORK.md)
- [Platform and technology architecture](03-PLATFORM-AND-TECH-STACK.md)
- [Community operations and engagement](04-COMMUNITY-OPERATIONS.md)
- [Opportunity and project desk](05-OPPORTUNITY-AND-PROJECT-DESK.md)
- [Member acquisition and launch roadmap](06-ACQUISITION-AND-LAUNCH-ROADMAP.md)
- [Governance, privacy, and commercial rules](07-GOVERNANCE-PRIVACY-AND-COMMERCIAL-RULES.md)
- [Decision log and pending validation](08-DECISIONS-AND-OPEN-ITEMS.md)
- [Outreach and email campaigns](09-OUTREACH-AND-EMAIL-CAMPAIGNS/README.md)
- [NEXUS member introduction and onboarding](10-NEXUS-MEMBER-ONBOARDING/README.md)
- [Membership structure, application form, and onboarding SOP](11-MEMBERSHIP-AND-ONBOARDING-SOP/README.md)
- [Community engagement, contribution, and recognition playbook](12-COMMUNITY-ENGAGEMENT-AND-CONTRIBUTION-PLAYBOOK.md) — discussion-derived pilot proposals; not yet adopted policy.
