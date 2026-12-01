# 🏥 MediCare Clinics Risk Assessment Report

![Cybersecurity](https://img.shields.io/badge/Field-Cybersecurity-blue)
![Topic](https://img.shields.io/badge/Topic-Risk%20Assessment-green)
![Purpose](https://img.shields.io/badge/Purpose-Education%20%26%20Research-lightgrey)

---

## 📌 Document Control

| Field | Details |
|---|---|
| **Prepared By** | Damilola Bello |

**Risk Summary:**

MediCare Clinics recently adopted a cloud-based Electronic Health Records (EHR) system to improve patient care and operational efficiency. While the system has delivered measurable benefits, several practices and control gaps expose the organization to significant risks affecting patient data confidentiality, system integrity, and service availability.

Key concerns include the use of personal email for sharing sensitive medical data, lack of transparency from the cloud vendor, and increasing regulatory pressure under NDPR and global healthcare data standards. If not addressed, these could lead to data breaches, regulatory penalties, reputational damage, and disruption of critical healthcare services.

This report identifies the most critical risks, evaluates their impact and likelihood, and provides practical, patient-centered mitigation strategies that balance security with clinical efficiency.

---

## 📑 Table of Contents

1. [Risk Register](#risk-register)
2. [Impact Rating](#impact-rating)
3. [Likelihood Rating](#likelihood-rating)

---

## Risk Register

| Risk ID | Risk Description | Asset / Asset Type | Likelihood | Impact | Risk Score | Risk Rating | Owner | Mitigation Strategy |
|---|---|---|---|---|---|---|---|---|
| R-001 | Phishing / Data breach | Patient Record, Brand reputation | High (5) | High (5) | 25.0 | 🔴 Severe | IT, Management | 1. Provide phishing awareness and training to employees<br>2. Disable staff personal email use<br>3. Enable endpoint security |
| R-002 | Denial of Service | Clinic portal | Low (2) | High (5) | 10.0 | 🟢 Minor | IT | 1. Enable redundant systems and backups<br>2. Implement load balancing |
| R-003 | Regulatory non-compliance | Brand reputation, Customer trust, Finance | High (5) | High (5) | 25.0 | 🔴 Severe | Management, Cloud host vendor, GRC analyst | 1. Implement strong encryption for patient data<br>2. Use MFA for system access<br>3. Enforce Role-Based Access Control |
| R-004 | Man-in-the-Middle Attack | Sensitive data and information | Moderate (3) | High (5) | 15.0 | 🟠 Major | IT | 1. Use VPN<br>2. Use end-to-end encryption |

---

## Impact Rating

| Risk ID | Risk Description | Asset / Asset Type | Operational Impact | Data/Information Impact | Financial/Legal Impact | Reputational Impact | Description | Score | Rating |
|---|---|---|---|---|---|---|---|---|---|
| R-001 | Phishing / Data breach | Patient Record, Brand reputation | Minimal impact | Large-scale sensitive data breach | Severe legal penalties and fines | Major reputational damage | Will critically affect public trust in the organization and incur heavy financial burdens from fines and possible lawsuits | 5.0 | Severe |
| R-002 | Denial of Service | Clinic portal | System shutdown | Data inaccessibility | Severe legal penalties | Negative publicity | Affects the availability of patients' data and can have a major effect on patients | 5.0 | Severe |
| R-003 | Regulatory non-compliance | Brand reputation, Customer trust, Finance | Shutdown of the clinic by authorities | Minor | Severe legal penalties and high financial risk | Major reputational damage | Critical impact on the organization | 5.0 | Severe |
| R-004 | Man-in-the-Middle Attack | Sensitive data and information | Errors with medical care from compromised data | Severe compromise in sensitive patients' data | Severe legal penalties | Negative publicity | A compromise in sensitive data can lead to loss of integrity and misinformation, which can affect patients' medical care | 5.0 | Severe |

---

## Likelihood Rating

| Risk ID | Risk Description | Asset / Asset Type | Frequency | Score | Rating |
|---|---|---|---|---|---|
| R-001 | Phishing / Data breach | Patient Record, Brand reputation | Very likely to occur | High (5) | Almost certain |
| R-002 | Denial of Service | Clinic portal | Might occur at some point | Low (2) | Unlikely |
| R-003 | Regulatory non-compliance | Brand reputation, Customer trust, Finance | Certain to occur | High (5) | Almost certain |
| R-004 | Man-in-the-Middle Attack | Sensitive data and information | Likely to occur | Medium (3) | Moderate |

---

