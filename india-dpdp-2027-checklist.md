# India DPDP Act 2023 & DPDP Rules 2025 — May 13, 2027 Readiness Checklist

> **Disclaimer:** This checklist is an engineering and operational starter template, not legal advice. Consult qualified privacy counsel for your organization's specific obligations.

Use CiteTrust's interactive DPDP Readiness Kit & Privacy Notice generator at [https://citetrust-app.cloud.run/dpdp](https://citetrust-app.cloud.run/dpdp) or test your policy docs in the free grader at [https://citetrust-app.cloud.run/#grader](https://citetrust-app.cloud.run/#grader).

---

## 1. Personal Data Discovery & Inventory
- [ ] Map every system collecting digital personal data (signup forms, CRM, billing, support tickets, logs, analytics).
- [ ] Separate **Data Fiduciary** workflows (where you decide purpose/means) from **Data Processor** workflows (where you process on behalf of enterprise customers).
- [ ] Identify any children's (<18) or sensitive onboarding flows requiring verifiable parental/guardian consent.

## 2. Clear, Itemised Privacy Notice & Consent
- [ ] Publish an unambiguous, plain-language Privacy Notice listing categories of personal data and specified purposes.
- [ ] Provide clear links/methods for Data Principals to **withdraw consent** as easily as they gave it.
- [ ] Maintain timestamps, notice version IDs, and purpose logs for consent events.

## 3. Grievance Officer & Data Principal Rights
- [ ] Designate and publish contact details for a **Grievance Officer / Data Protection contact** on your website and Trust Center.
- [ ] Establish an internal SLA workflow for Access, Correction, Updating, and Erasure requests.
- [ ] Verify identity before fulfilling Data Principal requests to avoid unauthorized disclosure.

## 4. Reasonable Security Safeguards
- [ ] Enforce TLS 1.2+ in transit and AES-256 (or equivalent cloud KMS encryption) at rest.
- [ ] Restrict production database/storage access via RBAC and MFA.
- [ ] Maintain immutable audit logs for administrative and personal-data access events.
- [ ] Review third-party subprocessor DPAs and security posture annually.

## 5. Personal Data Breach Notification Readiness
- [ ] Document an Incident Response & Breach Escalation playbook with clear internal owners.
- [ ] Prepare notification templates covering affected data categories, timeline, containment steps, and Grievance Officer contact details.
- [ ] Test tabletop breach response at least once prior to **May 13, 2027**.

---

Run your customized policy through CiteTrust's **Citation-or-Abstain Grader**: [https://citetrust-app.cloud.run/#grader](https://citetrust-app.cloud.run/#grader)
