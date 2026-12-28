# Asset Inventory - NimbusDesk S.L.

**Organization:** NimbusDesk S.L., Zaragoza, Spain<br>
**Framework:** ISO 27005 (Risk Assessment Method)<br>
**Date:** December 2026<br>
**Author:** Aakanksha

## 1. About the Company
A cloud helpdesk SaaS company in Zaragoza with 30 hybrid employees. It stores customer database, support tickets, and customer login credentials on AWS Europe. If this data leaks, customers lose trust and company may get GDPR fine.

## 2. How I Classified Assets
- **Restricted:** Leak = disaster, GDPR fine. Example: Customer database, passwords, salary data
- **Confidential:** Leak = serious damage. Example: Source code, finance data
- **Internal:** Only for employees. Example: Employee laptop

## 3. Asset Inventory

| ID | Asset | Type | Owner | Location | Classification |
|---|---|---|---|---|---|
| A1 | Customer Database | Data | IT Manager | AWS Europe | Restricted |
| A2 | Support Tickets | Data | Support Lead | AWS Europe | Confidential |
| A3 | Customer Login Credentials | Data | IT Manager | AWS Europe | Restricted |
| A4 | Source Code | Software | Engineering Lead | GitHub | Confidential |
| A5 | Microsoft 365 Accounts and Email | Software | IT Manager | Microsoft Cloud | Confidential |
| A6 | Employee Laptops | Hardware | IT Manager | Office and Home | Internal |
| A7 | HR and Salary Data | Data | HR Manager | Microsoft 365 SharePoint | Restricted |
| A8 | Finance and Invoice Data | Data | Finance Manager | Accounting Software | Confidential |
| A9 | CRM Data | Data | Sales Lead | CRM Vendor Cloud | Confidential |
| A10 | AWS Infrastructure | Service | IT Manager | AWS Europe | Confidential |

## 4. Most Critical Asset & Recommendation
**Most Critical Asset is A1: Customer Database (Restricted).**

Why? This is the main business asset. If it leaks, customers lose trust and company may get GDPR fine.

**Recommendation:** Protect A1 first with MFA, strong access control, and encryption. Only needed employees should access it.
