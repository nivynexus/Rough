# Nivy International Network — Repository Restructuring Plan

**Repository:** nivynexus/Rough  
**Branch:** main  
**Status:** Implemented — folder migration and navigation verification completed  
**Principle:** Preserve source content, reorganize by purpose, repair navigation, and archive rather than discard useful history.

## Target structure

```text
Rough/
├── README.md
└── MASTER/
    └── NIVY-INTERNATIONAL-NETWORK/
        ├── README.md
        ├── RESTRUCTURING-PLAN.md
        ├── 00-FOUNDATION/
        ├── 01-STRATEGY/
        ├── 02-PLATFORM-AND-SYSTEMS/
        ├── 03-MEMBERSHIP-AND-ONBOARDING/
        ├── 04-COMMUNITY-OPERATIONS/
        ├── 05-OPPORTUNITIES-AND-COLLABORATION/
        ├── 06-COMMUNICATIONS/
        ├── 07-TEMPLATES-AND-TRACKERS/
        ├── 08-ROADMAP-AND-REPORTING/
        └── 99-ARCHIVE/
```

## Folder responsibilities

| Folder | Contents |
|---|---|
| 00-FOUNDATION | Vision, governance, privacy, commercial principles, decision log |
| 01-STRATEGY | Agency and Freelancer community strategy and positioning |
| 02-PLATFORM-AND-SYSTEMS | Platform comparisons, technical architecture, CRM and integrations |
| 03-MEMBERSHIP-AND-ONBOARDING | Eligibility, application, review SOP, member-facing onboarding |
| 04-COMMUNITY-OPERATIONS | Engagement, contribution, recognition, moderation and leadership |
| 05-OPPORTUNITIES-AND-COLLABORATION | Opportunity Desk, partner matching and project governance |
| 06-COMMUNICATIONS | Outreach, email sequences, announcements and member notifications |
| 07-TEMPLATES-AND-TRACKERS | Reusable checklists, forms, registers and tracker specifications |
| 08-ROADMAP-AND-REPORTING | Launch roadmap, implementation milestones, KPIs and reporting |
| 99-ARCHIVE | Superseded material retained for history; no active source of truth |

## Migration map

| Existing source | New destination |
|---|---|
| 01-AGENCY-NETWORK.md | 01-STRATEGY/agency-network.md |
| 02-FREELANCER-NETWORK.md | 01-STRATEGY/freelancer-network.md |
| 03-PLATFORM-AND-TECH-STACK.md | 02-PLATFORM-AND-SYSTEMS/platform-and-tech-stack.md |
| 04-COMMUNITY-OPERATIONS.md | 04-COMMUNITY-OPERATIONS/community-operations.md |
| 05-OPPORTUNITY-AND-PROJECT-DESK.md | 05-OPPORTUNITIES-AND-COLLABORATION/opportunity-and-project-desk.md |
| 06-ACQUISITION-AND-LAUNCH-ROADMAP.md | 08-ROADMAP-AND-REPORTING/acquisition-and-launch-roadmap.md |
| 07-GOVERNANCE-PRIVACY-AND-COMMERCIAL-RULES.md | 00-FOUNDATION/governance-privacy-and-commercial-rules.md |
| 08-DECISIONS-AND-OPEN-ITEMS.md | 00-FOUNDATION/decisions-and-open-items.md |
| 09 outreach folder | 06-COMMUNICATIONS/ |
| 10 NEXUS onboarding folder | 03-MEMBERSHIP-AND-ONBOARDING/nexus-member-guide.md |
| 11 membership SOP folder | 03-MEMBERSHIP-AND-ONBOARDING/membership-sop/ |
| Community engagement playbook | 04-COMMUNITY-OPERATIONS/community-engagement-and-contribution-playbook.md |
| HUMHUB evaluation | 02-PLATFORM-AND-SYSTEMS/platform-evaluation-humhub.md |

## Naming and document standards

- Use lowercase kebab-case for document filenames.
- Each major folder has a README index.
- Each substantive document states purpose, status, owner where known, and review date when practical.
- Use status labels consistently: Agreed, Proposed, Pending, Implemented, Archived.
- Keep one authoritative document per topic; link to it instead of copying the same policy into multiple places.
- Do not treat a discussion proposal as adopted policy until the Decision Log records approval.

## Migration completion record

- [x] Inventory existing source files and preserve their contents.
- [x] Create destination folders with README navigation indexes.
- [x] Copy all active documents to their new paths.
- [x] Compare migrated file contents against the original files before removing old paths.
- [x] Update the repository root README and master project index.
- [x] Verify the target directory tree and README navigation links.
- [x] Remove old paths only after destination verification.

No content was intentionally discarded. The original paths were removed after byte-for-byte text comparison against the new copies. The archive folder is ready for future superseded drafts; no current document needed to be archived during this migration.

## Known cleanup items

- Two files previously used the number 12; descriptive filenames remove this collision.
- NEXUS member-facing onboarding and internal membership review SOP serve different audiences and remain distinct.
- Circle remains the preferred community-platform candidate, while the HumHub document is an evaluation; neither should silently override the decision log.
- The archive is for superseded drafts, not a substitute for clear ownership of current documents.

## Change control

This plan governs repository organization only. It does not change Nivy's business, membership, platform, legal, privacy, or commercial decisions.
