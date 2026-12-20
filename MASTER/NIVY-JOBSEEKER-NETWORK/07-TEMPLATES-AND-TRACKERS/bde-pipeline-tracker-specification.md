# BDE Pipeline Tracker — Field & Status Specification

**Purpose:** Define a restricted CRM view or spreadsheet for Nivy and member business-development activity. This is a schema only; never store live prospect or client data in GitHub.

## 1. Suggested fields

### Ownership and campaign
- Lead / Opportunity ID.
- Lead source.
- Campaign / service category.
- Record owner / assigned BDE.
- Lead origin: Nivy-generated / Member-generated / Partner referral.
- Date created and last updated.

### Prospect profile
- Company / prospect name.
- Website / public profile.
- Industry and country.
- Relevant decision-maker role.
- Business need / fit summary.
- Public source URL.
- Contact permission / lawful-basis check.
- Do-not-contact / suppression status.

### Pipeline activity
- Current status.
- Date first researched.
- Date first contacted.
- Outreach channel.
- Approved message template / campaign.
- Last contact date.
- Next follow-up date.
- Response summary.
- Discovery date.
- Requirement summary.
- Budget range and currency (if disclosed).
- Timeline / decision process.
- Qualification decision and reason.

### Commercial handover
- Proposal status and value.
- Client / project owner.
- Handover date and recipient.
- Won / lost / on-hold outcome.
- Contract / project ID.
- Collected revenue basis, if authorized.
- Commission agreement reference (not bank details).
- Commission eligibility / approval status.

## 2. Controlled pipeline statuses

Researching; Needs Qualification; Qualified; Contact Approved; Contacted; Follow-up Due; Responded; Discovery Scheduled; Requirement Captured; Proposal Requested; Proposal Submitted; Negotiation; Won; Lost; On Hold; Disqualified; Do Not Contact.

## 3. Operating rules

1. Use one unique Lead ID and check for duplicates before outreach.
2. Assign a clear record owner; avoid two BDEs contacting the same prospect.
3. Record only relevant professional information from appropriate sources.
4. Follow privacy, anti-spam, platform and local marketing rules; honor opt-outs and do-not-contact requests immediately.
5. Do not scrape restricted data, misrepresent identity, use deceptive automation or send indiscriminate bulk messages.
6. A lead is not qualified until fit and genuine interest/need are assessed.
7. Never record fabricated budgets, client statements or project status.
8. Restrict access to prospect and client data by role; define retention and deletion rules.
9. Record commission terms in a separate written agreement; do not store payment credentials here.
10. Report both quality and outcomes, not just number of contacts.

## 4. Suggested reporting metrics

- New prospects researched.
- Qualified lead rate.
- Outreach personalization / compliance review.
- Positive response rate.
- Discovery meetings held.
- Complete qualified opportunities handed over.
- Proposal conversion and win rate.
- Time from first contact to handover.
- Duplicate / disqualified / opt-out rates.
- Collected revenue and approved commission, only where access is authorized.

## 5. Related documents

- [BDE Development & Business Generation Framework](../01-STRATEGY/nivy-bde-development-and-business-generation-framework.md)
- [Member Project Submission Form](freelancer-application-and-development-system/07-member-project-submission-form.md)
- [Opportunity Qualification Checklist](opportunity-qualification-checklist.md)
