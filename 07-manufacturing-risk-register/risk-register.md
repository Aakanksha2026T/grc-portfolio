# Risk Register - Zaragoza Manufacturing Factory

**Organization:** Zaragoza Manufacturing Factory, Zaragoza, Spain - Factory with machines, production lines, secret designs, and worker safety systems
**Framework:** ISO 27005 (Risk Assessment Method)
**Date:** December 2026
**Author:** Aakanksha

## 1. About the Company
Zaragoza Manufacturing Factory produces products using machines, production lines, secret designs and recipes, and worker safety systems. If these systems are hacked or data leaks, production stops, secrets are stolen, and workers can be hurt.

## 2. How I Rated Risks
Score = Likelihood (1-5) x Impact (1-5)
- Likelihood: 1 = Almost never, 5 = Very often
- Impact: 1 = Small problem, 5 = Disaster, factory may close / workers at risk

## 3. Risk Register

| ID | Asset | Risk | Likelihood | Impact | Score | Control | Owner |
|----|-------|------|------------|--------|-------|---------|-------|
| R1 | Production Machines / OT Systems | Hacker stops production machines, factory cannot produce | 3 | 5 | 15 | Isolate OT from IT + Monitoring + Backup control | Plant Manager |
| R2 | Secret Recipe / Design Data | Hacker steals secret recipe or product design | 3 | 5 | 15 | Access control + Encryption + NDA policy | R&D Manager |
| R3 | Worker Safety Systems | Attacker disables safety systems, workers can be hurt | 2 | 5 | 10 | Physical safety checks + Isolate safety systems + Audit | Safety Manager |
| R4 | Supplier & Inventory System | Hacker changes inventory data, factory runs out of raw material | 3 | 4 | 12 | Daily backups + Access control + Verify orders | Supply Chain Manager |
| R5 | Factory IT Network & Email | Phishing email gives hacker access to factory network | 4 | 3 | 12 | Anti-phishing training + MFA + Email filtering | IT Manager |

## 4. Top Risk & Recommendation
**Highest Risks are R1 and R2 (Both Score 15): Machines stopped + Secret design stolen.**

Why? Stopping machines has impact 5 because factory loses money every hour it is down. Stealing secret design also has impact 5 because competitors can copy the product.

**Recommendation:** Separate factory machines (OT) from office IT network first + Encrypt all secret designs + Train workers on phishing. Safety systems (R3) are lower likelihood (2) because they are isolated, but we must still check them physically every day because impact is life safety.
