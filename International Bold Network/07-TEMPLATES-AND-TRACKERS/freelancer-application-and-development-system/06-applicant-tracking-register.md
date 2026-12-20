# Freelancer Applicant Tracking Register — Field & Status Specification

**Purpose:** Define a restricted Google Sheet or CRM view for tracking applicants through project review, community opt-in, development and training pathways. This file is a schema only; never put live applicant records in GitHub.

## 1. Suggested columns

### Application identity and contact
- Internal Applicant ID (non-meaningful unique ID)
- Application Received Date
- Full Name
- Email
- WhatsApp / Contact Number
- Country
- City
- Applied Service Category
- Primary Skills
- Relevant Experience Band
- Portfolio URL
- Work Demonstration Video URL
- Application Source

### Project review
- Application Status
- Assigned Reviewer
- Evidence Review Status
- Verification Notes (brief; avoid sensitive or confidential information)
- Project Shortlist Status
- Project ID / Role
- Project Assessment Status
- Project Decision
- Decision Date
- Applicant Notified Date

### Community pathway
- Community Interest Response
- Community Information Sent Date
- Community Form Received
- Community Review Status
- Community Invitation Status
- Community Joined Date
- Community Member ID (internal reference only)

### Development pathway
- Skill Development Interest
- Development Assessment Sent Date
- Development Assessment Received
- Target Career / Skill
- Development Plan Status
- Recommended Support Type
- Follow-up Date

### Training pathway
- Training Information Sent
- Training Program ID
- Training Interest / Enrollment Status
- Terms Acknowledged
- Enrollment Decision
- Enrollment Confirmation Date

### Administration
- Last Updated
- Record Owner
- Next Action
- Next Action Due Date
- Closure / Inactivity Reason (non-sensitive, factual)

## 2. Controlled status values

| Field | Suggested values |
|---|---|
| Application Status | New; Under Review; Pending Clarification; Shortlisted; Not Selected; Withdrawn; Closed |
| Evidence Review Status | Not Requested; Pending; Received; Reviewed; Insufficient; Alternative Evidence Needed |
| Project Assessment Status | Not Required; To Be Sent; Sent; Scheduled; Completed; Review Pending |
| Project Decision | Pending; Selected; Not Selected; On Hold; Project Cancelled |
| Community Interest Response | Yes; Wants More Information; No; Not Asked |
| Community Review Status | Not Started; Form Sent; Received; Under Review; Approved; Not Approved; Withdrawn |
| Community Invitation Status | Not Applicable; To Be Sent; Sent; Accepted; Declined |
| Development Plan Status | Not Interested; Assessment To Be Sent; Assessment Sent; Received; Under Review; Plan Shared; Paused |
| Training Interest / Enrollment Status | Not Asked; Information Requested; Information Sent; Considering; Applied; Enrolled; Declined; Not Eligible; Withdrawn |
| Overall Relationship Status | Applicant; Project-Only Contact; Community Applicant; Community Member; Development Participant; Training Applicant; Archived |

## 3. Operating rules

1. Assign one internal Applicant ID and use it to link follow-up forms; avoid duplicate records.
2. Keep project decision separate from community, development and training status.
3. Never mark someone “Not Selected” for a project as automatically rejected from community or learning pathways.
4. Do not infer training interest from skill-development interest.
5. Record only concise, relevant assessment notes. Do not record discriminatory, speculative or unnecessary personal comments.
6. Restrict access by role; not every community coordinator needs access to project or training details.
7. Establish privacy notice, purpose, retention period, correction/deletion process and access review before collecting live data.
8. Store actual applicant data and evidence in approved restricted systems, not in GitHub.
9. Define follow-up cadence and record the next action to prevent repeated or unwanted messages.
10. Review status definitions after a small pilot.

## 4. Basic reporting metrics

Use aggregate counts only:
- Applications received by service category.
- Percentage with relevant portfolio/evidence.
- Shortlisted and assessed applicants.
- Project selection rate by category.
- Community opt-in rate.
- Community onboarding completion rate.
- Skill-development assessment opt-in and completion.
- Training information requests and enrollment conversion.
- Applicant withdrawal and no-response rates.
- Median time from application to first decision.

Do not optimize solely for conversion to paid training. Track applicant experience, fairness, evidence quality and project outcomes as well.
