# Risk Register - PayZaragoza (Fintech App)

**Organization:** PayZaragoza, Zaragoza, Spain - A fintech app where users send money to friends, like Bizum
**Framework:** ISO 27005 (Risk Assessment Method)
**Date:** December 2026
**Author:** Aakanksha

## 1. About the Company
PayZaragoza is a fintech app. It stores customer bank details, passwords, balances, and security details. If this data leaks or money is stolen, customers lose money and trust, and the company can close.

## 2. How I Rated Risks
Score = Likelihood (1-5) x Impact (1-5)
- Likelihood: 1 = Almost never, 5 = Very often
- Impact: 1 = Small problem, 5 = Disaster, company may close

## 3. Risk Register

| ID | Asset | Risk | Likelihood | Impact | Score | Control | Owner |
|----|-------|------|------------|--------|-------|---------|-------|
| R1 | Customer Bank Details & Money | Hacker steals bank details and transfers money to his own account | 5 | 5 | 25 | MFA for all users + Fraud detection (block strange transfers) + Encryption | Chief Security Officer |
| R2 | Customer Passwords | Hacker steals passwords via phishing, logs into accounts | 4 | 5 | 20 | MFA + Phishing training + Strong password policy | IT Manager |
| R3 | Fintech App / Servers | Ransomware locks app, users cannot access their money | 3 | 5 | 15 | Daily backups + Anti-malware + Incident Response Plan | IT Manager |
| R4 | Customer Support System | Employee sends customer bank details to wrong person by mistake | 3 | 4 | 12 | Double-check + Data Loss Prevention + Training | Data Protection Officer |
| R5 | Customer Accounts | Fraudster creates fake account with stolen ID to steal money | 4 | 4 | 16 | KYC verification (check ID) + Monitor new accounts | Fraud Manager |

## 4. Top Risk & Recommendation
**Highest Risk is R1 (Score 25): Hacker steals bank details and transfers money out.**

Why? Fintech apps are attacked very often (Likelihood 5) and if money is stolen, it is a disaster (Impact 5).

**Recommendation:** Enable MFA for all users first + Turn on fraud detection that blocks strange transfers, like a big transfer at 3am to a new account. Even if hacker steals password, he cannot transfer without MFA code.
