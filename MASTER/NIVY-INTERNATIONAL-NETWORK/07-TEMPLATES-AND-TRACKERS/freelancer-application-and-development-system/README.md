# Freelancer Application & Development System

**Status:** Working operational specification — founder review required before live use  
**Applies to:** Nivy Freelancer Network / Nivy Nexus  
**Primary principle:** A freelancer applies for a project first. Community, development and training are optional follow-on pathways, not hidden conditions of applying or being considered for work.

## 1. Purpose

Create a short, respectful, staged journey that lets Nivy:

1. Receive project-focused freelancer applications.
2. Understand the applicant's relevant skills and experience.
3. Review portfolio and practical evidence, including an optional short screen-recording demonstration.
4. Consider suitable applicants for project-specific assessment.
5. Offer interested applicants a clear explanation of the Nivy Nexus community and invite them to opt in.
6. Identify people who independently want skill development.
7. Explain available training and fees transparently before any paid enrollment.

Do not make applicants complete every form. Send each follow-up only when relevant and when the person has expressed interest or has been shortlisted for a specific project.

## 2. Five forms / stages

| Stage | Form | Who receives it | Main purpose |
|---|---|---|---|
| 1 | [Freelancer Project Application](01-project-application-form.md) | Every freelancer applying for a Nivy project | Short profile, applied-for service, relevant experience, portfolio and evidence |
| 2 | [Community Interest & Onboarding](02-community-interest-and-onboarding-form.md) | Applicants who opt in to learning more / joining | Explain value, capture community profile, goals and contribution interests |
| 3 | [Skill Development Assessment](03-skill-development-assessment-form.md) | People who say they want to improve | Identify skill gaps and prepare a development plan |
| 4 | [Training Interest & Enrollment](04-training-interest-and-enrollment-form.md) | People who choose to explore a specific training offer | Confirm program fit, availability and informed paid-training consent |
| 5 | [Project-Specific Assessment](05-project-specific-assessment-form.md) | Applicants shortlisted for a particular project | Evaluate project-relevant practical ability and readiness |

Stage 5 is independent of Stages 2–4. A project-ready applicant must not be required to join the community or buy training to be considered for a project.

## 3. Applicant journey and routing

```text
Project application (Stage 1)
        |
        v
Initial review and evidence check
        |
        +---- Shortlisted for a project? ---- Yes --> Project-specific assessment (Stage 5)
        |                                            --> Project decision / next steps
        |
        +---- Interested in community? ------ Yes --> Explain community benefits
        |                                            --> Community onboarding (Stage 2)
        |                                                    |
        |                                                    +--> Wants improvement? --> Stage 3
        |                                                    |                           |
        |                                                    |                           +--> Interested in a defined training offer? --> Stage 4
        |                                                    |
        |                                                    +--> Community participation / collaboration
        |
        +---- Not interested in community? --> Continue project-only relationship where relevant
```

A person may follow more than one pathway. Community membership, skill development, paid training and project selection are separate decisions.

## 4. Design rules

- Keep Stage 1 short: target 10–12 questions, with only essential fields required.
- Do not ask project applicants to complete a community membership questionnaire at first contact.
- Use the 20-category international freelancing catalogue already maintained in Strategy as the service-category source; do not create a competing category list.
- Ask for a portfolio/work sample link. Invite a short 2–5 minute screen-recording demonstration where relevant; do not treat a video as proof by itself.
- A video should show the applicant explaining their own role, decisions, workflow and tools using work they are authorized to disclose. Never request passwords, OTPs, private client data or confidential screens.
- Offer a live screen-share or project-specific practical task only at a later, proportionate verification stage.
- Explain community benefits before asking for opt-in.
- Do not imply that joining the community guarantees projects, clients, income, referrals or mentorship.
- Skill improvement interest does not equal consent to paid training.
- Before paid enrollment, disclose curriculum, outcomes, duration, schedule, instructor/support, total fees, refund/cancellation terms and any prerequisites.
- Community participation must not be conditional on buying training.
- Collect only necessary information; restrict response-sheet access to authorized reviewers and establish retention/deletion rules before launch.
- Do not store real applicant data, portfolios containing confidential client information, or video files in this GitHub repository.

## 5. Operational ownership and records

Use the [Applicant Tracking Register](06-applicant-tracking-register.md) as the field/status specification for a restricted Google Sheet or CRM. Store actual responses and evidence only in approved, access-controlled systems — never in GitHub.

Suggested review roles: application reviewer, technical assessor, community/onboarding coordinator and training coordinator. Assign real role-holders before live operation; do not assume a role is staffed merely because it appears in this design.

## 6. Implementation order

1. Approve Stage 1 questions and category options.
2. Build Stage 1 Google Form and restricted response Sheet.
3. Test with sample submissions and verify routing/notifications.
4. Prepare a concise community-benefits message and Stage 2 form.
5. Build Stages 3 and 4 only after the development offer and training details are defined.
6. Create project-specific assessment templates by service category or individual project.
7. Pilot with a small number of applicants; review completion rate, applicant feedback, evidence quality and reviewer workload.
8. Revise before wider use.

## 7. Related source documents

- [International Freelancing — 20 Major Career Categories](../../01-STRATEGY/international-freelancing-priority-career-catalogue.md)
- [Career Paths](../../01-STRATEGY/career-paths/README.md)
- [Skill Standards & Practical Assessments](../../01-STRATEGY/skill-standards/README.md)
- [General NEXUS membership application specification](../../03-MEMBERSHIP-AND-ONBOARDING/membership-sop/02-google-form-application-specification.md) — for general community membership categories; this freelancer project-application workflow is a separate entry point.
- [Templates and Trackers index](../README.md)

## 8. Approval note

This is an operational design draft, not a live Google Form, approved privacy notice, training contract or promise of work. Confirm form wording, access controls, privacy notice, retention, paid-program terms and project-specific requirements before launch.
