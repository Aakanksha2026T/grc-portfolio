# Asset Inventory - Public Hospital, Zaragoza

**Organization:** Public Hospital, Zaragoza, Spain
**Framework:** ISO 27005 (Risk Assessment Method)
**Date:** December 2026
**Author:** Aakanksha

## 1. About the Hospital
A public hospital in Zaragoza. It stores patient health records, bank details, and staff data. If this data leaks, patients lose privacy and the hospital gets a huge GDPR fine.

## 2. How I Classified Assets
- **Restricted:** Leak = disaster, GDPR fine. Example: Patient health records, bank details
- **Confidential:** Leak = serious damage. Example: Staff data, finance data
- **Internal:** Only for employees. Example: Doctor's laptop

## 3. Asset Inventory

| ID | Asset | Type | Owner | Location | Classification |
|---|---|---|---|---|---|
| A1 | Patient Health Records | Data | IT Manager | Hospital Server / Electronic Health Record System | Restricted |
| A2 | Patient Bank and Payment Details | Data | Finance Manager | Finance System | Restricted |
| A3 | Doctor's Laptop | Hardware | IT Manager | Hospital and Outside | Internal |
| A4 | Hospital IT Systems | Software | IT Manager | Hospital Data Centre | Confidential |
| A5 | Patient Email System | Software | Data Protection Officer | Microsoft 365 Cloud | Confidential |
| A6 | Staff HR Data | Data | HR Manager | HR System | Restricted |
| A7 | Medical Devices | Hardware | Medical Engineering Lead | Hospital Wards | Confidential |
| A8 | Pharmacy and Medicine Stock Data | Data | Pharmacy Lead | Pharmacy System | Confidential |
| A9 | Appointment Booking System | Software | IT Manager | Hospital Website / Cloud | Confidential |
| A10 | CCTV Cameras | Hardware | Security Manager | Hospital Building | Internal |

## 4. Most Critical Asset & Recommendation
**Most Critical Asset is A1: Patient Health Records (Restricted).**

Why? This is sensitive health data. If it leaks, patients lose privacy and hospital gets huge GDPR fine.

**Recommendation:** Protect A1 first with MFA, encryption, and strong access control. Only doctors treating the patient should access it.
