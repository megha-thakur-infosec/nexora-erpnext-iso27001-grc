# Vendor TPRM Assessment & Executive Procurement Go/No-Go Memo

| Document Metadata | Details |
| :--- | :--- |
| **Document ID** | `NEX-GRC-006` |
| **ISO 27001 Reference** | Annex A 5.19 (Supplier Relationships), A.5.20 (Supplier Agreements), A.5.22 (Monitoring), A.5.23 (Cloud Services & Exit) |
| **Regulatory Alignment** | India DPDP Act (DPDPA) · CERT-In Directions (6-Hour Incident Reporting & 180-Day India Log Retention) |
| **Prepared For** | Managing Director, Finance Head & Operations Head |
| **Author** | Megha Thakur |

---

## 1. Executive Decision Summary

**Request Under Review:** Finance proposed bypassing self-hosted AWS deployment and signing a contract within 24 hours with a low-cost hosting vendor (**BudgetCloud India**) offering managed ERPNext hosting at **50% lower upfront cost**, migrating Nexora's Restricted Supplier Master (bank/PAN) and Confidential Employee Laptop records by Monday.

**GRC & Procurement Verdict:** **NO-GO / BLOCKED on BudgetCloud India.**

* **Core Accountability Rule:** Nexora can outsource server hosting, **never regulatory or audit accountability**. Onboarding an unvetted vendor without independent security assurance, a CERT-In-aligned breach clause, or contractual data deletion exposes Nexora to direct ISO 27001 audit failure and statutory penalties—far outweighing the apparent annual savings.
* **Recommended Path:** Proceed with **Option A (Self-Hosted ERPNext on AWS Mumbai `ap-south-1` with Phase 1 Hardening)**—or, if management prefers zero internal server-patching workload, select **Option C (Compliant Managed Enterprise SaaS — Frappe Cloud / Certified Partner)** rather than cutting security corners.

---

## 2. 3-Option Total Cost of Ownership (TCO) & Security Risk Comparison

*(Illustrative INR estimates for a 65-user Buying + ITAM deployment over 3 years; demonstrates commercial TCO vs. hidden security/compliance risk trade-offs.)*

| Evaluation Criterion | Option A: Self-Hosted on AWS Mumbai *(Recommended)* | Option B: BudgetCloud India *(Cheap Managed — BLOCKED)* | Option C: Compliant Enterprise SaaS *(Approved Fallback)* |
| :--- | :--- | :--- | :--- |
| **Year-1 Direct Cost (Hosting/License)** | ~₹2.40 Lakh *(AWS EC2, RDS, S3 Backups, Staging)* | ~₹1.10 Lakh *(50% cheaper headline quote)* | ~₹4.20 Lakh *(Managed SaaS + SLA + Backups)* |
| **3-Year TCO (Incl. IT Effort & Maintenance)** | ~₹8.40 Lakh *(includes internal IT patch/backup hours)* | ~₹3.60 Lakh direct + **Uncapped breach/audit penalty risk** | ~₹12.60 Lakh *(minimal internal IT server overhead)* |
| **Independent Security Assurance** | **High** — AWS Mumbai holds ISO 27001 & SOC 2 Type II | **FAIL** — No ISO 27001 or SOC 2; refused security questionnaire | **High** — Verified ISO 27001 & SOC 2 Type II reports provided |
| **Data Residency (CERT-In 180-Day Logs)** | **Compliant** — Strictly in AWS `ap-south-1` (Mumbai) | **Unverified** — Refused to guarantee Indian log retention | **Compliant** — Indian region hosting + 180-day log export |
| **Breach Notification SLA (CERT-In 6-Hr Fit)** | **Direct Control** — Internal alerts enable <6-hr CERT-In notice | **CRITICAL FAIL** — *"Notify after internal investigation ends"* | **Compliant** — Contractual **<4-hour** breach notification DPA |
| **Cloud Exit & Data Deletion (`A.5.23`)** | **Full Control** — Nexora owns AWS KMS keys & S3 deletion | **CRITICAL FAIL** — Zero export format or deletion guarantee | **Compliant** — 30-day clean export + Certificate of Destruction |
| **Overall TPRM Risk Rating** | **Medium (8)** *(Within Appetite post-hardening)* | **Critical (20)** *(Exceeds Appetite — Deployment Blocker)* | **Low (4)** *(Lowest Operational Risk)* |

---

## 3. Detailed TPRM Red-Flag Analysis: BudgetCloud India

Pre-contract due diligence (`A.5.19`) identified **three critical blockers** preventing sign-off:

1. **Zero Independent Assurance (`A.5.19`):** BudgetCloud India holds neither ISO/IEC 27001 certification nor a SOC 2 Type II report and refused to complete Nexora's baseline security questionnaire (*"We're too busy—trust us, we have firewalls"*). Unverified verbal assurances fail external ISO 27001 supplier audits immediately.
2. **CERT-In 6-Hour Regulatory Trap (`A.5.20` & `A.5.31`):** BudgetCloud's standard contract states they will notify Nexora *"once their internal investigation concludes"* (often days or weeks later). Under India's **CERT-In Directions (2022)**, Nexora is legally required to report specified cyber incidents within **6 hours** of noticing or being brought to notice—making a vague vendor breach clause a direct statutory compliance failure.
3. **Missing Cloud Exit & Data Destruction Terms (`A.5.23`):** BudgetCloud's contract contains no obligation to return Nexora's Supplier Master bank records or Employee PII in a usable format upon termination, nor to provide written proof of permanent deletion from live servers and backups—violating both **ISO 27001:2022 Annex A 5.23** and **India's DPDPA**.

---

## 4. Condensed Vendor Security Questionnaire (10-Point TPRM Gate)

All third-party vendors handling **Confidential** or **Restricted** data must pass this baseline questionnaire before a Purchase Order (PO) or contract is issued:

| # | TPRM Due Diligence Question | Mandatory Minimum Standard | BudgetCloud India | Option C (Enterprise SaaS) |
| :---: | :--- | :--- | :---: | :---: |
| **1** | Valid **ISO/IEC 27001:2022** or **SOC 2 Type II** report available under NDA? | Yes (current within 12 months) | **No (FAIL)** | **Yes (PASS)** |
| **2** | Data encrypted in transit (**TLS 1.2/1.3**) and at rest (**AES-256**)? | Mandatory | Unverified | **Yes (PASS)** |
| **3** | Supports mandatory **TOTP 2FA / SSO** and granular **RBAC**? | Mandatory | Partial | **Yes (PASS)** |
| **4** | Hosting & 180-day security logs strictly retained inside **India**? | Mandatory (CERT-In alignment) | Unverified | **Yes (PASS)** |
| **5** | Contractual **Breach Notification SLA** under **4 hours**? | Mandatory (supports 6-hr CERT-In rule) | **No (FAIL)** | **Yes (PASS)** |
| **6** | Signed **NDA** and **Data Processing Agreement (DPA)** (DPDPA aligned)? | Mandatory | **Refused (FAIL)** | **Yes (PASS)** |
| **7** | Annual independent **VAPT / Penetration Testing** summary available? | Required for Restricted data | **No (FAIL)** | **Yes (PASS)** |
| **8** | Automated encrypted off-site backups with documented **RTO / RPO**? | RTO <= 24h, RPO <= 24h | Unverified | **Yes (PASS)** |
| **9** | Sub-processors disclosed in writing with prior change notice? | Mandatory | **No (FAIL)** | **Yes (PASS)** |
| **10** | Contractual **Cloud Exit Strategy**: 30-day export + written **Deletion Certificate**? | Mandatory (`A.5.23`) | **No (FAIL)** | **Yes (PASS)** |

---

## 5. Mandatory Security Clauses Required Before Signing Any SaaS/Hosting Contract

Whether Nexora uses AWS (`Option A`) or transitions later to Managed SaaS (`Option C`), Procurement and Legal must verify four non-negotiable contractual attachments (`A.5.20` & `A.5.23`):

* **Non-Disclosure Agreement (NDA):** Protects Restricted vendor pricing contracts, bank details, and internal IT architecture.
* **Data Processing Agreement (DPA):** Defines Nexora as Data Fiduciary and the vendor as Data Processor under India's **DPDPA**, prohibiting secondary data use or unauthorized sub-processing.
* **Incident Notification & SLA Penalty Clause:** Mandates breach notification within **4 hours** (giving Nexora 2 hours to validate and submit to CERT-In within the 6-hour statutory deadline) plus defined uptime SLAs and service credits.
* **Cloud Exit & Data Destruction Clause (`A.5.23`):** Guarantees 30-day post-termination access to export all ERPNext data in standard SQL/CSV format, followed by permanent erasure across primary and backup media with a signed **Certificate of Data Destruction** within 15 days.

---

## 6. Governance Escalation Protocol (If Stakeholder Pushes to Override)

If Finance insists on signing BudgetCloud India strictly on price despite the **NO-GO** verdict, the Junior GRC Analyst follows Nexora's 2nd-Line-of-Defense escalation rule:
1. **Do Not Silently Approve or Ignore:** GRC does not physically control company bank accounts, but never signs off on an unmitigated Critical risk.
2. **Log Formal Risk Objection:** Record the unmitigated vendor risk (`RSK-09`, **Critical — Score 20**) in the Risk Register with documented evidence of all three red flags.
3. **Escalate to Executive Risk Owner:** Submit this Go/No-Go Memo directly to the **Managing Director** so senior leadership either **(a)** upholds the block and funds Option A/C, or **(b)** explicitly accepts legal, audit, and CERT-In liability in writing—creating a clear, auditable governance trail.
