# Information Security Policy: Access Control, JML & Procurement SoD

| Document Metadata | Details |
| :--- | :--- |
| **Policy ID** | `NEX-POL-001` |
| **Version / Review Cycle** | `1.0` · Annual Review (or upon major ERP/scope change) |
| **Approved By** | Managing Director, Nexora CloudTech Pvt. Ltd. |
| **Policy Owner** | IT & Infrastructure Lead & Finance Head |
| **ISO 27001:2022 Alignment** | `A.5.1`, `A.5.3`, `A.5.15`, `A.5.18`, `A.6.5`, `A.8.2`, `A.8.5` |
| **Author** | Megha Thakur |

---

## 1. Purpose & Scope

This policy establishes mandatory rules for granting, reviewing, and revoking access to Nexora CloudTech's scoped **ERPNext (`v15.x`)** platform (Buying/P2P and IT Asset Management) and underlying **AWS Mumbai (`ap-south-1`)** environment. It applies to all **65 Nexora employees**, contractors, and system administrators.

---

## 2. Core Policy Statements

### 2.1 Role-Based Access Control (RBAC) & Least Privilege (`A.5.15`)
* Access to ERPNext is granted strictly on a **Need-to-Know** and **Least Privilege** basis using predefined role templates (`Procurement Executive`, `IT Support`, `Accounts Payable`, `Finance Approver`).
* Shared or generic user accounts are **strictly prohibited**. Every user must authenticate with an individual named ID so all actions remain attributable in ERPNext's Version/Audit Trail.
* Out-of-scope ERPNext modules (13 unused modules including CRM, HR/Payroll, and Manufacturing) shall remain disabled unless authorized via a formal Change Request and Risk Assessment.

### 2.2 Joiner – Mover – Leaver (JML) Lifecycle (`A.5.18` & `A.6.5`)
* **Joiners (Onboarding):** New ERPNext accounts require a logged IT ticket with **written Department Manager approval** dated *prior* to account creation.
* **Movers (Role Transfers):** When an employee changes departments, previous department permissions must be **removed within 48 hours** of transfer to prevent privilege creep.
* **Leavers (Offboarding):** HR must trigger an automated offboarding ticket **at least 48 hours before** an employee's Last Working Day (LWD). IT must revoke ERPNext, AWS, and corporate VPN access **within 24 hours of LWD** (or **immediately** for involuntary terminations). HR Final Settlement clearance requires confirmed IT access revocation and ERPNext ITAM laptop return (`A.5.11`).

### 2.3 Secure Authentication & Privileged Access (`A.8.2` & `A.8.5`)
* **Mandatory 2FA:** Global **TOTP Two-Factor Authentication (Authenticator App)** is enforced across 100% of active ERPNext and AWS user accounts.
* **Password Baseline:** Minimum 12 characters with complexity enforcement; automatic lockout after 5 consecutive failed attempts.
* **Privileged Accounts:** ERPNext `System Manager` and AWS administrative privileges are restricted to **maximum 2 named IT administrators**, reviewed quarterly, with the default `Administrator` account hardened and restricted to emergency break-glass use only.

### 2.4 Procurement Segregation of Duties — SoD (`A.5.3`)
* No single employee may hold conflicting end-to-end permissions in ERPNext Buying:
  1. **Vendor Master Maintenance** (creating/editing vendor bank details or PAN) is separated from **Purchase Invoice Approval / Payout**.
  2. **Purchase Order (PO) Creation** is separated from **Goods Receipt Note (GRN) Verification**.
  3. **Purchase Invoice Entry** is separated from **Payment Release Approval** (3-way match required: `PO = GRN = Invoice`).
* **Small-Team Compensating Control:** Where temporary leave requires an unavoidable overlap, the overlap must be documented and paired with **secondary manager sign-off** plus a **logged weekly Finance review** of ERPNext Version/Audit Trails.

### 2.5 Periodic User Access Reviews — UAR (`A.5.18`)
* **Quarterly UAR:** Every quarter, IT exports the complete, uncropped ERPNext active user and privileged-role list for Department Manager and Finance Head review.
* Any unauthorized, excess, or dormant (>60 days inactive) account flagged during UAR must be removed within **3 business days**, with timestamped removal tickets archived as audit proof.

---

## 3. Policy Exceptions & Compliance

* **No Unilateral Exceptions:** No employee or junior analyst may grant informal exemptions to this policy. Any temporary deviation requires a documented **Policy Exception (`EXC-YYYY-NN`)** with active **Compensating Controls**, a **strict expiry date**, and written sign-off from the designated **Risk Owner (Managing Director)**.
* **Acknowledgment (`A.5.1`):** All employees must review and electronically acknowledge this policy upon onboarding and annually thereafter. Non-compliance is tracked via Nexora's CAPA process (`Clause 10.2`).
