# Member Profile and Verification Register Schema

**Status:** Proposed data schema — approve fields, lawful basis, access and retention before implementation.  
**Purpose:** Define a minimal member register for an access-controlled CRM or membership system.

## Data-handling rule

Do not store real member records in this GitHub repository. This document defines field names only. Use an approved, access-controlled system; collect only what is necessary; publish a privacy notice; define retention and deletion; and restrict access by role.

## Suggested fields

| Field | Required? | Description / guidance |
|---|---|---|
| member_id | Yes | Internal non-meaningful unique ID; avoid embedding personal data |
| community | Yes | Agency Network / Freelancer Network |
| membership_status | Yes | Applied / In Review / Approved / Active / Paused / Suspended / Exited |
| application_date | Yes | Date received |
| decision_date | Conditional | Date of admission decision |
| display_name | Yes | Member's chosen professional display name |
| organization_name | Conditional | Agency or business name, if applicable |
| professional_role | Yes | Role or primary professional identity |
| service_categories | Yes | Relevant services or skill categories |
| experience_summary | Optional | Short professional summary |
| portfolio_url | Optional | Public portfolio or professional profile link |
| location_region | Optional | Broad region/time zone where useful; avoid exact home address |
| languages | Optional | Languages the member chooses to share |
| collaboration_interests | Optional | Types of work or collaboration sought |
| contribution_interests | Optional | Topics they can help with or learn |
| verification_status | Yes | Not Started / In Progress / Verified / Unable to Verify / Recheck Needed |
| verification_method | Conditional | High-level method; do not store ID-document copies in this register |
| verification_date | Conditional | Date last checked |
| consent_status | Yes | Record consent/preferences required for directory visibility and introductions |
| directory_visibility | Yes | Private / Members Only / Public — only with explicit choice |
| introduction_preference | Yes | Opted In / Ask Each Time / Opted Out |
| onboarding_status | Yes | Not Started / In Progress / Complete |
| joined_date | Conditional | Date access began |
| last_review_date | Optional | Date of latest membership review |
| exit_date | Conditional | Date membership ended |
| retention_review_date | Yes | Date to review whether data remains necessary |
| internal_owner_id | Optional | Staff/volunteer owner identifier |

## Keep separate from the general register

Store highly restricted information in a dedicated system only when strictly necessary and legally justified:
- Identity documents or copies.
- Payment, tax or banking details.
- Passwords, authentication secrets or recovery codes.
- Health, political, religious, biometric or other sensitive personal information.
- Confidential client/project files.
- Private moderation reports and evidence.

## Access model (proposal)

| Role | Suggested access |
|---|---|
| Membership administrator | Necessary application and status fields |
| Community moderator | Membership status and minimum conduct context needed for moderation |
| Opportunity coordinator | Skills, services, availability and opted-in collaboration preferences |
| Member | Their own profile and visibility preferences |
| Public | Only fields explicitly approved for public display |

## Data quality rules

- Use controlled values for status fields.
- Record the source and date for verification.
- Do not label a member “verified” without a documented check.
- Review directory visibility and introduction preferences periodically.
- Correct inaccurate data promptly.
- Apply a documented retention schedule and secure deletion process.
