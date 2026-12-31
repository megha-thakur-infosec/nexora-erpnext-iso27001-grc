# ISO/IEC 27001:2022 Audit Evidence Register

| Document Metadata | Details |
| :--- | :--- |
| **Document ID** | `NEX-GRC-007` |
| **ISO 27001 Reference** | Clause 7.5 (Documented Information), Clause 9.2 (Internal Audit) |
| **Verification Standard** | 5-Point Evidence Check (Timestamp, Uncropped Source/IPE, Full Population, Owner Sign-Off, Policy Match) |
| **Author** | Megha Thakur |

> **Privacy & Portfolio Rule:** All operational evidence items below use anonymized dummy IDs and structured governance artifacts—zero real personal data or live confidential employer records are stored in this repository.

---

## 1. Master Evidence-to-Control Traceability Matrix

| Evidence ID | ISO 27001:2022 Ref | Evidence Description | Repository File Path / Artifact Location | Evidence Type | Verified By | Status |
| :--- | :---: | :--- | :--- | :--- | :--- | :---: |
| **EVD-01** | `Clause 4.1`, `4.2` | Approved Project Charter, Organization Profile & Regulatory Mandate | [`01-governance-and-scope/project-charter-and-org-profile.md`](../01-governance-and-scope/project-charter-and-org-profile.md) | Governance Doc | Megha Thakur (GRC) | **Verified** |
| **EVD-02** | `Clause 4.3`, `A.5.12` | Formal ISMS Scope Statement, ERPNext Recon, Shared Responsibility & SoD Matrix | [`01-governance-and-scope/isms-scope-and-system-review.md`](../01-governance-and-scope/isms-scope-and-system-review.md) | Scope & Recon | Megha Thakur (GRC) | **Verified** |
| **EVD-03** | `A.5.9`, `A.5.12` | Scoped Asset Inventory with Explicit Asset Owners & CIA Ratings (8 Assets) | [`02-assets-and-risk/asset-inventory.csv`](../02-assets-and-risk/asset-inventory.csv) | Register (CSV) | Operations & IT Lead | **Verified** |
| **EVD-04** | `Clause 6.1.2` | 5×5 Information Security Risk Register (10 Risks, Inherent vs. Residual) | [`02-assets-and-risk/risk-register.csv`](../02-assets-and-risk/risk-register.csv) | Register (CSV) | Megha Thakur (GRC) | **Verified** |
| **EVD-05** | `Clause 6.1.3`, `8.3` | Risk Methodology, Executive Summary & 30-60-90 Day Remediation Roadmap | [`02-assets-and-risk/risk-treatment-and-90day-roadmap.md`](../02-assets-and-risk/risk-treatment-and-90day-roadmap.md) | Treatment Plan | Managing Director | **Verified** |
| **EVD-06** | `Clause 9.1` | ISO/IEC 27001:2022 Gap Analysis Matrix (12 Gaps: Clauses 4–10 & Annex A) | [`03-compliance-and-soa/iso27001-gap-analysis.csv`](../03-compliance-and-soa/iso27001-gap-analysis.csv) | Gap Matrix (CSV) | Megha Thakur (GRC) | **Verified** |
| **EVD-07** | `Clause 6.1.3(d)` | ISO/IEC 27001:2022 Mini Statement of Applicability (26 Controls: 24 App / 2 Excl) | [`03-compliance-and-soa/iso27001-mini-soa.md`](../03-compliance-and-soa/iso27001-mini-soa.md) | Mandatory SoA | Managing Director | **Verified** |
| **EVD-08** | `A.5.31` | Cross-Framework Control Mapping (ISO 27001:2022 ↔ NIST CSF 2.0 ↔ ITGC) | [`03-compliance-and-soa/iso27001-nist-csf-mapping.csv`](../03-compliance-and-soa/iso27001-nist-csf-mapping.csv) | Mapping (CSV) | Megha Thakur (GRC) | **Verified** |
| **EVD-09** | `Clause 9.2`, `10.2` | Pre-Stage-2 Internal Audit Findings (`NC-01`, `NC-02`, `OFI-01`), 5-Whys CAPA & `EXC-2026-01` | [`04-audit-capa-and-tprm/internal-audit-capa-exception-memo.md`](../04-audit-capa-and-tprm/internal-audit-capa-exception-memo.md) | Audit & CAPA | Megha Thakur (GRC) | **Verified** |
| **EVD-10** | `A.5.19`–`A.5.23` | TPRM Questionnaire, 3-Option TCO Comparison & BudgetCloud India No-Go Memo | [`04-audit-capa-and-tprm/vendor-tprm-and-procurement-memo.md`](../04-audit-capa-and-tprm/vendor-tprm-and-procurement-memo.md) | TPRM Dossier | Finance Head & MD | **Verified** |
| **EVD-11** | `A.5.1`, `A.5.3`, `A.5.18` | Approved Access Control, JML & Procurement SoD Policy (`NEX-POL-001`) | [`05-policies-and-evidence/access-control-and-sod-policy.md`](./access-control-and-sod-policy.md) | Policy Document | Managing Director | **Verified** |
| **EVD-12** | `Clause 7.5` | Final Quality Assurance & Cross-File Validation Checklist | [`05-policies-and-evidence/qa-validation-checklist.md`](./qa-validation-checklist.md) | QA Sign-Off | Megha Thakur (GRC) | **Verified** |

---

## 2. Companion Hands-On Operational Trackers (External Portfolio Artifacts)

To test **Operating Effectiveness (TOE)** alongside governance documentation, this GRC program integrates with two formula-driven spreadsheet trackers maintained in Google Sheets:

* **Compliance & User Access Review Tracker:** Automates `IF/AND/TODAY()` overdue control flagging, `XLOOKUP` HR-vs-IT leaver reconciliation against the 24-hour offboarding SLA (`A.5.18` / `NC-01`), and owner-level Pivot Table exception dashboards.
* **IT Ops, Asset (ITAM) & Procurement (P2P) Suite:** Tracks corporate laptop assignments/AMC renewals (`AST-04`/`AST-05`) and enforces automated RFQ quote comparisons and 3-way matching (`PO = GRN = Invoice`) supporting `A.5.3` and `A.5.9`.
