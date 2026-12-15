# Risk Register - Zaragoza General Hospital

**Organization:** Zaragoza General Hospital, Zaragoza, Spain
**Framework:** ISO 27005 (Risk Assessment Method)
**Date:** December 2026
**Author:** Aakanksha

## 1. About the Hospital
A public hospital in Zaragoza. It stores patient health records, bank details, and staff data. If this data leaks, patients lose privacy and the hospital gets a huge GDPR fine.

## 2. How I Rated Risks
Score = Likelihood (1-5) x Impact (1-5)
- Likelihood: 1 = Almost never, 5 = Very often
- Impact: 1 = Small problem, 5 = Disaster, hospital may close

## 3. Risk Register

| ID | Asset | Risk | Likelihood | Impact | Score | Control | Owner |
|----|-------|------|------------|--------|-------|---------|-------|
| R1 | Patient Health Records | Patient records leaked by hacker via phishing email | 4 | 5 | 20 | MFA for all staff + Phishing training + Encryption | IT Manager |
| R2 | Doctor's Laptop | Laptop with patient records lost / stolen in taxi | 3 | 4 | 12 | Full disk encryption + Remote wipe + Never leave laptop alone | IT Manager |
| R3 | Hospital IT Systems | Ransomware locks all systems, doctors cannot access records | 3 | 5 | 15 | Daily backups + Anti-malware + Incident Response Plan | IT Manager |
| R4 | Patient Email System | Staff sends patient report to wrong email by mistake | 3 | 4 | 12 | Double-check email + Data Loss Prevention + Training | Data Protection Officer |
| R5 | Patient Records | Staff member accesses records of patients they do not treat | 3 | 4 | 12 | Role-based access + Access logs reviewed monthly | Data Protection Officer |

## 4. Top Risk & Recommendation
**Highest Risk is R1 (Score 20): Phishing attack leaking patient records.**

Why? Phishing happens very often (Likelihood 4) and if health + bank data leaks, it is a disaster (Impact 5).

**Recommendation:** Enable MFA for all doctors and nurses first. MFA means one extra code on phone. Even if hacker steals password, he cannot enter without the code. Then do phishing training for all staff.
