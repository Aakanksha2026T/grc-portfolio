# Risk Register - Zaragoza Airport

**Organization:** Zaragoza Airport, Zaragoza, Spain - Airport with flights, passengers, flight control systems
**Framework:** ISO 27005 (Risk Assessment Method)
**Date:** December 2026
**Author:** Aakanksha

## 1. About the Company
Zaragoza Airport manages planes, passengers, passports, flight schedules, fuel and maintenance data, and flight control systems. If these systems are hacked or data leaks, flights can be delayed, passengers lose privacy, and flight safety is at risk.

## 2. How I Rated Risks
Score = Likelihood (1-5) x Impact (1-5)
- Likelihood: 1 = Almost never, 5 = Very often
- Impact: 1 = Small problem, 5 = Disaster, airport may close / lives at risk

## 3. Risk Register

| ID | Asset | Risk | Likelihood | Impact | Score | Control | Owner |
|----|-------|------|------------|--------|-------|---------|-------|
| R1 | Flight Control System | Hacker hacks flight control system, planes cannot land / take off safely | 2 | 5 | 10 | Isolate flight control from internet + 24/7 monitoring + Backup control | Airport Security Manager |
| R2 | Passenger Passports & Data | Hacker leaks passenger passport and personal data | 4 | 4 | 16 | Encryption + MFA + Access control + GDPR policy | Data Protection Officer |
| R3 | Flight Schedule System | Hacker changes flight schedules, all flights delayed, chaos in airport | 3 | 4 | 12 | Daily backups + Access control + Verify schedule changes | Operations Manager |
| R4 | Plane Fuel & Maintenance Data | Attacker changes fuel or maintenance data, plane flies without proper check | 2 | 5 | 10 | Strict access control + Double-check by engineer + Audit logs | Maintenance Manager |
| R5 | Check-in & Baggage System | Ransomware locks check-in and baggage system, no passenger can check in | 3 | 4 | 12 | Daily backups + Anti-malware + Incident Response Plan | IT Manager |

## 4. Top Risk & Recommendation
**Highest Risk is R2 (Score 16): Passenger passport data leaked.**

Why? Airports store thousands of passports every day and hackers target them often (Likelihood 4) and passport leak is very bad for privacy and trust (Impact 4).

**Recommendation:** Encrypt all passenger data first + Enable MFA for all staff who access passport systems + Train staff on phishing. Flight control is lower likelihood (2) because it is isolated, but we must still monitor it 24/7 because impact is disaster.
