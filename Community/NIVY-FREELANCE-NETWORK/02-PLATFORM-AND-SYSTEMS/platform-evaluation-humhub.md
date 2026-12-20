# HumHub Evaluation for NEXUS

**Project:** NEXUS — An International Network of Agencies  
**Operator:** Nivy  
**Purpose:** Evaluate HumHub as a self-hosted foundation for the NEXUS agency community.

## 1. What HumHub is

HumHub is an open-source, PHP-based social networking and community platform that can be self-hosted. It provides a social activity stream, user profiles, spaces, notifications, search and a modular extension ecosystem.

Official resources:
- Website: https://www.humhub.com/
- Editions: https://www.humhub.com/editions/
- Modules: https://www.humhub.com/modules/
- GitHub: https://github.com/humhub/humhub
- Demo: https://www.humhub.com/en/demo

## 2. Core capabilities to evaluate

| Capability | NEXUS use | Evaluation |
|---|---|---|
| User profiles | Agency-owner and leader member profiles | Core profile capability; agency-specific fields/layout may need configuration or customization |
| Directory and search | Discover and filter approved agency members | Verify available profile search/filter fields in the selected version |
| Activity stream | Knowledge sharing, updates and discussions | Core social-network capability |
| Comments and reactions | Member engagement on posts | Verify the exact interaction set in the chosen version |
| Spaces | Private/public topic or member communities | Core capability; useful for private agency groups |
| Messaging | Direct member communication | Check the current messaging module, permissions and notification behavior |
| Notifications | Keep members informed | Core capability; confirm email and in-app options |
| Files and media | Share useful documents and resources | Check storage limits, permissions and allowed file types |
| Wiki / knowledge pages | Maintain shared knowledge | Module availability and permissions should be verified |
| Calendar / events | Webinars, networking sessions and RSVP | Check module availability and event registration/RSVP workflow |
| Polls and tasks | Member feedback and collaborative work | Module availability and exact functionality should be verified |
| REST API | Connect external tools such as Odoo | Review API coverage, authentication and available endpoints before scoping integration |

**Important:** HumHub is modular. Do not assume every feature above is included in the base installation or in every edition. Confirm the current module, edition, licence and version requirements in the official marketplace and documentation before implementation.

## 3. NEXUS feature-gap assessment

| NEXUS requirement | Likely approach | Status before implementation |
|---|---|---|
| Agency profile (company description, website, location, leadership, capabilities) | Extend profile fields or build an agency profile module | Configuration / customization |
| Agency verification and approval | Application workflow plus admin review and verified status | Custom workflow or integration likely |
| Searchable agency directory | Profiles plus structured fields and filters | Configure; test filtering |
| Agency-to-agency connections | Evaluate available relationship/follow modules or develop a connection feature | Verify module / customization |
| Knowledge-sharing feed | Activity stream and spaces | Core platform capability |
| Private agency groups | Private spaces with role-based access | Core platform capability; configure |
| Events and webinars | Calendar/events module and video meeting links | Module / integration |
| Collaboration board | Dedicated space or custom module | Configuration / customization |
| Opportunity board | Structured opportunity posts, categories, expiry and access controls | Custom module or extension likely |
| Referral / commission tracking | External CRM or custom business workflow | Custom development / integration |
| Odoo CRM integration | REST API or middleware integration | Technical discovery required |
| Reporting and member analytics | Platform reporting plus external analytics/CRM | Verify or integrate |

## 4. Suggested NEXUS information architecture

- **Home Feed:** community updates, discussions and announcements.
- **Agency Directory:** approved agency profiles with search and filters.
- **Agency Profile:** company overview, leadership, website, location, interests and collaboration preferences.
- **Spaces:** private member groups and topic-based communities.
- **Knowledge Hub:** guides, shared resources and recorded sessions.
- **Events:** webinars, networking meetings and RSVP.
- **Collaboration Desk:** members explore partnership interests and joint initiatives.
- **Opportunity Desk:** members share relevant opportunities under clear posting rules.
- **Messages:** member-to-member communication.
- **Admin Area:** applications, approvals, moderation, verification and member support.

## 5. Recommended implementation sequence

1. Install HumHub in a staging environment and confirm server, PHP, database, storage and backup requirements against the current official installation guide.
2. Test the base features using sample agency accounts.
3. Add agency-specific profile fields and directory filters.
4. Configure application review, member approval and moderation rules.
5. Evaluate and install only the required official/community modules for messaging, calendar/events, wiki, polls or tasks.
6. Prototype the Collaboration Desk and Opportunity Desk.
7. Test privacy, private-space permissions, data export, backups, email delivery and mobile responsiveness.
8. Scope Odoo integration only after the required data fields and workflows are agreed.
9. Pilot with a small founding-member group before public launch.

## 6. Key risks and checks

- HumHub is not automatically a full multi-tenant company-account system. Agency pages and company-level permissions may require custom development.
- Verify whether member-to-member connections, follows and messaging match the exact desired behavior; do not assume they work like LinkedIn.
- Review each module's maintenance status, compatibility with the chosen HumHub version, licence, support and update history.
- Check the AGPLv3 obligations for the Community Edition and obtain legal advice if NEXUS plans to modify and distribute a hosted/modified version.
- Plan security updates, backups, access controls, privacy notices, moderation and data retention.
- Avoid promising clients, leads, revenue or partnerships; NEXUS is a professional networking and collaboration community.

## 7. Decision

HumHub is a credible candidate for a self-hosted NEXUS pilot, but it should not be selected as the final platform until the agency profile, verification, directory, connections, events and opportunity workflows have been tested in a working demo.

**Recommended next action:** create a staging installation and run a feature-gap test against the NEXUS requirements before committing to custom development.
