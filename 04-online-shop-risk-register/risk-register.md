# Risk Register - ShopZaragoza (Online Shop)

**Organization:** ShopZaragoza, Zaragoza, Spain - An online clothes shop. Customers buy on the website and pay with cards.
**Framework:** ISO 27005 (Risk Assessment Method)
**Date:** December 2026
**Author:** Aakanksha

## 1. About the Company
ShopZaragoza sells clothes online. It stores customer card details, addresses, and delivery details on its website. If the website is hacked or data leaks, customers lose money and privacy, and the shop loses trust.

## 2. How I Rated Risks
Score = Likelihood (1-5) x Impact (1-5)
- Likelihood: 1 = Almost never, 5 = Very often
- Impact: 1 = Small problem, 5 = Disaster, shop may close

## 3. Risk Register

| ID | Asset | Risk | Likelihood | Impact | Score | Control | Owner |
|----|-------|------|------------|--------|-------|---------|-------|
| R1 | Customer Card Details | Hacker steals card details and places multiple fake orders from customer accounts | 4 | 5 | 20 | PCI-DSS secure payment + MFA + Fraud detection + Never store full card numbers | E-commerce Manager |
| R2 | Website | Hacker uses ransomware to lock website, shop cannot sell, hacker asks for money | 3 | 5 | 15 | Daily backups + Anti-malware + Incident Response Plan | IT Manager |
| R3 | Customer Addresses & Privacy | Customer addresses and personal data leaked, privacy at risk | 3 | 4 | 12 | Encryption + Access control + GDPR privacy policy | Data Protection Officer |
| R4 | Delivery Details | Hacker or fraudster modifies delivery details, orders sent to wrong address | 3 | 3 | 9 | Verify delivery changes with OTP + Track orders + Confirm with customer | Operations Manager |
| R5 | Orders System | Staff sends order to wrong address by mistake | 3 | 3 | 9 | Double-check address + Order confirmation email + Training | Operations Manager |

## 4. Top Risk & Recommendation
**Highest Risk is R1 (Score 20): Hacker steals card details and places fake orders.**

Why? Online shops are attacked very often (Likelihood 4) and if card details are stolen, customers lose money and shop loses trust (Impact 5).

**Recommendation:** Use secure payment (PCI-DSS) and never store full card numbers. Enable MFA for customer accounts and fraud detection to block many orders in a short time. This stops the hacker even if he gets the card.
