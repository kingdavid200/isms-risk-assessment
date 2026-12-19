# ISMS risk assessment: St Jude's School (ISO/IEC 27001)

An information security risk assessment for St Jude's, a fictional UK secondary school. It covers the risk register, Statement of Applicability, a clause-by-clause ISO 27001 status check, and the briefing we gave to "senior leadership" asking for three treatment plans to be signed off.

Group coursework for the Information Risk Management module (UFCFWN-15-M, UWE Bristol), April 2026, by Chukwuebuka David Harris, Cletus Chukwuebuka Eze and Eniayo Oyinloye.

## What's here

| File | What it is |
|---|---|
| [risk-register.md](risk-register.md) | 15 risks with owner, current rating, existing controls, treatment plan, Annex A controls and residual rating |
| [risk-criteria.md](risk-criteria.md) | The 5×5 likelihood × consequence matrix used for every rating |
| [statement-of-applicability.md](statement-of-applicability.md) | Every Annex A control: applicable or not, implementation status, and which risks each one treats |
| [iso27001-clause-status.md](iso27001-clause-status.md) | Status against each requirement in clauses 4–10 |
| [risk-briefing.md](risk-briefing.md) | The leadership briefing: risk profile, FAIR loss estimate for ransomware, and the decisions asked for |

## Headline findings

- **2 critical risks:** staff phishing leading to MIS or Microsoft 365 compromise (R002), and ransomware against the MIS and file servers (R003).
- **Ransomware, quantified with FAIR:** 10,000 Monte Carlo runs gave a 65.1% chance of a loss event within a year, £268K average annualised loss and £1.6M worst case.
- **Biggest quick wins:** MFA on every staff account, EDR plus tested segmented backups, and quarterly access reviews on the MIS and safeguarding system.
- After treatment, 14 of the 15 risks are Medium or Low. Ransomware stays High.

## Method

1. Scoped the ISMS (systems, data, interested parties) per clauses 4.1–4.3.
2. Identified risks per asset and wrote each as a risk statement with an owner.
3. Rated current risk against existing controls, using the matrix in `risk-criteria.md`.
4. Chose treatments, mapped them to ISO/IEC 27001:2022 Annex A, and re-rated the residual risk.
5. Built the SoA from the register, so every applicable control traces back to at least one risk.
6. Quantified the top risk with FAIR to turn a "Critical" label into a number leadership could budget against.

## Notes

- St Jude's is a fictional case study. No real school or personal data is involved.
- The original deliverables were Excel and PowerPoint files; this repo is a Markdown conversion so it can be read on GitHub.
- The SoA checklist layout came from a free StationX template, and the risk register layout from a template supplied for the module.
- Looking back at it: several ratings sit one band below what our own matrix gives. R001, for example, is B/4, which the matrix rates Critical, but we recorded Very High, and R002's residual C/3 should be High rather than Medium. I've left the ratings as submitted rather than quietly change the group's work.
