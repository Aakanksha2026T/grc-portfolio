# Risk Register - Zaragoza Hotel

**Organization:** Zaragoza Hotel, Zaragoza, Spain - Hotel with guest bookings, passports, payments, and smart room locks
**Framework:** ISO 27005 (Risk Assessment Method)
**Date:** December 2026
**Author:** Aakanksha

## 1. About the Company
Zaragoza Hotel manages guest bookings, passports, credit card payments, and smart room key cards. If these systems are hacked or data leaks, guests lose privacy, money, and trust, and rooms can be opened by attackers.

## 2. How I Rated Risks
Score = Likelihood (1-5) x Impact (1-5)
- Likelihood: 1 = Almost never, 5 = Very often
- Impact: 1 = Small problem, 5 = Disaster, hotel may close / guest safety at risk

## 3. Risk Register

| ID | Asset | Risk | Likelihood | Impact | Score | Control | Owner |
|----|-------|------|------------|--------|-------|---------|-------|
| R1 | Guest Passports & Personal Data | Hacker leaks guest passport and personal data | 4 | 4 | 16 | Encryption + MFA + Access control + GDPR policy | Data Protection Officer |
| R2 | Guest Credit Card Details | Hacker steals guest credit card details from payment system | 3 | 5 | 15 | PCI DSS compliance + Encryption + Tokenization | Finance Manager |
| R3 | Smart Room Locks / Key Cards | Hacker hacks smart locks and opens guest rooms | 2 | 5 | 10 | Strong passwords + Firmware updates + Offline backup keys | Facilities Manager |
| R4 | Booking System | Hacker changes or cancels bookings before guest arrives, guest has no room | 3 | 4 | 12 | MFA + Daily backups + Verify booking changes | Front Desk Manager |
| R5 | Hotel WiFi Network | Hacker uses hotel WiFi to steal guest data or attack other guests | 4 | 3 | 12 | Separate guest WiFi + Strong encryption + Guest login | IT Manager |

## 4. Top Risk & Recommendation
**Highest Risk is R1 (Score 16): Guest passport data leaked.**

Why? Hotels collect passports from every guest and hackers target hotels often (Likelihood 4) and passport leak is very bad for privacy and trust (Impact 4).

**Recommendation:** Encrypt all guest data first + Enable MFA for all staff who access booking and passport systems + Train staff on phishing. Credit card risk (R2) is also critical (Score 15) because impact is 5 - money loss - so we must follow PCI DSS rules.
