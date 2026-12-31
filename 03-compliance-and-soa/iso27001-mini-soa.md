# ISO/IEC 27001:2022 Mini Statement of Applicability (SoA)

| Document Metadata | Details |
| :--- | :--- |
| **Document ID** | `NEX-GRC-004` |
| **ISO 27001 Reference** | Clause 6.1.3(d) — Statement of Applicability (Annex A, 2022 Edition) |
| **Scope Covered** | Self-Hosted `frappe/erpnext` (Buying/P2P + ITAM) on AWS Mumbai (`ap-south-1`) & 65 Managed Endpoints |
| **Author** | Megha Thakur |

---

## 1. Purpose & Governance Rule Against "Copy-Paste SoAs"

Under **ISO/IEC 27001:2022 Clause 6.1.3**, an organization does not need to implement every one of the 93 Annex A controls, **but every inclusion and exclusion must be justified against its actual Risk Assessment and ISMS Scope**.

During planning, an internal stakeholder suggested copy-pasting an older 2013 template and marking **Cloud Services (`A.5.23`)** and **Vulnerability Management (`A.8.8`)** as *"Not Applicable"* to save effort. Both exclusions were **rejected**:
* **`A.5.23` cannot be excluded** because ERPNext runs on AWS Mumbai (`ap-south-1`) and Nexora evaluates cloud SaaS/hosting vendors.
* **`A.8.8` cannot be excluded** because self-hosted open-source ERPNext receives public CVEs (`CVE-2026-72909`) with zero vendor patching SLA.

This Mini-SoA documents **26 high-impact ISO/IEC 27001:2022 Annex A controls** across all four 2022 themes (**24 Applicable, 2 Justified Exclusions**), cross-linked directly to Nexora's Risk Register (`risk-register.csv`).

---

## 2. Scoped Annex A Control Selection (ISO/IEC 27001:2022)

### A. Organizational Controls (Theme 5)

| Control Ref | Control Title (2022) | Applicability | Linked Risk(s) | Inclusion / Exclusion Justification | Implementation Status |
| :--- | :--- | :---: | :---: | :--- | :--- |
| **A.5.1** | Policies for information security | **Applicable** | `RSK-03`, `RSK-04` | Mandatory governance baseline establishing Access Control, SoD, Patch, and TPRM expectations approved by top management. | Implemented *(Policy Suite)* |
| **A.5.3** | Segregation of duties | **Applicable** | `RSK-03` | Critical financial/ITGC safeguard preventing one user from creating/editing vendors and approving Purchase Invoices in ERPNext Buying. | In Progress *(RBAC + Weekly Log Check)* |
| **A.5.9** | Inventory of information and other associated assets | **Applicable** | `RSK-06`, `RSK-10` | Required to track all 8 scoped system/data/hardware assets with explicitly assigned Asset Owners (`asset-inventory.csv`). | Implemented |
| **A.5.11** | Return of assets | **Applicable** | `RSK-06` | Directly addresses Nexora's prior loss of 2 resigned employees' laptops by tying ERPNext ITAM asset return to HR final settlement. | Planned *(Days 31–60)* |
| **A.5.12** | Classification of information | **Applicable** | `RSK-05`, `RSK-10` | Required to separate Restricted Supplier Bank/PAN data and Confidential Employee PII from Internal SOP templates before setting permissions. | Implemented |
| **A.5.15** | Access control | **Applicable** | `RSK-04`, `RSK-05` | Enforces role-based access (RBAC) and Least Privilege across ERPNext Buying and ITAM modules. | In Progress |
| **A.5.18** | Access rights | **Applicable** | `RSK-04` | Governs Joiner-Mover-Leaver (JML) provisioning, 24-hour offboarding revocation, and quarterly User Access Reviews (UARs). | In Progress *(CAPA Active)* |
| **A.5.19** | Information security in supplier relationships | **Applicable** | `RSK-09` | Mandates pre-onboarding TPRM due diligence before sharing Restricted vendor or employee data with any hosting/SaaS provider. | Implemented *(Blocked BudgetCloud)* |
| **A.5.20** | Addressing information security within supplier agreements | **Applicable** | `RSK-09` | Requires signed NDA and Data Processing Agreement (DPA) with `<4-hour` breach notification to protect Nexora's CERT-In 6-hour window. | Implemented *(TPRM Gate)* |
| **A.5.23** | Information security for use of cloud services | **Applicable** | `RSK-08`, `RSK-09` | Mandatory for AWS Mumbai hosting governance, Shared Responsibility clarity, and contractual **Cloud Exit / Data Deletion** guarantees. | In Progress |
| **A.5.24** | Information security incident management planning and preparation | **Applicable** | `RSK-08` | Defines escalation chain, evidence preservation, and 6-hour CERT-In reporting procedures with a designated Point of Contact (PoC). | Planned *(Days 31–60)* |
| **A.5.31** | Legal, statutory, regulatory and contractual requirements | **Applicable** | `RSK-08`, `RSK-10` | Ensures ongoing compliance with India's **DPDP Act (DPDPA)**, **CERT-In Directions (2022)**, and GNU GPL-3.0 open-source obligations. | In Progress |
| **A.5.34** | Privacy and protection of PII | **Applicable** | `RSK-05`, `RSK-10` | Protects employee PII (ITAM) and individual vendor PAN/contact data (Buying) via data minimization and redacted audit evidence. | Planned *(Days 61–90)* |

### B. People Controls (Theme 6)

| Control Ref | Control Title (2022) | Applicability | Linked Risk(s) | Inclusion / Exclusion Justification | Implementation Status |
| :--- | :--- | :---: | :---: | :--- | :--- |
| **A.6.3** | Information security awareness, education and training | **Applicable** | `RSK-04`, `RSK-10` | Reduces phishing, credential misuse, and unsafe local spreadsheet handling across Nexora's 65 hybrid employees. | Planned *(Days 1–30)* |
| **A.6.5** | Responsibilities after termination or change of employment | **Applicable** | `RSK-04`, `RSK-06` | Requires formal HR-to-IT notification on resignation/role change to trigger 24-hour ERPNext revocation and laptop recovery. | In Progress *(CAPA Active)* |

### C. Physical Controls (Theme 7)

| Control Ref | Control Title (2022) | Applicability | Linked Risk(s) | Inclusion / Exclusion Justification | Implementation Status |
| :--- | :--- | :---: | :---: | :--- | :--- |
| **A.7.10** | Storage media | **Applicable** | `RSK-06`, `RSK-10` | Restricts unauthorized USB transfers of Restricted vendor/PII exports and mandates secure wiping before laptop disposal/reassignment. | Planned *(Days 31–60)* |

### D. Technological Controls (Theme 8)

| Control Ref | Control Title (2022) | Applicability | Linked Risk(s) | Inclusion / Exclusion Justification | Implementation Status |
| :--- | :--- | :---: | :---: | :--- | :--- |
| **A.8.2** | Privileged access rights | **Applicable** | `RSK-05` | Restricts ERPNext `System Manager` and AWS root/admin privileges to 2 named individuals with mandatory audit logging. | Planned *(Days 31–60)* |
| **A.8.5** | Secure authentication | **Applicable** | `RSK-04` | Enforces mandatory TOTP 2FA, password complexity, and account lockout on ERPNext and AWS consoles. | In Progress *(Days 1–30)* |
| **A.8.8** | Management of technical vulnerabilities | **Applicable** | `RSK-01`, `RSK-02` | Mandatory for tracking upstream `frappe/erpnext` GitHub Security Advisories (`CVE-2026-72909`) and enforcing a 14-day High/Critical patch SLA via Staging. | In Progress *(Days 1–30)* |
| **A.8.9** | Configuration management | **Applicable** | `RSK-02`, `RSK-05` | Enforces hardened ERPNext baseline: disabling 13 out-of-scope modules, turning off ad-hoc sharing, and locking default accounts. | In Progress *(Days 1–30)* |
| **A.8.11** | Data masking | **Applicable** | `RSK-05`, `RSK-10` | Protects Restricted vendor bank/PAN fields inside non-privileged views and mandates redaction/dummy data in Staging and audit packs. | Planned *(Days 31–60)* |
| **A.8.13** | Information backup | **Applicable** | `RSK-07` | Automates daily encrypted off-host backups to AWS S3 (`ap-south-1`) with quarterly restoration verification. | Planned *(Days 31–60)* |
| **A.8.15** | Logging | **Applicable** | `RSK-03`, `RSK-08` | Enables ERPNext Version/Audit Trails and 180-day immutable centralized log storage in AWS Mumbai aligned with CERT-In rules. | Planned *(Days 31–60)* |
| **A.8.24** | Use of cryptography | **Applicable** | `RSK-06`, `RSK-07` | Enforces TLS 1.3 in transit, AWS KMS encryption at rest for ERPNext DB/backups, and BitLocker/FileVault full-disk encryption on all 65 laptops. | Planned *(Days 31–60)* |
| **A.8.25** | Secure development life cycle | **Excluded** | N/A | **Valid Scope Exclusion:** Nexora deploys unmodified upstream open-source `frappe/erpnext` (`v15.x`) and writes **zero custom ERP source code** within the scoped ISMS. Upstream development security is assessed via Frappe's `SECURITY.md` and CVE advisories (`A.8.8`). *Trigger:* Any future custom Frappe app development requires re-enabling `A.8.25`. | Not Applicable |
| **A.8.28** | Secure coding | **Excluded** | N/A | **Valid Scope Exclusion:** Directly tied to `A.8.25`—no in-house software coding occurs for the scoped Buying/ITAM ERP deployment. Configuration and patching are governed under `A.8.8` and `A.8.9`. | Not Applicable |

---

## 3. Mini-SoA Summary Totals

* **Total Controls Evaluated in Mini-SoA:** **26 Controls** across all 4 ISO/IEC 27001:2022 Annex A themes
* **Applicable Controls:** **24** *(5 Implemented · 9 In Progress · 10 Planned across Days 1–90)*
* **Justified Exclusions:** **2** (`A.8.25`, `A.8.28` — unmodified open-source deployment with zero custom ERP coding)
