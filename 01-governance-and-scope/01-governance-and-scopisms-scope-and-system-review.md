# ISMS Scope Statement & ERPNext Security Review

| Document Metadata | Details |
| :--- | :--- |
| **Document ID** | `NEX-GRC-002` |
| **ISO 27001 Reference** | Clause 4.3 (Determining the Scope), Annex A 5.3 (SoD), Annex A 5.12 (Classification), Annex A 5.23 (Cloud) |
| **Target System Reviewed** | `github.com/frappe/erpnext` (v15.x Self-Hosted on AWS Mumbai `ap-south-1`) |
| **Author** | Megha Thakur |

---

## 1. Real-World System Recon: `github.com/frappe/erpnext`

Before approving production deployment, a technical and governance review of the live `frappe/erpnext` GitHub repository, its `SECURITY.md`, official Frappe documentation, and 2026 GitHub Security Advisories identified five critical baseline facts:

| Recon Area | Verified Repository Findings | GRC & Risk Implication for Nexora |
| :--- | :--- | :--- |
| **Maintainer & License** | Maintained by Frappe Technologies Pvt. Ltd. (Mumbai) under **GNU GPL-3.0**. | Free to self-host, but carries **zero vendor SLA, warranty, or breach liability**. Nexora owns 100% of hardening, uptime, patching, and backups. |
| **Security Policy & EOL (`SECURITY.md`)** | Vulnerabilities are reported privately to `security@frappe.io`. **Versions `<= 14.x` are End-of-Life (EOL)** and receive no security patches. | Nexora must deploy supported **v15.x+** and maintain a formal version-lifecycle tracker so the ERP never slips into EOL. |
| **Verified 2026 High-Severity CVEs** | 1. **`CVE-2026-72909` (`GHSA-p577-cxv9-h82f` — High):** Broken Access Control allowing authenticated users to read financial data across unauthorized companies.<br>2. **`CVE-2026-124314` (`GHSA-w264-5p9f-hfwm` — High):** Missing authorization check in the **CRM module** allowing low-privilege/portal users to read private activity/calendar records; **no workaround—upgrade required**. | Public open-source advisories are scanned quickly by attackers. Delayed patching exposes internet-facing servers, and unused modules (like CRM) directly expand attack surface. |
| **Native Security Controls** | Supports **RBAC**, **2FA (TOTP/Authenticator App)**, password complexity/expiry, IP restrictions, field-level permission masking, **Version/Audit Trails**, and **Backup Encryption**. | Strong capabilities exist, **but are not hardened by default**. IT must explicitly enforce 2FA, lock down the default `Administrator` account, restrict `System Manager` privileges, and disable ad-hoc sharing. |
| **Scoped Data Footprint** | **Buying (P2P):** Supplier Master (PAN, GSTIN, bank accounts, contacts, contracts), PRs, RFQs, POs, GRNs, Purchase Invoices.<br>**IT Assets:** Laptop serial numbers, assigned employees (name/email/ID), warranty/AMC dates, disposal records. | Stores both **Financial/Payment Data** (fraud and SoD risk) and **Personal Data / PII** subject to India's **DPDPA**. |

---

## 2. ISMS Scope Boundary (ISO/IEC 27001:2022 Clause 4.3)

During project kickoff, Operations proposed leaving all 15+ ERPNext modules enabled *"in case teams want to explore them later."* That request was **rejected** to prevent scope creep, reduce audit overhead, and shrink Nexora's attack surface.

### 2.1 In-Scope Systems, Processes & Locations
* **ERPNext Modules (2 Active Modules Only):**
  1. **Buying (Procure-to-Pay / P2P):** Supplier onboarding, Purchase Requests (PR), RFQs, Purchase Orders (PO), Goods Receipt Notes (GRN), and Purchase Invoice verification/approval.
  2. **IT Asset Management (ITAM):** Corporate laptop/hardware inventory, custodian assignment, AMC/warranty tracking, and offboarding return/disposal logs.
* **Supporting Governance Processes:** User Access Management (JML provisioning, RBAC, 2FA, quarterly User Access Reviews), Change & Patch Management (Staging-to-Production), Backup & Restoration, and CERT-In compliant Audit Logging (180-day retention in India).
* **Infrastructure & Sites:** AWS Mumbai (`ap-south-1`) VPC hosting ERPNext (Production + Staging), Nexora's Pune Headquarters network, and 65 corporate-managed laptops accessing ERPNext via VPN/HTTPS.

### 2.2 Explicitly Out-of-Scope (With Security & Audit Justification)

| Excluded Item | Exclusion Justification |
| :--- | :--- |
| **13 Unused ERPNext Modules** *(CRM, HR/Payroll, Manufacturing, Projects, Support, Website/Portal, Quality, Education, Healthcare, etc.)* | **Attack Surface Reduction:** Disabled at application/role level. As demonstrated by **`CVE-2026-124314`** (a High-severity authorization flaw specifically inside ERPNext's CRM module), leaving unused modules active creates unmonitored vulnerabilities and unnecessary audit scope. Any future module activation requires a formal Change Request and Risk Assessment. |
| **Personal Employee Devices (BYOD)** | Accessing ERPNext from unmanaged personal phones or laptops is prohibited by policy and blocked via conditional access/VPN controls. |
| **AWS Physical Data Center Controls** | Physical security, power, cooling, and bare-metal hardware at AWS Mumbai (`ap-south-1`) are operated by AWS and verified annually via AWS's independent **ISO 27001** and **SOC 2 Type II** reports rather than direct Nexora physical audits. |

---

## 3. Data & Asset Classification Baseline (Annex A 5.12)

Before IT configures ERPNext roles or backup rules, all scoped data is classified under Nexora's 4-tier classification scheme:

| Classification Tier | Handling Rule | Scoped ERPNext Examples | Business / Regulatory Rationale |
| :--- | :--- | :--- | :--- |
| **Restricted** *(Highest)* | Strict RBAC (Need-to-Know), mandatory 2FA, encrypted at rest & in transit, masked exports, full audit logging. | **Supplier Master financial records** (Vendor bank accounts, IFSC, PAN, GSTIN, signed pricing contracts), ERPNext Admin/DB credentials, production database backups. | Unauthorized modification enables direct vendor payment fraud; unauthorized disclosure causes severe commercial/legal harm. |
| **Confidential** | Role-restricted access, 2FA required, no external sharing without approval, DPDPA safeguards. | **Employee Laptop Asset Register** (employee full names, IDs, work emails, asset serials), Purchase Invoices, Internal Audit & CAPA logs, User Access Review records. | Contains employee PII (India DPDPA) and internal security/audit posture details that aid targeted phishing or social engineering. |
| **Internal** | Accessible to authenticated Nexora employees only; not for public posting. | **Blank Purchase Request (PR) policy template**, standard Procurement SOPs, ITAM check-in/out forms, general vendor SLA guidelines. | Standard operational guidance with low breach impact, though not intended for external competitors. |
| **Public** | Approved for unrestricted external release. | Approved company website privacy notice, public vendor onboarding inquiry page (none hosted inside internal ERPNext). | Zero confidentiality impact if disclosed. |

---

## 4. Cloud & Open-Source Shared Responsibility Matrix

To resolve the stakeholder misconception that *"Frappe or AWS is liable if our self-hosted ERPNext gets breached,"* Nexora enforces the **Shared Responsibility Model** and one non-negotiable governance rule: **an organization can outsource infrastructure work, never regulatory or audit accountability.**

| Security Domain | AWS (`ap-south-1`) | Frappe Technologies (GPL-3.0) | Nexora CloudTech (Tenant / Owner) |
| :--- | :---: | :---: | :---: |
| Physical data center security, power, cooling, bare-metal hardware | **Responsible** | N/A | Reviews AWS SOC 2 / ISO 27001 annually |
| Virtualization layer & underlying cloud infrastructure | **Responsible** | N/A | Configures VPC, Security Groups & VPN |
| Publishing open-source patches & GitHub Security Advisories | N/A | **Best-Effort** *(No SLA)* | **Accountable** for tracking CVEs & upgrading |
| OS hardening, ERPNext v15.x patching, Staging tests & uptime | Shared *(EC2 host only)* | None | **100% Responsible & Accountable** |
| User accounts (JML), RBAC, 2FA enforcement, P2P SoD & Access Reviews | None | Provides features | **100% Responsible & Accountable** |
| Data classification, encryption keys, encrypted backups & restore tests | Provides tools | Provides features | **100% Responsible & Accountable** |
| **ISO 27001 Audit, India DPDPA & CERT-In 6-Hour Breach Reporting** | None | None | **100% Legally Accountable** |

---

## 5. Procurement Segregation of Duties (SoD) Matrix (Annex A 5.3 & ITGC)

To prevent a repeat of Nexora's duplicate vendor payment incident, ERPNext Buying roles are split so **no single individual can execute conflicting end-to-end financial steps**:

| Conflicting Action Pair (Forbidden for One User) | Fraud / Error Risk Prevented | Enforced ERPNext Role Split |
| :--- | :--- | :--- |
| **Create / Modify Supplier Master (Bank Details)** + **Approve Purchase Invoice / Release Payment** | Prevents an insider from creating a fictitious ("shell") vendor or swapping a real vendor's bank account to divert funds to themselves. | **Procurement Executive** creates vendor draft → **Finance Manager** independently verifies KYC/bank details and approves payout. |
| **Create Purchase Order (PO)** + **Record Goods Receipt Note (GRN)** | Prevents fake delivery confirmation for goods/laptops never physically received. | **Procurement Executive** raises PO → **IT Support / Admin** physically verifies laptops and logs GRN. |
| **Create Purchase Invoice** + **Approve Invoice for Payment** | Prevents duplicate payouts, inflated pricing, or unauthorized disbursements. | **Accounts Payable Clerk** logs invoice (3-way match against PO + GRN) → **Finance Head** approves payment. |

### Small-Team Compensating Control (Practical Reality for a 65-Person Firm)
Because Nexora operates a lean team where strict 4-person separation can face coverage gaps during employee leave:
* If a temporary role overlap is unavoidable, it must be **logged as a documented SoD exception** and paired with two mandatory **Compensating Controls**:
  1. **Secondary Manager Sign-Off** (Operations Head or Managing Director) before any bank payout is released.
  2. **Weekly Independent Audit-Log Review** by Finance reviewing ERPNext's Version/Audit Trail for all Supplier Master bank-detail edits and high-value invoice approvals.
