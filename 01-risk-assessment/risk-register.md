# Risk Register - NimbusDesk S.L.

**Organization:** NimbusDesk S.L., Zaragoza, Spain
**Framework:** ISO 27005 (Risk Assessment Method)
**Date:** December 2026
**Author:** Aakanksha

## 1. About the Company
A cloud helpdesk SaaS company in Zaragoza with 30 hybrid employees. It stores customer database, support tickets, and customer login credentials on AWS Europe. If this data leaks, customers lose trust and company may get GDPR fine.

## 2. How I Rated Risks
Score = Likelihood (1-5) x Impact (1-5)
- Likelihood: 1 = Almost never, 5 = Very often
- Impact: 1 = Small problem, 5 = Disaster, company may close

## 3. Risk Register

| ID | Asset | Risk | Likelihood | Impact | Score | Control | Owner |
|---|---|---|---|---|---|---|---|
| R1 | Customer Database | Hacker steals customer data via phishing because MFA is not enabled | 4 | 5 | 20 | MFA for all staff + Phishing training | IT Manager |
| R2 | AWS Infrastructure | Ransomware locks product, customers cannot use helpdesk | 3 | 5 | 15 | Daily backups + Monthly restore test + Anti-malware | IT Manager |
| R3 | Employee Laptop | Laptop stolen at home with customer data, no encryption | 3 | 4 | 12 | Full disk encryption + Remote wipe | IT Manager |
| R4 | Source Code (GitHub) | Ex-employee accesses source code because account not removed | 2 | 4 | 8 | Remove access on last day + Monthly access review | Engineering Lead |
| R5 | CRM Data | CRM vendor breach leaks customer contacts | 2 | 5 | 10 | Vendor security questionnaire + Data Processing Agreement (DPA) | Sales Lead |

## 4. Top Risk & Recommendation
**Highest Risk is R1 (Score 20): Phishing attack stealing customer database.**

Why? Phishing happens very often (Likelihood 4) and if customer data leaks, it is a disaster (Impact 5).

**Recommendation:** Enable MFA for all employees first. MFA means one extra code on phone. Even if hacker steals password, he cannot login.
