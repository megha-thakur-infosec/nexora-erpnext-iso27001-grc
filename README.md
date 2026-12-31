# Nexora CloudTech — ISO/IEC 27001:2022, NIST CSF 2.0, ITGC & TPRM Governance Capstone (`frappe/erpnext`)

> **End-to-End Non-Coding GRC, Risk Management, Internal Audit & IT Procurement Portfolio Project**  
> **Author:** Megha Thakur · Nashik, Maharashtra, India · [LinkedIn](https://linkedin.com/in/megha-thakur-infosec)  
> **Frameworks & Regulations:** ISO/IEC 27001:2022 · NIST CSF 2.0 · ITGC (Access, Change, Ops & SoD) · India DPDP Act (DPDPA) · CERT-In Directions (2022)

---

## Executive Overview

This portfolio simulates an end-to-end **Governance, Risk, and Compliance (GRC)** and **Third-Party Risk Management (TPRM)** readiness engagement for a hypothetical 65-employee Indian B2B SaaS firm (**Nexora CloudTech Pvt. Ltd.**, Pune) preparing for **ISO/IEC 27001:2022** certification while evaluating a self-hosted rollout of the real open-source enterprise platform **[`frappe/erpnext`](https://github.com/frappe/erpnext)** on **AWS Mumbai (`ap-south-1`)**.

Rather than showcasing isolated spreadsheets, this repository demonstrates practical **GRC judgment, scoping discipline, audit evidence verification, CAPA root-cause analysis, and vendor risk trade-offs** grounded in real `frappe/erpnext` documentation (`SECURITY.md`, GNU GPL-3.0 licensing, EOL policies, and real 2026 High-severity advisories **`CVE-2026-72909`** and **`CVE-2026-124314`**).

### Core Governance Problems Solved
1. **ISMS Scope Creep & Attack Surface Reduction (`Clause 4.3`):** Locked only **Buying (P2P)** and **IT Asset Management (ITAM)** In-Scope; forced **13 unused ERPNext modules** Out-of-Scope and disabled during hardening (directly eliminating exposure to CRM flaw `CVE-2026-124314`).
2. **Procurement Fraud & Segregation of Duties (`A.5.3` / ITGC):** Split ERPNext Buying roles so no single user can create/modify Supplier Master bank details and approve invoices, paired with mandatory 3-way matching (`PO = GRN = Invoice`) and a documented weekly Finance log review for small-team coverage.
3. **Cloud & Open-Source Shared Responsibility:** Dispelled the stakeholder myth that Frappe or AWS assumes legal liability—establishing that Nexora owns patching, 2FA, RBAC, backups, DPDPA safeguards, and CERT-In 6-hour breach reporting.
4. **High-Severity CVE Patch Pushback & Policy Exception (`A.8.8`):** Rejected a 90-day deferral on `CVE-2026-72909`, structured a **10-day time-bound exception (`EXC-2026-01`)** with VPN/IP isolation, staging tests, pre-patch backups, and Managing Director sign-off.
5. **Pre-Stage-2 Audit Readiness & 5-Whys CAPA (`Clause 9.2` & `10.2`):** Rejected cropped, undated 2FA screenshots via a **5-Point Evidence Check**, documented 2 unrevoked ex-employee ERPNext accounts (`NC-01`) using the **5 Cs**, and built a permanent HR-to-IT JML CAPA plan.
6. **Vendor TPRM & TCO Go/No-Go (`A.5.19`–`A.5.23`):** Blocked an unvetted low-cost hosting vendor (**BudgetCloud India**) over missing ISO 27001/SOC 2 proof, a vague breach clause violating India's **CERT-In 6-hour rule**, and missing **Cloud Exit / Data Deletion (`A.5.23`)** terms.

---

## Executive Risk Reduction Snapshot (5×5 Matrix)

All **10 tracked risks** in [`risk-register.csv`](./02-assets-and-risk/risk-register.csv) are tied to owned assets in [`asset-inventory.csv`](./02-assets-and-risk/asset-inventory.csv) and sequenced across a **30-60-90 Day Roadmap**. Planned treatments eliminate **100% of Critical and High risks**, bringing every item within Nexora's Risk Appetite (`<= 9`).

| Risk Level | 5×5 Score Range | Inherent Count (Before) | Residual Count (After) | Net Change |
| :--- | :---: | :---: | :---: | :---: |
| **Critical** | 20 – 25 | 4 | 0 | **-4 (-100%)** |
| **High** | 15 – 16 | 4 | 0 | **-4 (-100%)** |
| **Medium** | 8 – 12 | 2 | 2 | **0** *(RSK-01 & RSK-03 reduced from Critical 20 → 8)* |
| **Low** | 1 – 6 | 0 | 8 | **+8** |
| **Total Tracked Risks** | **1 – 25** | **10** | **10** | **QA Reconciled** |

---

## Repository Structure & Key Deliverables

| Folder | Deliverable | Core Competencies Demonstrated |
| :--- | :--- | :--- |
| **`01-governance-and-scope/`** | [`project-charter-and-org-profile.md`](./01-governance-and-scope/project-charter-and-org-profile.md)<br>[`isms-scope-and-system-review.md`](./01-governance-and-scope/isms-scope-and-system-review.md) | ISO Clause 4 Scoping, `frappe/erpnext` Recon, Data Classification (`A.5.12`), AWS/GPL-3.0 Shared Responsibility, P2P SoD (`A.5.3`) |
| **`02-assets-and-risk/`** | [`asset-inventory.csv`](./02-assets-and-risk/asset-inventory.csv)<br>[`risk-register.csv`](./02-assets-and-risk/risk-register.csv)<br>[`risk-treatment-and-90day-roadmap.md`](./02-assets-and-risk/risk-treatment-and-90day-roadmap.md) | Owned Asset Register (`A.5.9`), 5×5 Risk Register (`Clause 6`), Inherent vs. Residual Scoring, 30-60-90 Day Remediation Roadmap |
| **`03-compliance-and-soa/`** | [`iso27001-gap-analysis.csv`](./03-compliance-and-soa/iso27001-gap-analysis.csv)<br>[`iso27001-mini-soa.md`](./03-compliance-and-soa/iso27001-mini-soa.md)<br>[`iso27001-nist-csf-mapping.csv`](./03-compliance-and-soa/iso27001-nist-csf-mapping.csv) | Clause 4–10 vs. Annex A Gap Matrix, Justified Mini-SoA (26 Controls), Cross-Framework Mapping (ISO 27001:2022 ↔ NIST CSF 2.0 ↔ ITGC) |
| **`04-audit-capa-and-tprm/`** | [`internal-audit-capa-exception-memo.md`](./04-audit-capa-and-tprm/internal-audit-capa-exception-memo.md)<br>[`vendor-tprm-and-procurement-memo.md`](./04-audit-capa-and-tprm/vendor-tprm-and-procurement-memo.md) | 5-Point Evidence Validation, 5 Cs Audit Findings (`NC-01`/`NC-02`/`OFI-01`), 5-Whys CAPA, Time-Bound Policy Exception, TPRM Questionnaire & 3-Option TCO Go/No-Go |
| **`05-policies-and-evidence/`** | [`access-control-and-sod-policy.md`](./05-policies-and-evidence/access-control-and-sod-policy.md)<br>[`evidence-register.md`](./05-policies-and-evidence/evidence-register.md)<br>[`qa-validation-checklist.md`](./05-policies-and-evidence/qa-validation-checklist.md) | Executable Access Control & SoD Policy (`NEX-POL-001`), Master Evidence Traceability Matrix (`EVD-01`–`EVD-12`), Final Cross-File QA Validation |

---

## Disclaimer

*Nexora CloudTech Pvt. Ltd.*, employee IDs, audit samples, and vendor quotes (including *BudgetCloud India*) are simulated dummy records created exclusively for an independent GRC portfolio project. Public licensing, architecture, and 2026 CVE references reflect verified documentation from the open-source `frappe/erpnext` repository. No confidential or proprietary employer data is included.
