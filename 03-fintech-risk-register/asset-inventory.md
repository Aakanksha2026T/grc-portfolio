# Asset Inventory - Fintech Company, Madrid

**Organization:** Fintech Company, Madrid, Spain
**Framework:** ISO 27005 (Risk Assessment Method)
**Date:** December 2026
**Author:** Aakanksha

## 1. About the Company
A fintech company in Madrid. Customers use its app to store and transfer money. It holds customer bank details, passwords, and accounts. If this data leaks, customers lose money and trust, and the company gets a huge GDPR fine.

## 2. How I Classified Assets
- **Restricted:** Leak = disaster, customers lose money. Example: Bank details, passwords
- **Confidential:** Leak = serious damage. Example: Customer support data, transaction data
- **Internal:** Only for employees. Example: Employee laptops

## 3. Asset Inventory

| ID | Asset | Type | Owner | Location | Classification |
|---|---|---|---|---|---|
| A1 | Customer Bank Details & Money | Data | Chief Security Officer | Cloud Database | Restricted |
| A2 | Customer Passwords | Data | IT Manager | Cloud Database (Hashed) | Restricted |
| A3 | Fintech App / Servers | Software | IT Manager | Cloud Servers | Confidential |
| A4 | Customer Support System | Software | Data Protection Officer | Cloud / Support Platform | Confidential |
| A5 | Customer Accounts | Data | Fraud Manager | Cloud Database | Restricted |
| A6 | Customer KYC Documents (ID Proof) | Data | Fraud Manager | Secure Cloud Storage | Restricted |
| A7 | Transaction History Data | Data | Finance Manager | Cloud Database | Confidential |
| A8 | Employee Laptops | Hardware | IT Manager | Office and Home | Internal |
| A9 | Payment Gateway | Software | IT Manager | Third-Party Cloud Service | Confidential |
| A10 | Source Code | Software | Development Lead | GitHub Private Repository | Confidential |

## 4. Most Critical Asset & Recommendation
**Most Critical Asset is A1: Customer Bank Details & Money (Restricted).**

Why? If a hacker steals this, he can transfer customer money to his own account. This is Risk R1, Score 25, the highest risk.

**Recommendation:** Protect A1 first with MFA for all users, fraud detection to block strange transfers, and encryption.
