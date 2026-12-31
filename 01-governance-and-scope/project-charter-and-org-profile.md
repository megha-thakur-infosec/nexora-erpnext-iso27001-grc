# Project Charter & Organization Profile

| Document Metadata | Details |
| :--- | :--- |
| **Document ID** | `NEX-GRC-001` |
| **Version** | `1.0` |
| **Date** | December 2026 |
| **Author** | Megha Thakur (Junior GRC & IT Compliance Analyst — Simulated Role) |
| **Location / Profile** | Nashik, Maharashtra, India · [LinkedIn](https://linkedin.com/in/megha-thakur-infosec) |
| **Frameworks Referenced** | ISO/IEC 27001:2022, NIST CSF 2.0, ITGC, India DPDPA, CERT-In Directions (2022) |

> **Portfolio Disclaimer:** Nexora CloudTech Pvt. Ltd. is a hypothetical organization created for an independent GRC portfolio case study. Technical recon, open-source licensing, and 2026 vulnerability advisories (`CVE-2026-72909`, `CVE-2026-124314`) are based on real public documentation from the `frappe/erpnext` GitHub repository. All employee names, vendor quotes, and internal audit evidence are simulated dummy data.

---

## 1. Organization Profile

* **Organization Name:** Nexora CloudTech Pvt. Ltd.
* **Industry:** B2B Cloud Software (SaaS)
* **Headquarters:** Pune, Maharashtra, India
* **Headcount & Work Model:** 65 employees (45 Pune office staff; 20 remote engineering and operations staff)
* **Cloud & IT Environment:**
  * **Endpoints:** 65 corporate-managed laptops (Windows 11 Pro & macOS)
  * **Cloud Infrastructure:** AWS Mumbai Region (`ap-south-1`) for hosting internal business applications and storing Indian compliance logs
  * **Identity & Productivity:** Cloud email/collaboration suite with role-based groups
  * **Proposed Target System:** Self-hosted **Frappe / ERPNext (v15.x)** deployed on AWS EC2 + managed database

---

## 2. Business Problem & Trigger Events

Nexora currently manages IT laptop inventory, vendor AMC renewals, and procurement approvals through scattered emails and local spreadsheets. Two recent operational failures triggered leadership to replace spreadsheets with an ERP platform:

1. **Duplicate Vendor Payment:** Finance identified a duplicate supplier payout caused by informal email approvals and lack of automated 3-way matching or Segregation of Duties (SoD).
2. **Unaccounted Offboarded Assets:** IT lost track of two company laptops belonging to resigned employees due to manual HR-to-IT handoffs and an outdated asset sheet.

To resolve these gaps without high commercial ERP license fees, the Operations Head proposed deploying the open-source **`frappe/erpnext`** platform on Nexora's AWS environment.

---

## 3. Compliance & Regulatory Mandate

Before ERPNext goes live, the deployment must align with four governance requirements:

| Mandate | Key Requirement Impacting ERPNext |
| :--- | :--- |
| **ISO/IEC 27001:2022** | Nexora is targeting external Stage 1 & Stage 2 certification within **9 months**. All in-scope processes require documented scope boundaries (Clause 4), risk assessment (Clause 6), Statement of Applicability (SoA), and auditable evidence. |
| **NIST CSF 2.0** | Adopted alongside ISO 27001 to report security posture to executive management across six functions: *Govern, Identify, Protect, Detect, Respond, Recover*. |
| **India DPDP Act (DPDPA)** | Applies to personal data stored in ERPNext (employee names/emails in Asset Tracking; individual vendor contacts/PAN details in Supplier Master). Requires data minimization, reasonable security safeguards, and deletion upon purpose completion. |
| **CERT-In Directions (2022)** | Mandates **6-hour reporting** of specified cybersecurity incidents, **180-day secure log retention within India** (driving the AWS Mumbai `ap-south-1` hosting decision), NTP clock synchronization, and a designated Point of Contact (PoC). |

---

## 4. Engagement Objectives & Deliverables

This engagement establishes governance **before** production rollout ("Governance Precedes Tooling") through five core objectives:

1. **Define Scope & System Risk Baseline:** Lock a strict ISO 27001 Clause 4.3 boundary for ERPNext, document AWS/Frappe/Nexora Shared Responsibility, and enforce Procurement Segregation of Duties (SoD).
2. **Build Asset & Risk Visibility:** Establish an owned Asset Inventory (`asset-inventory.csv`) and a 5×5 Risk Register (`risk-register.csv`) grounded in real ERPNext vulnerabilities and internal workflow gaps.
3. **Evaluate Compliance & Cross-Map Controls:** Execute an ISO 27001:2022 Gap Analysis, author a justified Mini-SoA, map controls to NIST CSF 2.0 / ITGC, and sequence fixes into a 30-60-90 Day Roadmap.
4. **Test Audit Readiness & CAPA Discipline:** Simulate pre-audit evidence validation, handle repeat offboarding nonconformities via 5-Whys CAPA, and process a time-bound Policy Exception request.
5. **Govern Third-Party Procurement:** Run a Third-Party Risk Management (TPRM) and Total Cost of Ownership (TCO) assessment comparing self-hosting against an unvetted low-cost hosting vendor (**BudgetCloud India**) and a compliant enterprise SaaS option.

---

## 5. Governance Roles & Stakeholders

| Role | Responsibility in Engagement |
| :--- | :--- |
| **Managing Director / CEO** | Executive Sponsor; chairs quarterly Risk Management Committee; approves ISMS budget and high-risk acceptance. |
| **Operations Head** | Business Sponsor for ERPNext rollout; accountable for IT Asset Management workflow and operational adoption. |
| **Finance Head** | Process Owner for Procure-to-Pay (Buying) module; accountable for vendor payments, SoD compliance, and TCO budget. |
| **IT & Infrastructure Lead** | System Owner for AWS hosting, ERPNext installation, 2FA/RBAC configuration, patching, backups, and log retention. |
| **HR Manager** | Process Owner for Joiner-Mover-Leaver (JML) triggers feeding IT access provisioning and 24-hour offboarding revocation. |
| **Junior GRC & IT Compliance Analyst** | Executes scoping, risk scoring, gap analysis, SoA drafting, internal evidence validation, CAPA tracking, and TPRM reviews (2nd Line of Defense). |

---

## 6. Assumptions & Limitations

* Findings, risk scores, and audit samples reflect a **pre-production readiness and simulated internal audit** prior to external ISO 27001 certification.
* Physical server-room inspection for AWS Mumbai data centers is excluded from direct on-site walkthroughs and relies on reviewing AWS's independent **ISO 27001** and **SOC 2 Type II** attestation reports.
* All remediation milestones assume Nexora's existing 65-person budget and lean IT team (2 IT staff + 1 GRC analyst), prioritizing policy, configuration, and low-cost controls before expensive third-party tooling.
