# NEXUS Google Form — General Membership Application Specification

## 1. Form purpose

This specification covers the general NEXUS community-membership application for professional categories beyond the freelancer project-intake route. It is not the first-stage form for freelancers applying to a Nivy project.

**Freelancer project applicants:** Use the separate [Freelancer Application & Development System](../../07-TEMPLATES-AND-TRACKERS/freelancer-application-and-development-system/README.md). Its first step is a short, project-focused application. Community interest, skill development, optional training and project-specific assessment are handled as separate follow-up stages. Do not combine these routes into one long form.

**Recommended setup for this general membership form:** One master Google Form with conditional sections based on membership category. Link responses to Google Sheets; sync into **Baserow** (jobseeker/ops CRM direction) or Odoo (agency relationship CRM) via **n8n**.

Suggested form title: **NEXUS — Professional Community Membership Application**

Suggested introduction:
> Thank you for your interest in NEXUS, an international professional networking and collaboration community operated by Nivy. NEXUS brings together agencies, freelancers, independent professionals, and relevant business experts to build meaningful relationships, exchange knowledge, and explore mutually beneficial collaboration. Membership is currently free during the founding phase. Applications are reviewed, and submitting this form does not guarantee acceptance.

## 2. Jobseeker / placement community forms (related)

For Career & Placement Support applicants, prefer a **shorter dedicated form** (name, contact, education, primary interest, city, consent). Map into Baserow tables such as:

- Applicants
- Members
- Skills
- Communication Consent
- Follow-up Records

Do not put custom SQL into Baserow’s database; create fields in the Baserow UI. n8n reads Google Sheets (or webhook) and creates/updates Baserow rows.

## 3. Section A — Basic information

Required unless marked optional:
- Full name.
- Professional email address.
- Phone/WhatsApp number with country code.
- Country.
- City.
- LinkedIn profile URL.
- Website or portfolio URL (optional).
- Preferred contact method (optional).

## 4. Section B — Membership category

Use a required multiple-choice question with conditional routing:
- Agency Owner / Founder / Co-founder.
- Freelancer / Independent Professional.
- Independent Consultant / Specialist.
- Startup Founder.
- Business Owner / SME.
- Corporate Professional.
- Mentor / Industry Expert.
- Channel / Strategic Partner.
- Investor (special review).
- Jobseeker / Fresher (Career & Placement Community).
- Other Professional.

Route Agency and Freelancer applicants to their relevant detail sections. Jobseekers can use a short interest section instead of full agency fields.

## 5. Section C1 — Agency details

- Agency/company name.
- Your designation and role.
- Industry/service category.
- Main services offered.
- Company website.
- LinkedIn/company profile.
- Country/countries served.
- Team size range.
- Years in operation (optional).
- Portfolio/case-study link (optional).
- What types of agencies or professionals would you like to connect with?

## 6. Section C2 — Freelancer details

For freelancers applying directly for community membership (rather than applying for a Nivy project), collect only the information necessary to understand their professional profile:
- Primary professional skill.
- Secondary skills (optional).
- Years of experience.
- Current work status: full-time freelancer, part-time freelancer, independent consultant, contractor, other.
- Portfolio/work-sample URL.
- LinkedIn profile.
- Tools/platforms used (optional).
- Industries served (optional).
- What types of clients, agencies, or professionals would you like to connect with?

Freelancers who first apply for a Nivy project must use the staged project-application workflow linked in Section 1.

## 7. Section C3 — Other professional details

- Company/organisation (if applicable).
- Job title/designation.
- Industry.
- Area of expertise.
- Professional experience.
- Website/profile/portfolio link (optional).
- Brief professional introduction.

## 8. Section C4 — Investor-specific questions

Show only when Investor is selected:
- Investor type/organisation.
- Investment focus and sectors.
- Geography of interest.
- Typical investment stage.
- Public website or professional profile.
- What type of professional or startup connections are you seeking?

Do not request sensitive financial account details in the membership form.

## 9. Section D — Networking interests

Allow multiple selections:
- International professional networking.
- Agency-to-agency partnerships.
- Freelancer-to-agency collaboration.
- White-label or outsourcing partnerships.
- Referrals and business introductions.
- Potential project collaboration.
- Knowledge sharing and problem-solving.
- Events, webinars, and discussions.
- Mentorship and expert connections.
- Career guidance and job-search support (jobseekers).
- Startup and SME networking.
- Strategic partnerships and market expansion.

## 10. Section E — Contribution and expectations

- What professional value, knowledge, or expertise can you contribute to NEXUS?
- What kind of people, businesses, or expertise would you most like to connect with?
- Are you interested in attending events/webinars? (Yes/No/Maybe)
- Are you willing to contribute to discussions or share useful knowledge? (Yes/No/Maybe)
- What would make NEXUS valuable to you? (Short answer)

## 11. Section F — Declarations and consent

Use required checkboxes:
- I confirm that the information provided is accurate to the best of my knowledge.
- I agree to follow NEXUS community guidelines and professional conduct expectations.
- I understand that membership does not guarantee jobs, clients, projects, referrals, income, investment, or business results.
- I understand that my application information will be used by Nivy to review membership and, if accepted, administer my membership and relevant professional networking.
- I understand that introductions and sharing of my contact details with other members should be handled with appropriate consent.
- I consent to be contacted about community updates and free guidance sessions via the channels I provided (with unsubscribe/opt-out available).

Add a link to the final privacy notice once published.

## 12. Form settings

- Collect email addresses.
- Link responses to a restricted-access Google Sheet.
- Limit Sheet access to authorised Nivy reviewers.
- Sync to Baserow/Odoo via n8n; avoid collecting unnecessary sensitive data.
- Use conditional sections to keep the form short.
- Test all routing paths before sharing.

## 13. Suggested Google Sheets / Baserow columns

Application ID; submission date; name; email; phone; country; city; category; company; designation; industry; skills/services; LinkedIn; website/portfolio; networking interests; contribution; consent flags; review status; reviewer; verification notes; decision date; CRM record ID; community assigned; invitation sent; activation status; follow-up date.

## 14. Review status values

- New
- Under Review
- Pending Information
- Approved
- Declined
- Invited
- Joined
- Active
- Inactive

Keep the general membership form focused. Request additional evidence only when needed for verification.
