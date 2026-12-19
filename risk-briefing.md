# Risk briefing to senior leadership

Summary of the 10-slide briefing we presented, written up as text. The aim was to get three decisions signed off, not to walk through all 15 risks.

## Where the ISMS stands

| ISO 27001 clause | Status |
|---|---|
| 4–5 Context and leadership | Defined |
| 6 Planning (risk assessment) | Managed |
| 7.1 / 7.3 Resources and awareness | Defined |
| 7.2 / 7.4 Competence and communication | Unknown |
| 8 Operations | In progress |
| 9 Performance evaluation | Unknown |
| 10 Improvement | Partial |

Scope: all ICT systems (MIS, file servers, endpoints), safeguarding records, staff and student credentials, third-party access, and parent contact data.

## Risk profile

| Current rating | Risks |
|---|---|
| Critical (2) | R002 phishing, R003 ransomware |
| Very high (5) | R001 MIS access, R005 safeguarding records, R006 contractors, R010 availability, R015 unpatched systems |
| High (6) | R004 devices, R007 resourcing, R008 web filtering, R009 grade tampering, R012 email disclosure, R014 insider |
| Medium / low (2) | R011 paper records, R013 out-of-date policies |

## Ransomware, quantified with FAIR

We ran the ransomware risk (R003) through the FAIR model with 10,000 Monte Carlo simulations:

- 65.1% chance of at least one loss event in the next 12 months
- £268K average annualised loss
- £1.6M worst case

Current gap: basic antivirus only, untested backups, no EDR. Treatment: EDR on every endpoint, segmented 3-2-1 backups tested monthly, separate admin accounts, MSSP monitoring (A.8.7, A.8.8, A.8.9, A.8.13, A.8.16). Residual rating drops from Critical to High.

## Phishing

Almost certain and only partly controlled. Treatment: termly phishing training for all staff, MFA on every Microsoft 365 and MIS account with no exceptions, and a simulated phishing campaign every half-term (A.6.3, A.5.17, A.8.5). Residual rating drops from Critical to Medium.

## Out-of-date policies

Rated low, but included because it's a governance gap the ICO can act on without a breach (UK GDPR Art. 5(2)). Policies hadn't been fully reviewed in 18 months, had no version register, and didn't cover cloud tools, BYOD or generative AI. Treatment: annual review cycle ratified by governors, a central policy register, and AI and BYOD addenda (A.5.1, A.5.36, A.5.37).

## Decisions asked for

| Risk | Decision | Owner | Due | Residual |
|---|---|---|---|---|
| R002 Phishing | Mandate MFA and a phishing simulation programme | ICT Manager | 31 May 2026 | Medium |
| R003 Ransomware | Approve EDR, 3-2-1 backups and MSSP spend | ICT Manager | 30 Jun 2026 | High |
| R013 Policies | Ratify the review cycle and AI/BYOD addenda | DPO / SLT | 1 Sep 2026 | Low |

## References

- FAIR Institute (2024) FAIR-U Workbook for Learners v1.4 Beta
- ISO/IEC 27001:2022 and ISO/IEC 27002:2022
- NCSC (2023) Cyber attacks on schools
- DfE (2023) Keeping Children Safe in Education
- ICO, UK GDPR
