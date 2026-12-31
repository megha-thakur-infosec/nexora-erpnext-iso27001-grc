# Simulated Internal Audit Report, CAPA Plan & Policy Exception Memo

| Document Metadata | Details |
| :--- | :--- |
| **Document ID** | `NEX-GRC-005` |
| **ISO 27001 Reference** | Clause 9.2 (Internal Audit), Clause 10.2 (Nonconformity & Corrective Action), Annex A 5.18, A.6.5, A.8.5, A.8.8 |
| **Audit Type** | Pre-Stage-2 Internal Readiness Audit (Simulated — ERPNext Buying & ITAM Scope) |
| **Author** | Megha Thakur |

> **Portfolio Note:** All employee IDs, audit dates, and ticket numbers below are simulated dummy records created to demonstrate audit evidence validation, 5 Cs finding documentation, 5-Whys Root Cause Analysis, and Policy Exception governance.

---

## 1. Evidence Validation Gate (5-Point Evidence Check)

During pre-audit evidence collection, the IT team submitted a tightly cropped, undated screenshot showing a single test account with 2FA enabled and requested that Annex A `8.5` be marked **Compliant**. The submission was **rejected** under Nexora's 5-Point Audit Evidence Standard:

| Verification Check | Requirement | Submitted Proof Result | Audit Decision |
| :--- | :--- | :--- | :---: |
| **1. Date & Timestamp** | Visible system date/time proving currency within the audit window | Missing (cropped out) | **FAIL** |
| **2. System & Source (IPE)** | Uncropped screen showing full ERPNext production URL and query/filter parameters | Cropped tightly; unclear if Staging or Production | **FAIL** |
| **3. Completeness (Full Population)** | Full user population export—not a single hand-picked test user | Only 1 user shown out of 65 | **FAIL** |
| **4. Owner & Approval** | Documented reviewer/owner sign-off matching HR/IT records | No owner sign-off attached | **FAIL** |
| **5. Matches Policy Rule** | Proves 100% enforcement of TOTP 2FA across all active accounts | Unverified for remaining 64 users | **FAIL** |

**Action Taken:** Evidence was returned to the IT Lead with exact instructions to supply an uncropped, timestamped full-user 2FA compliance export from ERPNext Production (`AST-01`) alongside an HR-vs-IT leaver reconciliation.

---

## 2. Internal Audit Findings (Documented via the 5 Cs)

### Finding `NC-01` — Unrevoked Ex-Employee Access in ERPNext *(Major Nonconformity Risk — Repeat Pattern)*

| 5 Cs Element | Audit Observation |
| :--- | :--- |
| **Control / Risk Ref** | ISO 27001:2022 `A.5.18` (Access Rights), `A.6.5` (Termination Responsibilities) · Linked Risk: `RSK-04` (`AST-07`) |
| **Criteria** | Nexora Access Control Policy requires all ERPNext and cloud accounts for resigned/terminated personnel to be revoked within **24 hours** of their Last Working Day (LWD). |
| **Condition** | Cross-checking HR's Q3–Q4 2026 leaver list (8 exits) against ERPNext's full active user export revealed **2 resigned employees** (`EMP-1042`, Procurement Executive; `EMP-1058`, IT Coordinator) retained active logins **11 days** and **19 days** past their LWD. This repeated an earlier offboarding breakdown that resulted in 2 unaccounted laptops. |
| **Cause** | HR notified IT of resignations via ad-hoc email without a mandatory ticketing workflow or SLA tracking; both emails were missed during a busy client deployment, and no monthly HR-vs-IT reconciliation existed. |
| **Consequence (Risk)** | Former staff with prior Buying and ITAM privileges could access Restricted Supplier Master bank/PAN details (`AST-02`) or Confidential employee PII (`AST-04`), creating fraud, DPDPA breach, and Stage 2 **Major Nonconformity** exposure. |
| **Recommendation** | Disable both accounts immediately, inspect ERPNext audit logs for post-LWD activity, implement an automated HR-to-IT 24-hour offboarding ticket, and introduce monthly HR-vs-IT reconciliation checks. |

---

### Finding `NC-02` — Incomplete & Unverifiable 2FA Enforcement Proof *(Minor Nonconformity)*

| 5 Cs Element | Audit Observation |
| :--- | :--- |
| **Control / Risk Ref** | ISO 27001:2022 `A.8.5` (Secure Authentication), Clause 7.5 (Documented Information) · Linked Risk: `RSK-04` (`AST-07`) |
| **Criteria** | All active ERPNext users must authenticate via TOTP 2FA, verified by complete, uncropped, timestamped system exports. |
| **Condition** | Initial evidence submitted by IT was cropped and undated; upon re-export of all 65 accounts, **4 non-admin Buying users** still had 2FA disabled because enforcement had been applied manually per user instead of globally. |
| **Cause** | IT configured 2FA user-by-user during pilot onboarding rather than enabling mandatory global 2FA policy enforcement in ERPNext System Settings. |
| **Consequence (Risk)** | Compromised credentials for Buying users could expose supplier contracts and purchase workflows without a second authentication factor. |
| **Recommendation** | Enable global mandatory TOTP 2FA in ERPNext System Settings, enroll the 4 remaining users within 48 hours, and archive an uncropped, timestamped full-population export as re-verification proof. |

---

### Finding `OFI-01` — Formalize Weekly Finance SoD Log Review *(Opportunity for Improvement)*

* **Reference:** `A.5.3` (Segregation of Duties), `A.8.15` (Logging) · Linked Risk: `RSK-03`
* **Observation:** Finance conducts informal weekly reviews of ERPNext Supplier Master bank-detail edits as a lean-team compensating control, but reviews are currently noted verbally without a dated sign-off log.
* **Recommendation:** Log each weekly review in a simple dated tracker (Review Date, Version Logs Checked, Exceptions Found, Finance Head Sign-Off) so external auditors can test **Operating Effectiveness (TOE)** across a 3-month window.

---

## 3. Root Cause Analysis (5-Whys) & CAPA Plan (`NC-01`)

Disabling the two ex-employee accounts is only an immediate **Correction**—it does not stop the failure from recurring. A **5-Whys Root Cause Analysis** was completed with HR and IT to drive permanent **Corrective Action**:

1. **Why** were 2 ex-employees still active in ERPNext 11–19 days after resignation? → *IT never revoked their accounts on their Last Working Day.*
2. **Why** did IT not revoke their accounts on time? → *The IT Coordinator missed HR's resignation emails during a high-volume week.*
3. **Why** could a resignation notification be missed in a shared inbox? → *Offboarding relied on manual free-text emails rather than a tracked ticket with an automated 24-hour SLA alert.*
4. **Why** was there no automated offboarding workflow or catch-all check? → *HR exit clearance did not formally integrate ERPNext access revocation and ITAM laptop return into a mandatory pre-settlement checklist.*
5. **Root Cause:** Absence of a standardized, ticket-driven **HR-to-IT Joiner-Mover-Leaver (JML)** handoff and periodic HR-vs-IT leaver reconciliation.

### Corrective & Preventive Action (CAPA) Tracker

| CAPA ID | Finding | Action Type | Concrete Action | Owner | Target Date | Re-Verification Proof Required | Status |
| :--- | :---: | :--- | :--- | :--- | :---: | :--- | :---: |
| **CAPA-01A** | `NC-01` | **Correction** *(Immediate)* | Disable `EMP-1042` & `EMP-1058` in ERPNext; verify Version/Login logs for zero post-LWD access. | IT Lead | Within 4 hrs | Uncropped, timestamped disabled-user screen + login audit log export | **Closed** |
| **CAPA-01B** | `NC-01` | **Corrective Action** *(Quick Win)* | Add mandatory **ERPNext Revocation & Laptop Return** sign-off line to HR Final Settlement Form + run monthly HR-vs-IT XLOOKUP reconciliation. | HR Manager & GRC Analyst | Day 7 | Updated HR Exit Form + signed Month-1 HR-vs-IT reconciliation sheet | **In Progress** |
| **CAPA-01C** | `NC-01` | **Preventive Action** *(Permanent)* | Configure automated HR-to-IT offboarding ticket triggered 48 hours prior to every employee's LWD with 24-hour SLA escalation. | IT Lead & HR Manager | Day 30 | Test ticket workflow screenshot + 3 consecutive on-time leaver samples | **Planned** |
| **CAPA-02** | `NC-02` | **Corrective Action** | Enable global mandatory TOTP 2FA in ERPNext System Settings and enroll remaining 4 users. | IT Lead | Day 3 | Uncropped, timestamped ERPNext System Settings + 65/65 user 2FA export | **In Progress** |

---

## 4. Policy Exception & Temporary Risk Acceptance Memo (`EXC-2026-01`)

### 4.1 Background & Stakeholder Pushback
Following publication of **`CVE-2026-72909`** (High-severity broken access control flaw in ERPNext; `RSK-01`, Inherent Score = **20 Critical**), the IT Lead requested to **skip patching for 90 days** and asked the GRC Analyst to *"mark the risk as Accepted and close it"* due to an ongoing client launch.

### 4.2 GRC Governance Ruling
* **Permanent / 90-Day Deferral:** **REJECTED.** Public open-source CVEs are actively scanned shortly after disclosure.
* **Unilateral Closure by Junior GRC:** **PROHIBITED.** A Junior GRC Analyst cannot approve Risk Acceptance for a High/Critical risk; only a designated senior **Risk Owner** (Managing Director) may authorize a strictly **time-bound exception** with active compensating controls.

### 4.3 Approved Time-Bound Exception Terms (Maximum 10-Day Staging Window)

| Exception Field | Approved Specification |
| :--- | :--- |
| **Exception ID / Linked Risk** | `EXC-2026-01` · Linked to `RSK-01` (`CVE-2026-72909`, Annex A `8.8`) |
| **Narrow Scope** | Defer live Production upgrade of ERPNext (`AST-01`) **strictly by 10 calendar days** so IT can take a verified pre-patch backup and run regression tests on the Staging server without breaking month-end vendor billing. |
| **Mandatory Compensating Controls** *(Active Immediately)* | 1. **Network Isolation:** Restrict ERPNext Production access strictly to Nexora's corporate **VPN + Pune office static IP allowlist** (block public internet access).<br>2. **Privileged Freeze:** Freeze creation of new Buying/Admin accounts during the 10-day window.<br>3. **Daily Log Monitoring:** IT Lead reviews ERPNext access/error logs daily for anomalous cross-company queries. |
| **Strict Expiry Date** | **10 Calendar Days from Approval** *(Zero auto-renewal; automatic escalation to Managing Director on Day 11 if unpatched)* |
| **Required Sign-Off** | **Risk Owner:** Managing Director *(Written Acceptance Required)* · **Control Owner:** IT & Infrastructure Lead · **Reviewed By:** Megha Thakur (GRC Analyst) |
