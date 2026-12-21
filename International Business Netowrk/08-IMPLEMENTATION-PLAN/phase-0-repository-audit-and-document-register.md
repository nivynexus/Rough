# Phase 0 — Repository Audit & Document Register

**Status:** Phase 0 audit and role-level governance approval completed; individual role appointments remain an operational follow-up  
**Audit date:** 2026-12-18  
**Repository:** `nivynexus/Rough` — branch `main`  
**Scope:** `MASTER/NIVY-INTERNATIONAL-NETWORK/`  
**Inventory basis:** GitHub recursive tree audit; 91 tracked files were present under the master network directory at the time of review.

## 1. Phase 0 result

The repository already contains substantial strategy, membership, governance, career, engagement, project and template material. The correct next step is to reconcile and improve these sources, not rewrite them wholesale.

**Audit conclusions**
- The master folder structure is established across Foundation, Strategy, Platform & Systems, Membership & Onboarding, Community Operations, Opportunities & Collaboration, Communications, Templates & Trackers, Roadmap & Reporting, and Archive.
- The 20-category freelancer career catalogue and corresponding career-path / skill-standard material already exist.
- The member guide and three membership SOPs exist, but still use legacy NEXUS naming and need a controlled brand/content review.
- Governance and privacy documents exist, but are working drafts and are not approved member contracts or jurisdiction-specific legal notices.
- Engagement, initiatives, project desk and collaboration frameworks exist; several are explicitly proposals or drafts.
- The project collaboration terms document is not an approved universal agreement. Indicative splits in it must not be presented as automatic policy.
- The decision log already separates agreed working directions, proposals, deferred matters and open launch decisions.
- The member-experience implementation plan and this audit register are the control documents for this workstream.

## 2. Repository inventory by area

| Area | Existing material found | Audit disposition |
|---|---|---|
| `00-FOUNDATION` | Constitution & Governance SOP; Governance, Privacy & Commercial Rules; Decision Log; README | Reuse as the network-wide authority layer. Reconcile overlaps and keep all items marked as drafts until approved. |
| `01-STRATEGY` | Master Ecosystem Blueprint; Agency and Freelancer strategy; 20-category career catalogue; 20 career-path guides; 20 skill-standard guides; introductions and earning framework | Reuse. Career content is an existing strategic asset; link it from member-facing guidance rather than duplicating it. |
| `02-PLATFORM-AND-SYSTEMS` | Platform & Tech Stack; HumHub evaluation; README | Treat platform decisions as pending validation. Existing Circle/Odoo/Google Forms references are working directions, not evidence of configured systems. |
| `03-MEMBERSHIP-AND-ONBOARDING` | NEXUS Member Guide; eligibility SOP; Google Form specification; review/onboarding SOP; README | Core source for Phase 2. Reconcile brand, membership criteria, data minimization and process details before publication. |
| `04-COMMUNITY-OPERATIONS` | Engagement & Contribution Playbook; Community Operations; Programs & Initiatives Framework; README | Reuse for Phase 4 and Phase 6. Treat points, recognition and program ideas as proposals until approved and pilot-tested. |
| `05-OPPORTUNITIES-AND-COLLABORATION` | Opportunity & Project Desk; International Project Collaboration Program; Project Collaboration Terms Draft; README | Reuse for Phase 5. Require project-specific written agreements and platform/client/legal/tax checks. |
| `06-COMMUNICATIONS` | Communications README; Brand & Introductions index; Outreach Campaigns index and two email sequences | Use for public/member communications. Brand-introduction content still needs to be migrated/reconciled from Strategy sources. |
| `07-TEMPLATES-AND-TRACKERS` | Member profile schema; membership review checklist; contribution, event, KPI, opportunity and project templates; README | Reuse. Review data fields and access before collecting real personal or client information. |
| `08-ROADMAP-AND-REPORTING` | Acquisition & Launch Roadmap; Member Experience Implementation Plan; README | Use this plan and its tracker as the execution control point. |
| `99-ARCHIVE` | Archive README | Preserve superseded material with clear status; do not delete useful historical decisions without review. |

## 3. Source-of-truth register

The following ownership is a **proposed role assignment**, not a claim that an individual has accepted responsibility. Named owners and reviewers remain TBD until confirmed.

| Subject / deliverable | Authoritative source (single source of truth) | Audience | Proposed responsible role | Review / approval route | Current status |
|---|---|---|---|---|---|
| Network structure, constitutional principles and shared governance | `00-FOUNDATION/community-constitution-and-governance-sop.md` | Internal team; later member summary | Governance / Operations Lead | Founder approval; legal review where required | Existing—Review |
| Privacy, confidentiality and commercial boundaries | `00-FOUNDATION/governance-privacy-and-commercial-rules.md` | Internal team; later member notice | Privacy / Operations Lead | Founder approval + qualified privacy/legal review | Existing—Review |
| Decisions, unresolved items and deferred matters | `00-FOUNDATION/decisions-and-open-items.md` | Founder and project team | Project / Documentation Coordinator | Founder confirms decisions | Existing—Maintain |
| Ecosystem strategy and Nivy network architecture | `01-STRATEGY/nivy-master-ecosystem-blueprint.md` | Founder and internal leads | Strategy Lead | Founder review | Draft—Review |
| Freelancer career categories | `01-STRATEGY/international-freelancing-priority-career-catalogue.md` | Members and career team | Career Development Lead | Founder / subject-matter review | Existing—Review |
| Career-specific pathways | `01-STRATEGY/career-paths/` | Members and mentors | Career Development Lead | Subject-matter review | Existing—Review |
| Skill standards and readiness | `01-STRATEGY/skill-standards/` | Members, mentors and reviewers | Career Assessment Lead | Subject-matter review | Existing—Review |
| Public Nivy Nexus introduction and brand messaging | `06-COMMUNICATIONS/brand-and-introductions/` (to be populated and reconciled) | Prospective members | Brand / Communications Lead | Founder approval | Draft—Create / migrate |
| Member handbook | `03-MEMBERSHIP-AND-ONBOARDING/member-facing/` (to be created) | Accepted members | Membership / Member Experience Lead | Founder approval; legal review for binding terms | Draft—Create |
| Membership eligibility | `03-MEMBERSHIP-AND-ONBOARDING/membership-sop/01-membership-structure-and-eligibility.md` | Internal reviewers; member summary later | Membership Lead | Founder approval | Existing—Review |
| Application data and form fields | `03-MEMBERSHIP-AND-ONBOARDING/membership-sop/02-google-form-application-specification.md` | Applicants and administrators | Membership Lead + Privacy Lead | Founder approval + privacy review | Existing—Review |
| Application review and onboarding process | `03-MEMBERSHIP-AND-ONBOARDING/membership-sop/03-membership-review-and-onboarding-sop.md` | Administrators | Membership Operations Lead | Founder approval | Existing—Review |
| Participation and contribution guidance | `04-COMMUNITY-OPERATIONS/community-engagement-and-contribution-playbook.md` | Members and community leads | Community Operations Lead | Founder approval; pilot validation | Draft—Review |
| Programs and initiatives process | `04-COMMUNITY-OPERATIONS/programs-and-initiatives-operating-framework.md` | Initiative leads and administrators | Programs Lead | Founder approval | Draft—Review |
| Opportunity intake and qualification | `05-OPPORTUNITIES-AND-COLLABORATION/opportunity-and-project-desk.md` | Members and Opportunity Desk | Opportunity Desk Lead | Founder approval | Existing—Review |
| Project collaboration operating model | `05-OPPORTUNITIES-AND-COLLABORATION/international-project-collaboration-program.md` | Eligible members and project teams | Project Operations Lead | Founder approval; platform/client/legal review | Draft—Review |
| Project-specific commercial terms | `05-OPPORTUNITIES-AND-COLLABORATION/international-project-collaboration-terms-draft.md` | Parties to a specific project | Commercial / Project Lead | Project-specific acceptance + legal/tax/platform review | Legal Review / Draft |
| Member, event, opportunity and delivery records | `07-TEMPLATES-AND-TRACKERS/` | Authorized operations roles | Operations / Data Steward | Privacy and access review | Existing—Review |
| Phase execution and progress | `08-ROADMAP-AND-REPORTING/nivy-nexus-member-experience-and-governance-implementation-plan.md` | Founder and execution team | Project Coordinator | Founder oversight | Implemented—Maintain |

## 4. Naming and brand audit

**Observed legacy state:** Several membership documents still use “NEXUS” as the brand and describe a broader audience including agencies, freelancers, consultants and other professionals.

**Current working architecture in the strategy / decision records:**
- Parent: **Nivy International Network**
- Agency community: **Nivy Agency Network**
- Freelancer community: **Nivy Freelancer Network**
- Freelancer-facing ecosystem/product identity used in recent planning: **Nivy Nexus**
- Shared backend: **Nivy Central Operations**

**Founder-confirmed working brand architecture (2026-12-18):** Nivy International Network is the parent; Nivy Freelancer Network is the freelancer community; Nivy Nexus is its member-facing ecosystem / experience (sub-brand); Nivy Agency Network is the agency community; Nivy Central Operations is the shared backend. Apply this architecture consistently in new and revised materials. Do not treat this decision as approval of logo, domain, visual identity or unreviewed legal/public brand assets. Legacy documents should be updated during their scheduled review, not mass-renamed blindly.

## 5. Duplication, gaps and required reconciliation

### Duplication / overlap to reconcile
1. Governance and conduct content appears in the Constitution, Governance/Privacy Rules, member guide, and Engagement Playbook. The Constitution should own network-wide governance; member-facing documents should summarize and link to it.
2. Membership lifecycle and onboarding content appears in the member guide and membership SOPs. The member guide should explain the experience; the SOP should own internal execution steps.
3. Community operations cadence and engagement guidance overlap between Community Operations and the Engagement Playbook. Keep the playbook as the detailed engagement/contribution source and the shorter operations file as an overview/index.
4. Project opportunity intake, collaboration program and terms draft cover adjacent steps. Keep the Opportunity Desk as intake/qualification authority, the Program as operating model, and the Terms Draft as non-binding project-specific drafting material.
5. Career categories, career-path guides and skill standards are complementary, not duplicates: catalogue = index; career path = role/service map; skill standards = readiness evidence.

### Gaps to address in later phases
- One approved member promise and clear service boundaries.
- A reconciled, current-branded member handbook with clear source links.
- Clear member rights, responsibilities, complaints, appeal and safety guidance in plain language.
- A privacy/data lifecycle notice aligned with actual tools and jurisdictions.
- Consistent membership status/access matrix and reconsideration route.
- A role-permission matrix with named accountable owners.
- A documented opportunity matching, conflict-of-interest and consent process.
- Project agreement checklist and tested end-to-end sample workflow.
- A practical member-facing career / learning / contribution journey.
- A tested pilot and recorded approval process.

## 6. Proposed document status vocabulary

Use these labels consistently:
- **Existing—Review:** a file exists but has not passed the current review.
- **Draft—Create:** a required document does not yet exist in an authoritative location.
- **Draft—Review:** content exists but needs reconciliation, correction or pilot validation.
- **Pending Decision:** a founder or delegated authority decision is required.
- **Legal Review:** qualified legal/privacy/tax/platform review is required before binding use.
- **Approved:** the authorized approver has explicitly approved the content.
- **Implemented:** the approved process/document is in actual operational use.
- **Superseded:** replaced by a newer authoritative source; retain history and link forward.

## 7. Phase 0 decision and ownership register

| Item | Recommended default | Current state | Required confirmation |
|---|---|---|---|
| Nivy Nexus brand relationship | Nivy Nexus is the member-facing freelancer ecosystem / experience under Nivy Freelancer Network | Founder-confirmed (2026-12-18) | Separate logo, domain and visual identity tasks remain |
| Authoritative policy ownership | One file per policy subject; member documents summarize and link, never create competing policy versions | Founder-approved working rule (2026-12-18) | Maintain during implementation |
| Functional document owners | Use the role-based owners in the approved [Role Ownership & Approval Matrix](phase-0-role-ownership-and-approval-matrix.md); record actual person only after acceptance | Founder-approved role framework (2026-12-18) | Appoint people as capacity allows; no task starts without an assigned accountable role-holder |
| Review cadence | Review drafts at each phase gate; review live policies at least annually and after material incidents or legal changes | Approved working control (2026-12-18) | Apply to document control |
| Platform and data systems | Do not configure production data collection until privacy purpose, access and retention are decided | Pending validation | Founder + Privacy Lead |
| Revenue circulation / contribution payouts | Keep explicitly deferred; do not imply compensation for ordinary community contribution | Deferred | Separate future decision |

## 8. Phase 0 exit assessment

| Exit criterion | Result | Evidence / remaining action |
|---|---|---|
| Existing documents inventoried | Complete | Recursive repository inventory: 91 tracked files under the master network directory |
| Overlap, legacy naming and gaps reviewed | Complete | Sections 4–5 of this register |
| Source-of-truth map prepared | Complete | Section 3 |
| Document status classification prepared | Complete | Section 3 and status vocabulary |
| Unresolved matters captured in Decision Log | Complete | Brand architecture and role-level approval decisions recorded; remaining staffing and platform/data items retained as follow-up decisions |
| Owners and approval routes confirmed | Complete at role level | Founder approved functional roles and approval matrix on 2026-12-18; individual role-holders remain to be appointed and must accept responsibility before taking on tasks |
| Phase 0 gate | **Passed (2026-12-18)** | Founder confirmed brand architecture earlier and approved the role-level ownership / approval matrix on 2026-12-18. Individual staffing is tracked as an operational follow-up, not a Phase 0 blocker |

## 9. Next actions

1. Founder confirms the Nivy Nexus / Nivy Freelancer Network brand relationship.
2. Founder assigns or approves accountable role owners and reviewers; actual names are recorded only after acceptance.
3. Confirm which role may approve member-facing drafts and which items require external professional review.
4. Once these are confirmed, mark the Phase 0 gate complete and begin Phase 1.
5. Keep this register current when authoritative documents are created, moved, approved or superseded.

## 10. Change history

- 2026-12-18 — Initial repository audit, source-of-truth mapping, legacy-brand review, gap analysis and Phase 0 exit assessment.
