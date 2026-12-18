# Freelancer Application & Development System

**Status:** Working operational specification — founder review required before live use  
**Applies to:** Nivy Freelancer Network / Nivy Nexus  
**Primary principle:** A freelancer applies for a project first. Community, development and training are optional follow-on pathways, not hidden conditions of applying or being considered for work.

## 1. Purpose

Create a short, respectful, staged journey that lets Nivy receive project-focused applications, review relevant skills and evidence, invite interested applicants into the community, support optional skill development, and assess shortlisted applicants for specific projects. Members may also submit their own opportunities for possible collaboration.

Do not make applicants complete every form. Send each follow-up only when relevant and when the person has expressed interest or has been shortlisted for a specific project.

## 2. Workflow forms

| Stage | Form | Who receives it | Main purpose |
|---|---|---|---|
| 1 | [Freelancer Project Application](01-project-application-form.md) | Every freelancer applying for a Nivy project | Short profile, applied-for service, relevant experience, portfolio and evidence |
| 2 | [Community Interest & Onboarding](02-community-interest-and-onboarding-form.md) | Applicants who opt in to learning more / joining | Community profile, goals and contribution interests |
| 3 | [Skill Development Assessment](03-skill-development-assessment-form.md) | People who say they want to improve | Identify skill gaps and prepare a development plan |
| 4 | [Training Interest & Enrollment](04-training-interest-and-enrollment-form.md) | People who choose to explore a specific training offer | Confirm program fit, availability and informed paid-training consent |
| 5 | [Project-Specific Assessment](05-project-specific-assessment-form.md) | Applicants shortlisted for a particular project | Evaluate project-relevant practical ability and readiness |
| 6 | [Member Project Submission](07-member-project-submission-form.md) | Members who bring a project or client opportunity | Submit the requirement and request team, delivery or business support |

The [Applicant Tracking Register](06-applicant-tracking-register.md) is an internal register specification, not a form.

Stage 5 is independent of Stages 2–4. A project-ready applicant must not be required to join the community or buy training to be considered for a project. Stage 6 is a member-initiated opportunity route and does not imply automatic acceptance.

## 3. Applicant and member journey

```text
Freelancer project application (Stage 1)
        |
        v
Initial review and evidence check
        |
        +---- Shortlisted for a project? ---- Yes --> Project-specific assessment (Stage 5)
        |                                            --> Project decision / next steps
        |
        +---- Interested in community? ------ Yes --> Explain benefits --> Onboarding (Stage 2)
        |                                                        |
        |                                                        +--> Wants improvement? --> Stage 3
        |                                                        |                           |
        |                                                        |                           +--> Optional defined paid training --> Stage 4
        |                                                        |
        |                                                        +--> Participate / contribute / collaborate
        |                                                                    |
        |                                                                    +--> Brings a project? --> Stage 6
        |
        +---- Not interested in community? --> Continue project-only relationship where relevant
```

A person may follow more than one pathway. Community membership, skill development, paid training and project selection are separate decisions.

## 4. Design rules

- Keep Stage 1 short: target 10–12 questions, with only essential fields required.
- Do not ask project applicants to complete a community membership questionnaire at first contact.
- Use the existing 20-category international freelancing catalogue as the service-category source; do not create a competing category list.
- Ask for a portfolio/work sample link. Invite a short screen-recording demonstration where relevant; do not treat a video as proof by itself.
- Never request passwords, OTPs, private client data or confidential screens.
- Explain community benefits before asking for opt-in.
- Do not imply that joining the community guarantees projects, clients, income, referrals or mentorship.
- Skill improvement interest does not equal consent to paid training.
- Before paid enrollment, disclose curriculum, outcomes, duration, schedule, instructor/support, total fees, refund/cancellation terms and prerequisites.
- Community participation must not be conditional on buying training.
- For member-submitted projects, verify permission before sharing client information or making introductions. Clearly distinguish potential leads from confirmed projects.
- Before project delivery, agree client ownership, scope, roles, payment flow, costs, revenue allocation, revisions, delays and dispute handling in writing.
- Collect only necessary information; restrict response-sheet access and establish retention/deletion rules before launch.
- Do not store live applicant, member, prospect or client data in this GitHub repository.

## 5. Operational ownership and records

Use the [Applicant Tracking Register](06-applicant-tracking-register.md) for applicant status and the [BDE Pipeline Tracker](../bde-pipeline-tracker-specification.md) for prospect activity. Use an approved, restricted CRM or spreadsheet for live records.

Suggested review roles: application reviewer, technical assessor, community/onboarding coordinator, BDE supervisor and training coordinator. Assign real role-holders before live operation.

## 6. Implementation order

1. Approve Stage 1 questions and category options.
2. Build Stage 1 Google Form and restricted response Sheet.
3. Test sample submissions and notifications.
4. Prepare community-benefits message and Stage 2 form.
5. Build Stages 3 and 4 only after the development offer and training details are defined.
6. Create project-specific assessments by service category or project.
7. Configure Stage 6 member project submission and internal review routing.
8. Pilot with a small group; review completion, fairness, evidence quality, project outcomes and reviewer workload.
9. Revise before wider use.

## 7. Related source documents

- [20 Major Freelancing Career Categories](../../../01-STRATEGY/international-freelancing-priority-career-catalogue.md)
- [Career Paths](../../../01-STRATEGY/career-paths/README.md)
- [Skill Standards & Practical Assessments](../../../01-STRATEGY/skill-standards/README.md)
- [BDE Development & Business Generation Framework](../../../01-STRATEGY/nivy-bde-development-and-business-generation-framework.md)
- [General membership application specification](../../../03-MEMBERSHIP-AND-ONBOARDING/membership-sop/02-google-form-application-specification.md)
- [Templates and Trackers index](../README.md)

## 8. Approval note

These are operational specifications, not live Google Forms, an approved privacy notice, a training contract or a promise of work. Confirm form wording, access controls, privacy notice, retention, paid-program terms and project-specific requirements before launch.
