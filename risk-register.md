# Risk register

15 risks for St Jude's, a fictional UK secondary school used as the case study. Likelihood runs A (almost certain) to E (rare), consequence 1 (insignificant) to 5 (catastrophic); the matrix is in [risk-criteria.md](risk-criteria.md). Control numbers refer to ISO/IEC 27001:2022 Annex A.

## Summary

| ID | Asset | Current rating | Treatment | Residual rating | Due |
|---|---|---|---|---|---|
| R001 | Pupil & staff records (MIS) | Very High | Mitigate | Low | 2026-07-31 |
| R002 | Staff user credentials | Critical | Mitigate | Medium | 2026-05-31 |
| R003 | ICT infrastructure (MIS, file servers, endpoints) | Critical | Mitigate | High | 2026-06-30 |
| R004 | School-issued devices (Chromebooks, iPads, staff laptops) | High | Mitigate | Low | 2026-07-31 |
| R005 | Safeguarding records (CPOMS / MyConcern) | Very High | Mitigate | Medium | 2026-04-30 |
| R006 | Third-party and contractor data access | Very High | Mitigate | Medium | 2026-07-31 |
| R007 | ISMS programme | High | Mitigate | Medium | 2026-09-01 |
| R008 | School internet / pupil-facing devices | High | Mitigate | Medium | 2026-06-30 |
| R009 | MIS data (grades, attendance, SEN flags) | High | Mitigate | Low | 2026-07-31 |
| R010 | SIMS / Arbor / registration systems | Very High | Mitigate | Medium | 2026-06-30 |
| R011 | Paper registers, mark books, safeguarding hard copies | Medium | Mitigate | Low | 2026-05-31 |
| R012 | Parent contact details | High | Mitigate | Low | 2026-04-30 |
| R013 | ISMS policy suite | Low | Mitigate | Low | 2026-09-01 |
| R014 | Internal systems / pupil accounts | High | Mitigate | Medium | 2026-07-31 |
| R015 | Servers, firewalls, endpoints | Very High | Mitigate | Medium | 2026-06-30 |

## Detail

### R001: Pupil & staff records (MIS)

Unauthorised access to sensitive pupil and staff data due to weak need-to-know enforcement on the MIS.

| | |
|---|---|
| Owner | Data Protection Officer |
| Raised by | DPO |
| Raised | 2026-01-15 |
| Likelihood | B (Likely) |
| Consequence | 4 (Major) |
| Current rating | Very High |
| Existing controls | Role-based access exists in SIMS/Arbor but reviews are ad-hoc; no formal quarterly recertification. |
| Existing control areas | A.5.15, A.5.18 |
| Decision | Mitigate |
| Treatment plan | Enforce role-based access on the MIS; DPO-led quarterly access reviews; disable dormant accounts within 24 hours of role change. |
| New control areas | A.5.15, A.5.16, A.5.17, A.5.18 |
| Residual likelihood | D (Unlikely) |
| Residual consequence | 2 (Minor) |
| Residual rating | Low |
| Treatment due | 2026-07-31 |

### R002: Staff user credentials

Staff email credentials compromised via phishing, allowing attackers to pivot into the MIS or Microsoft 365.

| | |
|---|---|
| Owner | ICT Manager |
| Raised by | ICT Manager |
| Raised | 2026-01-15 |
| Likelihood | A (Almost Certain) |
| Consequence | 4 (Major) |
| Current rating | Critical |
| Existing controls | Some staff awareness in place but inconsistent; MFA not enforced on all accounts. |
| Existing control areas | A.6.3, A.5.17 |
| Decision | Mitigate |
| Treatment plan | Mandatory phishing training (KnowBe4 or equivalent) each term; enforce MFA on every staff account; simulated phishing exercise every half-term. |
| New control areas | A.5.17, A.6.3, A.8.5 |
| Residual likelihood | C (Possible) |
| Residual consequence | 3 (Moderate) |
| Residual rating | Medium |
| Treatment due | 2026-05-31 |

### R003: ICT infrastructure (MIS, file servers, endpoints)

Ransomware encrypts the MIS and file servers, locking staff out of registers, safeguarding notes and SEN records.

| | |
|---|---|
| Owner | ICT Manager |
| Raised by | ICT Manager |
| Raised | 2026-01-15 |
| Likelihood | B (Likely) |
| Consequence | 5 (Catastrophic) |
| Current rating | Critical |
| Existing controls | Basic endpoint antivirus in place; backups exist but not segmented or tested. |
| Existing control areas | A.8.7 |
| Decision | Mitigate |
| Treatment plan | Deploy EDR on all endpoints; segmented backups tested monthly (3-2-1 rule); separate privileged admin accounts; 24/7 monitoring via MSSP. |
| New control areas | A.8.7, A.8.8, A.8.9, A.8.13, A.8.16 |
| Residual likelihood | D (Unlikely) |
| Residual consequence | 4 (Major) |
| Residual rating | High |
| Treatment due | 2026-06-30 |

### R004: School-issued devices (Chromebooks, iPads, staff laptops)

School-issued devices lost, stolen or unaccounted for, exposing stored pupil data and enabling unauthorised account access.

| | |
|---|---|
| Owner | ICT Manager |
| Raised by | ICT Manager |
| Raised | 2026-01-15 |
| Likelihood | B (Likely) |
| Consequence | 3 (Moderate) |
| Current rating | High |
| Existing controls | Informal asset list maintained; no MDM; encryption inconsistent across fleet. |
| Existing control areas | A.5.9, A.7.9 |
| Decision | Mitigate |
| Treatment plan | Central asset register with owner assignment; MDM deployment with remote wipe; full-disk encryption mandatory; return-on-exit process embedded in HR offboarding. |
| New control areas | A.5.9, A.5.10, A.7.9, A.8.1, A.8.24 |
| Residual likelihood | D (Unlikely) |
| Residual consequence | 2 (Minor) |
| Residual rating | Low |
| Treatment due | 2026-07-31 |

### R005: Safeguarding records (CPOMS / MyConcern)

A child protection disclosure or safeguarding note is accessed or shared by an unauthorised member of staff, breaching KCSIE and UK GDPR Article 9.

| | |
|---|---|
| Owner | Designated Safeguarding Lead |
| Raised by | DSL |
| Raised | 2026-01-15 |
| Likelihood | C (Possible) |
| Consequence | 5 (Catastrophic) |
| Current rating | Very High |
| Existing controls | CPOMS restricted to DSL team but audit logs reviewed only when incidents escalate; no scheduled review. |
| Existing control areas | A.5.18, A.5.34 |
| Decision | Mitigate |
| Treatment plan | Enforce strict access on CPOMS (DSL/Deputy DSL only); DSL reviews access logs monthly; confidentiality training for all staff at induction and annually. |
| New control areas | A.5.3, A.5.15, A.5.18, A.5.34, A.8.3 |
| Residual likelihood | E (Rare) |
| Residual consequence | 4 (Major) |
| Residual rating | Medium |
| Treatment due | 2026-04-30 |

### R006: Third-party and contractor data access

Supply teachers, agency staff or external contractors (MIS support, catering, IT) access pupil data without clear security obligations.

| | |
|---|---|
| Owner | School Business Manager |
| Raised by | School Business Manager |
| Raised | 2026-01-15 |
| Likelihood | B (Likely) |
| Consequence | 4 (Major) |
| Current rating | Very High |
| Existing controls | Supplier contracts in place but not all include DPA clauses; supply-staff onboarding varies. |
| Existing control areas | A.5.19, A.5.20 |
| Decision | Mitigate |
| Treatment plan | Data Processing Agreements in every supplier contract; security induction for supply staff; time-limited accounts auto-expiring at end of engagement; annual supplier review. |
| New control areas | A.5.19, A.5.20, A.5.21, A.5.22, A.6.6 |
| Residual likelihood | D (Unlikely) |
| Residual consequence | 3 (Moderate) |
| Residual rating | Medium |
| Treatment due | 2026-07-31 |

### R007: ISMS programme

Information security controls fail because the school has insufficient budget, dedicated staff time, or SLT engagement.

| | |
|---|---|
| Owner | Headteacher / SLT |
| Raised by | Headteacher |
| Raised | 2026-01-15 |
| Likelihood | C (Possible) |
| Consequence | 4 (Major) |
| Current rating | High |
| Existing controls | No named SIRO; security costs absorbed ad-hoc across IT budget; governors not briefed. |
| Existing control areas | A.5.1 |
| Decision | Mitigate |
| Treatment plan | Governors approve annual ISMS budget line; Headteacher named as SIRO; DPO reports to SLT termly; ISMS resourcing reviewed at each governor meeting. |
| New control areas | A.5.1, A.5.2, A.5.4 |
| Residual likelihood | D (Unlikely) |
| Residual consequence | 3 (Moderate) |
| Residual rating | Medium |
| Treatment due | 2026-09-01 |

### R008: School internet / pupil-facing devices

Filtering or monitoring (required by KCSIE) fails, exposing pupils to harmful content or allowing circumvention via VPNs/proxies.

| | |
|---|---|
| Owner | ICT Manager / DSL |
| Raised by | DSL |
| Raised | 2026-01-15 |
| Likelihood | C (Possible) |
| Consequence | 4 (Major) |
| Current rating | High |
| Existing controls | Filtering in place via current provider; weekly reports generated but not systematically reviewed; no independent annual check. |
| Existing control areas | A.8.23 |
| Decision | Mitigate |
| Treatment plan | Use certified filtering provider (Smoothwall/Securus/equivalent); DSL reviews weekly reports; independent annual effectiveness review; VPN/proxy category blocked at firewall. |
| New control areas | A.8.23, A.8.16, A.5.35 |
| Residual likelihood | D (Unlikely) |
| Residual consequence | 3 (Moderate) |
| Residual rating | Medium |
| Treatment due | 2026-06-30 |

### R009: MIS data (grades, attendance, SEN flags)

Pupil records (grades, attendance, SEN or medical flags) altered without authorisation, leading to misinformed academic or safeguarding decisions.

| | |
|---|---|
| Owner | Data Manager |
| Raised by | Data Manager |
| Raised | 2026-01-15 |
| Likelihood | C (Possible) |
| Consequence | 4 (Major) |
| Current rating | High |
| Existing controls | Write access broadly held across teaching staff; change logs retained but not reviewed. |
| Existing control areas | A.5.33, A.8.15 |
| Decision | Mitigate |
| Treatment plan | Restrict write access to named roles; retain MIS change audit log for 3 years; annual integrity check sampled by DPO; grade change workflow with line-manager sign-off. |
| New control areas | A.5.15, A.5.33, A.8.3, A.8.15 |
| Residual likelihood | E (Rare) |
| Residual consequence | 3 (Moderate) |
| Residual rating | Low |
| Treatment due | 2026-07-31 |

### R010: SIMS / Arbor / registration systems

Core systems (MIS, registers, exams platform) unavailable during the school day, disrupting safeguarding duties (fire register, pupil location).

| | |
|---|---|
| Owner | ICT Manager |
| Raised by | ICT Manager |
| Raised | 2026-01-15 |
| Likelihood | B (Likely) |
| Consequence | 4 (Major) |
| Current rating | Very High |
| Existing controls | Cloud MIS with vendor SLA but no tested offline fallback; BC plan is paper-only. |
| Existing control areas | A.5.30 |
| Decision | Mitigate |
| Treatment plan | Documented offline register fallback (printed class lists, manual sign-in); ICT continuity plan tested each term; vendor SLA reviewed annually; secondary backup of attendance data. |
| New control areas | A.5.29, A.5.30, A.8.13, A.8.14 |
| Residual likelihood | D (Unlikely) |
| Residual consequence | 3 (Moderate) |
| Residual rating | Medium |
| Treatment due | 2026-06-30 |

### R011: Paper registers, mark books, safeguarding hard copies

Sensitive paper documents (registers, pupil files, safeguarding hard copies) lost, stolen or left visible to unauthorised people.

| | |
|---|---|
| Owner | Office Manager |
| Raised by | Office Manager |
| Raised | 2026-01-15 |
| Likelihood | C (Possible) |
| Consequence | 3 (Moderate) |
| Current rating | Medium |
| Existing controls | Lockable filing cabinets in main office; clear desk practice inconsistent across classrooms. |
| Existing control areas | A.7.7 |
| Decision | Mitigate |
| Treatment plan | Clear desk policy enforced; lockable storage for all safeguarding files; confidential waste contract in place; classification labels applied to sensitive paperwork. |
| New control areas | A.5.12, A.7.7, A.7.10 |
| Residual likelihood | D (Unlikely) |
| Residual consequence | 2 (Minor) |
| Residual rating | Low |
| Treatment due | 2026-05-31 |

### R012: Parent contact details

Staff email to parents uses To or Cc instead of Bcc, disclosing parental email addresses to the wider parent body (common reportable breach to the ICO).

| | |
|---|---|
| Owner | Office Manager / DPO |
| Raised by | DPO |
| Raised | 2026-01-15 |
| Likelihood | B (Likely) |
| Consequence | 3 (Moderate) |
| Current rating | High |
| Existing controls | No central mail-merge tool; reliance on individual staff discipline; one near-miss in prior year. |
| Existing control areas | A.5.14 |
| Decision | Mitigate |
| Treatment plan | Adopt mail-merge tool (ParentMail / SchoolPing / equivalent); Outlook rule warning when emailing >20 external recipients; DPO-led refresher training each term; reportable-breach procedure documented. |
| New control areas | A.5.14, A.6.3, A.8.12 |
| Residual likelihood | D (Unlikely) |
| Residual consequence | 2 (Minor) |
| Residual rating | Low |
| Treatment due | 2026-04-30 |

### R013: ISMS policy suite

Security, acceptable use and data protection policies become outdated, no longer reflecting current systems (cloud tools, BYOD, generative AI use).

| | |
|---|---|
| Owner | DPO / SLT Link |
| Raised by | DPO |
| Raised | 2026-01-15 |
| Likelihood | C (Possible) |
| Consequence | 2 (Minor) |
| Current rating | Low |
| Existing controls | Policies exist but last full review was more than 18 months ago; no version control register. |
| Existing control areas | A.5.1 |
| Decision | Mitigate |
| Treatment plan | Annual policy review cycle with governor ratification; central policy register with version and review date; AI/BYOD addenda incorporated. |
| New control areas | A.5.1, A.5.36, A.5.37 |
| Residual likelihood | E (Rare) |
| Residual consequence | 2 (Minor) |
| Residual rating | Low |
| Treatment due | 2026-09-01 |

### R014: Internal systems / pupil accounts

Staff exfiltrate data on leaving or pupils compromise accounts (prank hacking, shared passwords) due to weak disciplinary follow-through.

| | |
|---|---|
| Owner | Headteacher / HR |
| Raised by | Headteacher |
| Raised | 2026-01-15 |
| Likelihood | C (Possible) |
| Consequence | 4 (Major) |
| Current rating | High |
| Existing controls | Leaver process exists but account disablement often delayed; pupil AUP signed but not routinely enforced. |
| Existing control areas | A.6.4 |
| Decision | Mitigate |
| Treatment plan | Leaver process disables accounts within 24h of last day; clear AUPs for pupils and staff; documented disciplinary procedure enforced; monitoring of privileged account actions. |
| New control areas | A.6.4, A.6.5, A.8.15, A.8.16 |
| Residual likelihood | D (Unlikely) |
| Residual consequence | 3 (Moderate) |
| Residual rating | Medium |
| Treatment due | 2026-07-31 |

### R015: Servers, firewalls, endpoints

Known vulnerabilities on school-managed systems go unpatched, allowing external compromise (a recurring cause of UK school ransomware in 2023-25).

| | |
|---|---|
| Owner | ICT Manager |
| Raised by | ICT Manager |
| Raised | 2026-01-15 |
| Likelihood | B (Likely) |
| Consequence | 4 (Major) |
| Current rating | Very High |
| Existing controls | Patches applied reactively; some end-of-life kit still in service; no vulnerability scanning. |
| Existing control areas | A.8.8 |
| Decision | Mitigate |
| Treatment plan | Monthly patch cycle; critical patches applied within 14 days; automated vulnerability scans quarterly; documented replacement plan for end-of-life hardware and software. |
| New control areas | A.8.8, A.8.9, A.8.32 |
| Residual likelihood | D (Unlikely) |
| Residual consequence | 3 (Moderate) |
| Residual rating | Medium |
| Treatment due | 2026-06-30 |
