# Product Requirements Document — University People Directory & Records System

| Field | Value |
|---|---|
| **Product name** | Campus People (working title) |
| **Document version** | 1.0 |
| **Status** | Draft for review |
| **Date** | 2026-12-02 |
| **Owner** | Registrar's Office (business), IT Services (technical) |
| **Target release** | MVP Phase 1 — 12 weeks from kickoff |

---

## 1. Summary

Campus People is a web application that gives a university one authoritative, access-controlled record for every person affiliated with it — students, faculty, staff, contractors, and alumni.

It replaces the current reality of scattered spreadsheets, department-level contact lists, and paper forms. Each person has one canonical record; each role sees only the fields and people it is entitled to see; individuals can correct their own contact details through a self-service portal instead of emailing the registry.

> **Assumption:** this PRD covers a single institution with multiple faculties/departments. Multi-campus federated tenancy is out of scope for v1.

---

## 2. Background and problem

Records about people are currently held in at least six places: the Student Information System (SIS), the HR system, departmental spreadsheets, an emergency-contact binder at reception, ID-card software, and individual staff mailboxes.

Consequences observed:

- **Duplication and drift.** The same student has three different phone numbers across systems. Corrections happen in one place and not the others.
- **Wrong-person exposure.** Departmental lists are emailed as attachments with full PII, including health notes and next-of-kin details, to distribution lists that are never pruned.
- **Slow onboarding.** New staff wait days for directory access because records are created by hand in three systems.
- **Compliance exposure.** There is no record of who viewed or exported sensitive fields, so a subject-access request or breach enquiry cannot be answered with evidence.
- **Stale directory.** The public staff directory lists people who left two years ago.

The root cause is not a missing screen — it is the absence of a single record of truth with defined ownership and auditable access.

---

## 3. Goals and success metrics

| # | Goal | Metric | Target (6 months post-launch) |
|---|---|---|---|
| G1 | One record per person | Duplicate rate on import (same person with 2+ records) | < 1% of total records |
| G2 | Records stay current | % of records with contact details updated in last 12 months | ≥ 80% |
| G3 | Self-service adoption | % of contact-detail changes made by the person themselves (not by registry staff) | ≥ 60% |
| G4 | Least-privilege access | % of accounts holding admin or "view all fields" permission | ≤ 3% of accounts |
| G5 | Auditability | % of sensitive-field reads and all exports captured in audit log | 100% |
| G6 | Onboarding speed | Time from HR/SIS record creation to directory access | < 15 minutes (from ~2 days) |
| G7 | Support load | Registry tickets about "wrong contact details" per month | −50% |

---

## 4. Non-goals (v1)

Explicitly **not** in scope, to protect the release:

- Payroll, pensions, or salary processing.
- Admissions application handling or offer letters.
- Teaching, grading, timetabling, or LMS functions.
- Fees, bursary, or financial records.
- Health/medical records beyond an emergency-contact name and phone number.
- Biometric capture or ID-card printing hardware integration (Phase 3).
- Publicly indexable search across the whole institution (privacy risk; see §9).

---

## 5. Users and personas

| Persona | Role in system | Primary need | Frequency |
|---|---|---|---|
| **Adaeze — Registry Officer** | Registrar Admin | Bulk-import new intakes, fix errors, respond to change requests, run reports | Daily |
| **Prof. Okon — Head of Department** | Department Admin | See staff and students in *his* department only; confirm who is active | Weekly |
| **Tunde — Final-year student** | Self-service user | Update phone/address so the university can reach him; opt in/out of the public directory | 1–3× per year |
| **Mrs. Bello — HR Officer** | HR Admin | Create staff records on hire, deactivate on exit | Weekly |
| **Grace — IT Security** | Auditor (read-only) | Review who accessed sensitive fields; investigate an incident | Monthly / on demand |
| **Visitor** | Anonymous | Find a staff member's official email and office | Occasional |

---

## 6. Roles and permission model

Permission is the intersection of **role** and **data scope** (own record / own department / whole institution).

| Capability | Self | Dept Admin | Registry Admin | HR Admin | Auditor | Public |
|---|---|---|---|---|---|---|
| View own full record | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| Edit own contact details | ✅ (pending approval) | ✅ | ✅ | ✅ | ❌ | ❌ |
| View basic directory info of others | ✅ | ✅ dept | ✅ all | ✅ staff | ❌ | ✅ if opted in |
| View sensitive fields (DOB, national ID, next-of-kin, home address) | Own only | ❌ | ✅ | ✅ staff | ❌ | ❌ |
| Create / deactivate records | ❌ | ❌ | ✅ | ✅ staff | ❌ | ❌ |
| Bulk import / export | ❌ | ❌ | ✅ | ✅ staff | ❌ | ❌ |
| Approve self-service change requests | ❌ | ❌ | ✅ | ✅ | ❌ | ❌ |
| View audit log | ❌ | ❌ | ✅ | ❌ | ✅ | ❌ |
| Manage users and roles | ❌ | ❌ | ✅ | ❌ | ❌ | ❌ |

**Rules:**

- **R1** Deny by default. Any field not explicitly granted is hidden server-side, not merely hidden in the UI.
- **R2** Department scope is enforced on every query, not filtered after fetch.
- **R3** Sensitive-field access requires a stated reason; the reason is written to the audit log.
- **R4** No role may approve its own change request.
- **R5** Admin accounts require MFA; sessions expire after 30 minutes of inactivity.

---

## 7. Scope by phase

### Phase 1 — MVP (weeks 1–12)

- Single person record with core identity, contact, affiliation, and emergency-contact fields.
- Role-based access control per §6, with department scoping.
- Registry admin CRUD + CSV bulk import with validation and duplicate detection.
- Self-service portal: view own record, request contact-detail changes, approval queue.
- Internal staff directory (authenticated), with field-level visibility rules.
- Audit log of sensitive reads, exports, and role changes.
- CSV/PDF export restricted to Registry/HR admins.

### Phase 2 (weeks 13–20)

- SSO via institution IdP (SAML/OIDC) and automatic account provisioning.
- Optional public directory with per-person opt-in and opt-out.
- Data-quality dashboard: completeness score per department, stale-record report.
- Retention and erasure workflow with legal-hold override.
- Scheduled reconciliation jobs against SIS and HR feeds.

### Phase 3 (post-20 weeks)

- ID-card photo and QR integration.
- Alumni self-registration and verification.
- Emergency "mustering" view (who is on campus) — high sensitivity, separate approval required.
- Multi-campus federation.

---

## 8. Functional requirements

Priorities: **M** = must have (MVP), **S** = should have, **C** = could have.

### 8.1 Person record

| ID | Requirement | Priority |
|---|---|---|
| FR-01 | Create, read, update, and soft-delete a person record. Soft-delete sets `status = inactive` and preserves history. | M |
| FR-02 | A record must have exactly one primary affiliation (student / staff / contractor / alumni) and may have multiple secondary affiliations (e.g. staff member also enrolled as a postgraduate). | M |
| FR-03 | Enforce uniqueness on matriculation number and on staff ID. | M |
| FR-04 | Group records: person, identity, contact, affiliation, academic, employment, emergency contact, consent, documents, audit. | M |
| FR-05 | Every field records `created_by`, `created_at`, `updated_by`, `updated_at`; edits produce an immutable revision entry. | M |
| FR-06 | Display a "record completeness" indicator based on required fields for that affiliation type. | S |
| FR-07 | Link related records (e.g. student ↔ guardian) without merging them. | C |

### 8.2 Bulk import

| ID | Requirement | Priority |
|---|---|---|
| FR-10 | Upload CSV/XLSX, map columns in a preview step, validate before commit. | M |
| FR-11 | Validation errors are reported per row with row number and field, and the import is rejected atomically unless the operator explicitly allows partial commit. | M |
| FR-12 | Detect probable duplicates (same name + DOB, or same email) and require an explicit decision per match: skip, overwrite, or create anyway. | M |
| FR-13 | Import runs as a background job with progress and a downloadable result summary. | S |
| FR-14 | Import is idempotent when re-run with the same source file and settings. | S |

### 8.3 Self-service

| ID | Requirement | Priority |
|---|---|---|
| FR-20 | A person authenticates and sees their own record, including which fields are locked and why. | M |
| FR-21 | Self-editable fields: phone, alternate email, home address, emergency contact, preferred name, directory opt-in. | M |
| FR-22 | Edits create a change request; the live record is unchanged until approved. | M |
| FR-23 | Approver sees a field-level diff (old → new) and approves or rejects with a reason. | M |
| FR-24 | Requester is notified of the outcome by email. | M |
| FR-25 | Optional evidence upload (e.g. name change) attached to the request. | C |

### 8.4 Directory and search

| ID | Requirement | Priority |
|---|---|---|
| FR-30 | Authenticated users search by name, department, matric/staff ID, and email. | M |
| FR-31 | Search returns only fields permitted for the searcher's role and scope. | M |
| FR-32 | Results are paginated and never exportable by non-admin roles. | M |
| FR-33 | Public directory (Phase 2) shows only opt-in individuals and only officially approved fields. | S |
| FR-34 | Search must not leak existence of hidden records via result counts or error messages. | M |

### 8.5 Administration and audit

| ID | Requirement | Priority |
|---|---|---|
| FR-40 | Admin console for users, roles, and department structure. | M |
| FR-41 | Audit every login, sensitive-field read, export, role change, deletion, and import. Store actor, timestamp, IP, target record, and reason where applicable. | M |
| FR-42 | Audit log is append-only and viewable by Auditor and Registry Admin; not editable by anyone. | M |
| FR-43 | Export CSV/PDF for a filtered set, with the export itself logged and watermarked with the requester's identity. | M |
| FR-44 | Retention rules run on schedule and produce an erasure/anonymisation report for approval. | S |
| FR-45 | Configurable field-level visibility matrix editable by Registry Admin, with change history. | S |

### 8.6 Person lifecycle

| ID | Requirement | Priority |
|---|---|---|
| FR-50 | Graduation moves a student to alumni status; directory visibility drops unless they opt in. | M |
| FR-51 | Offboarding deactivates access within 24 hours of the HR/SIS termination event. | M |
| FR-52 | Deactivated records remain searchable by Registry admins only, for historical verification. | M |
| FR-53 | Re-hire/re-enrol reactivates the existing record rather than creating a duplicate. | S |

---

## 9. Data model (core entities)

| Entity | Key fields | Notes |
|---|---|---|
| **person** | id, legal_first_name, legal_middle_name, legal_surname, preferred_name, date_of_birth, gender, nationality, photo_ref, status | One row per human |
| **identity** | person_id, id_type (national ID / passport / staff card), id_number (encrypted), issued_date, expiry | Encrypted at rest |
| **contact** | person_id, primary_email, alt_email, phone_primary, phone_alt, home_address, city, region, postal_code | Address marked sensitive |
| **affiliation** | person_id, type, department_id, start_date, end_date, status | Allows staff+student |
| **academic** | person_id, matric_number (unique), programme_id, level, entry_year, expected_graduation | Students only |
| **employment** | person_id, staff_id (unique), job_title, rank, contract_type, reports_to | Staff only |
| **emergency_contact** | person_id, name, relationship, phone, alt_phone | Sensitive; visible to Registry + self |
| **consent** | person_id, purpose, granted (bool), granted_at, revoked_at, policy_version | Drives public directory and photo use |
| **change_request** | id, person_id, field, old_value, new_value, requested_by, status, decided_by, decided_at, reason | Approval workflow |
| **document** | id, person_id, type, storage_ref, uploaded_by, uploaded_at | No raw PII in filenames |
| **audit_entry** | id, actor_id, action, entity, entity_id, ip, reason, created_at | Append-only |
| **department** | id, name, faculty_id, code, parent_id | Hierarchy |

**Sensitive fields** (masked by default, require reason to unmask): national ID, date of birth, home address, emergency contact, photo, any document.

---

## 10. Privacy and compliance requirements

| ID | Requirement |
|---|---|
| PR-01 | Publish a privacy notice stating what is collected, why, the lawful basis, retention period, and how to exercise rights. Version it and record acceptance. |
| PR-02 | Data minimisation: no field may be added without a documented purpose and an owner. |
| PR-03 | Purpose limitation: directory visibility and emergency-contact use are separate consents. |
| PR-04 | Subject access: produce a complete export of one person's data within the statutory window (30 days under NDPR/GDPR). |
| PR-05 | Rectification: self-service correction flow (FR-21/22). |
| PR-06 | Erasure: anonymise rather than hard-delete where academic-record retention obligations apply; document the legal basis for each exception. |
| PR-07 | Retention schedule per data class, shown in Appendix A, enforced by scheduled job (FR-44). |
| PR-08 | Breach: audit log must support answering "which records and fields were exposed, to whom, when" within 72 hours. |
| PR-09 | Encryption in transit (TLS 1.2+) and at rest for all sensitive fields; keys managed outside the application database. |
| PR-10 | Data residency: hosting region must be approved by the institution's legal office. |
| PR-11 | Confirm applicable regime(s) before build: **NDPR** (Nigeria), **GDPR** (EU/EEA data subjects), **FERPA** (US federal funding), local state law. Requirements PR-01 to PR-10 are written to satisfy the strictest of these. |

---

## 11. Non-functional requirements

| ID | Requirement | Target |
|---|---|---|
| NFR-01 | Search response time (p95) for authenticated directory search | < 800 ms at 50k records |
| NFR-02 | Record page load (p95) | < 1.5 s |
| NFR-03 | Availability during business hours | 99.5% monthly |
| NFR-04 | Concurrency | 200 simultaneous authenticated users |
| NFR-05 | Accessibility | WCAG 2.1 AA; keyboard-operable; screen-reader labels on every form field |
| NFR-06 | Responsive | Usable at 360px width (student self-service is mobile-majority) |
| NFR-07 | Browser support | Current Chrome, Edge, Firefox, Safari; last 2 major versions |
| NFR-08 | Backup | Nightly full + point-in-time recovery; RPO 1 hour, RTO 4 hours; restore tested quarterly |
| NFR-09 | Security testing | Dependency scanning in CI; penetration test before Phase 1 launch |
| NFR-10 | Logging | Structured logs with correlation IDs; PII excluded from application logs |
| NFR-11 | Localisation | English (v1); date format ISO 8601; names support diacritics and non-Western ordering |
| NFR-12 | Rate limiting | Login attempts and search endpoints rate-limited per account and per IP |

---

## 12. Technical direction

**Recommended stack** (chosen for a small IT team, low operational cost, and easy auditability):

- **Frontend:** static HTML/CSS/vanilla JS or a light framework, served as a single-page app. Must remain usable without JavaScript for the self-service read view where feasible.
- **Backend:** Node.js + Express (or equivalent), REST API, all authorisation enforced server-side.
- **Database:** PostgreSQL (row-level security can enforce department scoping at the DB layer, which supports R2 and R3).
- **Auth:** institution IdP via OIDC/SAML; fallback local accounts with MFA for Phase 1 if the IdP integration slips.
- **Hosting:** institution-controlled environment; no PII in third-party analytics.

> **Deviation note:** the earlier idea of a browser-`localStorage` static site is not viable here. Personal data on shared lab machines, no audit trail, no server-side authorisation, and no way to satisfy PR-04/PR-08. It can serve as a UI prototype only.

---

## 13. UX principles

1. **Show the lock.** Locked fields display who owns them and how to request a change, so people don't route around the system.
2. **One screen per job.** Registrar tasks (find person, fix field, approve request) each take one primary screen.
3. **Diff before commit.** Never let an approver see a change without the old and new values side by side.
4. **No accidental bulk exposure.** Exports require a filter, a reason, and a confirmation naming the record count.
5. **Errors are specific.** Validation messages name the row, the field, and the fix.

---

## 14. Assumptions

- The institution has an SIS and an HR system capable of exporting records, even if only via CSV initially.
- A single identity provider exists or will exist; local accounts are an interim measure.
- Registry and HR will nominate data owners who are accountable for field definitions.
- Records volume is under 100,000 persons for the first three years.
- Legal office will sign off the retention schedule and privacy notice before launch.

## 15. Dependencies

- IdP configuration and test accounts (IT).
- Department/faculty hierarchy export (Registry).
- Hosting and database provisioning, plus network access rules (IT).
- Retention schedule and privacy notice text (Legal).
- Data-protection impact assessment (DPIA) completed before go-live.

## 16. Risks and mitigations

| Risk | Impact | Likelihood | Mitigation |
|---|---|---|---|
| Scope creep into SIS replacement | High | High | Non-goals in §4 are contractual; new asks go to Phase 2 backlog |
| Departments keep shadow spreadsheets | High | High | Make export legitimately easy for authorised roles; audit the exports; leadership mandate |
| Poor source data on first import | Medium | High | Dry-run imports, duplicate resolution UI, data-quality dashboard (Phase 2) |
| IdP integration delays | Medium | Medium | Local MFA fallback is pre-built, not discovered late |
| Over-broad admin grants | High | Medium | Quarterly access review; G4 metric tracked in the dashboard |
| Sensitive-field misuse | High | Low | Reason-required unmasking, immutable audit, anomaly alerting on bulk reads |
| Legal sign-off late | High | Medium | Draft notice in week 2; DPIA started in week 3, not week 11 |

## 17. Milestones

| Week | Milestone | Exit criterion |
|---|---|---|
| 1–2 | Discovery, DPIA started, privacy notice drafted | Field list and retention schedule approved by data owners |
| 3–5 | Data model, RBAC, auth skeleton | Role matrix from §6 enforced in tests |
| 6–7 | Person record CRUD + admin console | Create/edit/deactivate with revision history working |
| 8 | Bulk import with validation and dedupe | 1,000-row test file imports with a clean error report |
| 9–10 | Self-service portal + approval queue | Student can request a change; approver sees diff; email sent |
| 11 | Audit log, exports, pen-test fixes | Sensitive reads and exports provably logged |
| 12 | UAT with Registry + HR, go-live for one faculty | Sign-off from Registrar and IT Security |

## 18. Launch acceptance criteria

MVP ships only when all of the following hold:

1. Every row of the permission matrix in §6 has an automated test proving deny-by-default.
2. A subject-access export for a single person is complete and generated in under 5 minutes.
3. Sensitive-field access is impossible without a recorded reason.
4. Nightly backup restore has been rehearsed and timed within RTO.
5. Penetration test shows no high or critical findings outstanding.
6. WCAG 2.1 AA audit passes for the self-service portal.
7. One faculty's records are imported, reconciled, and confirmed accurate by its administrator.
8. Privacy notice is published, versioned, and linked from every data-capture screen.

## 19. Open questions

| # | Question | Owner | Needed by |
|---|---|---|---|
| Q1 | Which data-protection regime(s) bind us, and does the institution have a DPIA template? | Legal | Week 1 |
| Q2 | Is the IdP ready, and does it expose department and affiliation claims? | IT | Week 2 |
| Q3 | Who legally owns student contact data — Registry or Academic Affairs? | Registrar | Week 1 |
| Q4 | What is the retention period for emergency-contact details after a person leaves? | Legal | Week 2 |
| Q5 | Should alumni keep self-service access indefinitely? | Registry | Week 8 |
| Q6 | Are contractors in scope for v1, or staff/students only? | Sponsor | Week 1 |
| Q7 | Hosting: on-premise or approved cloud region? | IT | Week 3 |
| Q8 | Does the public directory need to be search-engine indexable, or internal-only? | Comms + Legal | Week 6 |

## Appendix A — Indicative retention schedule

| Data class | Retention | On expiry |
|---|---|---|
| Core academic record (transcript-relevant) | Permanent | Retain; minimise non-essential fields |
| Contact details of active persons | While active | — |
| Contact details after leaving | 24 months | Anonymise |
| Emergency contact | While active + 12 months | Delete |
| Identity documents | While active + 6 months | Delete |
| Consent records | Life of record + 3 years after revocation | Retain (proof of consent) |
| Audit log | 7 years | Archive, then delete |
| Import source files | 90 days after commit | Delete |
| Change requests | 3 years | Archive |

## Appendix B — Glossary

- **PII** — personally identifiable information.
- **DPIA** — data protection impact assessment.
- **RBAC** — role-based access control.
- **SIS** — student information system.
- **IdP** — identity provider (institutional single sign-on).
- **NDPR / GDPR / FERPA** — Nigerian, EU, and US data-protection or education-privacy regimes.
- **Subject access request** — a person's legal right to receive a copy of their data.
