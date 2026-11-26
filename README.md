# 🛡️ Penetration Testing Report

## 1. Engagement Overview

| Field | Details |
|---|---|
| **Client** | Mediroza General Hospital |
| **Target** | https://medirozahospital.com |
| **Engagement Type** | Black-box Penetration Test |
| **Tester** | Aleer |
| **Report Date** | November 27, 2026 |
| **Authorization** | Written permission granted by client for this engagement (Networkwalks-provided training environment) |

---

## 2. Executive Summary

A comprehensive black-box penetration test was conducted against the Mediroza General Hospital web application (https://medirozahospital.com) to evaluate its security posture across external attack surfaces, authentication mechanisms, and file handling controls. The assessment revealed a critical security posture with severe vulnerabilities that allow unauthenticated attackers to bypass login controls and extract confidential records. Three high-impact security milestones were achieved, including SQL injection authentication bypass, cracking password-protected patient lab reports, and discovering hidden administrative files containing sensitive organizational data.

In plain terms, the single biggest risk to the client is that an external attacker can break into the portal without valid credentials, unlock private patient medical reports, and expose confidential staff salary and shareholder records, resulting in severe privacy breaches and loss of patient trust.

- **Engagement Scope:** Website attack surface, authentication controls, and sensitive file handling.
- **Overall Risk to Client:** Critical Authentication bypass via SQL injection combined with weak file encryption and exposed administrative directories allows complete compromise of confidential patient and corporate data.
- **Key Milestones Achieved:**
  - **M1** (Initial Access): 3 patient lab reports retrieved
  - **M2** (Data Extraction): PDF encryption cracked
  - **M3** (Critical Data Exposure): hidden admin file with staff salaries and shareholder records uncovered

---

## 3. Scope and Methodology

- **Target Domain:** https://medirozahospital.com
- **Rules of Engagement:** Testing was strictly limited to the agreed target domain only. No social engineering, denial-of-service (DoS) testing, or out-of-scope network probing was performed.
- **Testing Approach:** Full black-box penetration test: no prior internal knowledge, source code, or valid credentials were provided. All access was achieved methodically through external reconnaissance, directory enumeration, and application-level vulnerability testing.

---

## 4. Tools Used

| Tool | Purpose |
|---|---|
| **Kali Linux** | Primary penetration testing operating system used for reconnaissance, scanning, and exploitation. |
| **Gobuster** | Directory and file brute-forcing utility used to enumerate hidden endpoints, admin paths, and unlinked files. |
| **SQLMap / Manual SQLi Payloads** | Used to detect and exploit SQL injection vulnerabilities in authentication input fields. |
| **John the Ripper / pdfcrack** | Password auditing and PDF decryption utilities used to crack password-protected patient lab report PDFs. |
| **cURL / Browser DevTools** | Used to inspect HTTP responses, session handling, file metadata, and direct document downloads. |

---

## 5. Findings and Proof of Exploitation

### M1: Initial Access (3 Confidential Patient Lab Reports)

**Vulnerability Identified:** SQL Injection Authentication Bypass

### M2: Data Extraction (Cracking File Encryption)

**Encryption Type Found:** Standard PDF Password Security

### M3: Critical Data Exposure (Salaries and Shareholder Details)

**How Exposure Was Found:** Conducted forced browsing and directory/file enumeration using Gobuster alongside administrative path inspection, uncovering an unprotected hidden file linked via an admin directory.

---

## 6. Risk Rating

| # | Vulnerability / Finding | Milestone | Evidence | Potential Impact | Risk Level |
|---|---|---|---|---|---|
| 1 | SQL Injection Authentication Bypass | M1 | Login bypassed via SQLi; 3 patient PDFs downloaded | Unauthenticated attackers gain full portal access and retrieve confidential patient lab reports. | Critical |
| 2 | Weak PDF Password Protection on Patient Records | M2 | Extracted PDF hash cracked; medical PDF opened | Sensitive patient health information (PHI) is exposed once encrypted files are downloaded. | High |
| 3 | Unprotected Admin File & Sensitive Directory Exposure | M3 | Hidden admin file discovered via Gobuster enumeration | Public exposure of internal staff salaries and confidential corporate shareholder records. | Critical |

---

## 7. Recommendations

- **Remediate SQL Injection (M1):** Replace dynamic SQL string concatenation with parameterized queries (prepared statements) across all login and input forms, and enforce strict server-side input validation.
- **Strengthen File Encryption & Access Controls (M2):** Enforce strong, high-entropy passwords and modern AES-256 encryption standards for sensitive medical PDFs, and implement strict role-based access control (RBAC) so files cannot be downloaded without an authorized session.
- **Restrict Admin & Sensitive File Exposure (M3):** Remove sensitive administrative files (staff salaries and shareholder documents) from public web directories, disable directory indexing, and restrict admin endpoints via authentication and IP allowlisting.
- **Patch Management:** Establish a continuous patch management cycle for all web application components, frameworks, and third-party plugins.
- **Ongoing Security Assessments:** Conduct periodic penetration tests and automated vulnerability scans to verify remediation effectiveness and detect new exposures.

---
