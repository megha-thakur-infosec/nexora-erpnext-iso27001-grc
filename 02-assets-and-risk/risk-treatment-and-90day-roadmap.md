# Risk Assessment Methodology, Executive Summary & 30-60-90 Day Roadmap

| Document Metadata | Details |
| :--- | :--- |
| **Document ID** | `NEX-GRC-003` |
| **ISO 27001 Reference** | Clause 6.1.2 (Risk Assessment), Clause 6.1.3 (Risk Treatment), Clause 8.2–8.3 |
| **Linked Files** | [`asset-inventory.csv`](./asset-inventory.csv) · [`risk-register.csv`](./risk-register.csv) |
| **Author** | Megha Thakur |

---

## 1. Risk Scoring Methodology (5×5 Matrix)

Nexora uses a standardized **5×5 qualitative risk matrix** ($\text{Risk Score} = \text{Likelihood} \times \text{Impact}$, range **1–25**) across all in-scope ERPNext assets.

* **Likelihood Scale (1–5):** `1` Rare · `2` Unlikely · `3` Possible · `4` Likely · `5` Almost Certain
* **Impact Scale (1–5):** `1` Negligible · `2` Minor · `3` Moderate · `4` Major · `5` Severe (Fraud, DPDPA/CERT-In breach, or audit failure)

| Score Range | Rating | Mandatory Governance Action |
| :---: | :---: | :--- |
| **20 – 25** | **Critical** | Immediate executive escalation; **deployment blocker** until treated below Risk Appetite. |
| **15 – 16** | **High** | Priority remediation within **30 days**; cannot be accepted without Managing Director written sign-off. |
| **8 – 12** | **Medium** | Remediate within **31–60 days**, or formally accept if within Risk Appetite (`<= 9`) with compensating controls. |
| **1 – 6** | **Low** | Acceptable within Risk Appetite; monitor through routine quarterly reviews. |

* **Nexora Risk Appetite Threshold:** Maximum acceptable residual risk score is **`<= 9`**. Any risk remaining above `9` requires additional controls or formal, time-bound **Managing Director Risk Acceptance**.

---

## 2. Executive Risk Reduction Summary (Before vs. After Treatment)

All **10 tracked risks** (`RSK-01` through `RSK-10`) in [`risk-register.csv`](./risk-register.csv) are summarized below. Executing the planned treatments eliminates **100% of Critical and High risks**, bringing every item within Nexora's Risk Appetite (`<= 9`).

| Risk Level | Score Range | Inherent Count (Before) | Residual Count (After) | Net Change |
| :--- | :---: | :---: | :---: | :---: |
| **Critical** | 20 – 25 | 4 | 0 | **-4 (-100%)** |
| **High** | 15 – 16 | 4 | 0 | **-4 (-100%)** |
| **Medium** | 8 – 12 | 2 | 2 | **0** *(RSK-01 & RSK-03 reduced from Critical to 8)* |
| **Low** | 1 – 6 | 0 | 8 | **+8** |
| **Total Tracked Risks** | **1 – 25** | **10** | **10** | **Verified Match (`risk-register.csv`)** |

> **Analyst Note on Remaining Medium Risks (`RSK-01` & `RSK-03`, Score = 8):** Risk rarely drops to zero in a lean 65-person organization. Self-hosted open-source ERP patching (`RSK-01`) retains residual exposure between CVE publication and staging-tested deployment, and small-team P2P SoD (`RSK-03`) relies on weekly Finance audit-log compensating controls during staff leave. Both sit within Nexora's Risk Appetite (`<= 9`) and are actively monitored.

---

## 3. Phased 30-60-90 Day Remediation Roadmap

Following the core GRC principle that **governance and policies must precede complex technical tooling**, Nexora sequences remediation into three realistic 30-day sprints:

### Phase 1: Days 1–30 — Governance Foundation & Critical Risk Elimination
**Objective:** Lock policies, eliminate deployment-blocking Critical/High risks, and harden ERPNext before production go-live.

| Priority Action | Linked Risks | Action Owner | Deliverable / Proof |
| :--- | :---: | :--- | :--- |
| Approve and publish foundational **Access Control, P2P SoD & Patch Policies** | `RSK-01`, `RSK-03`, `RSK-04` | Managing Director & GRC Analyst | Signed policy suite (`05-policies-and-evidence/`) |
| Complete **ERPNext System Hardening**: disable 13 unused modules, lock default `Administrator`, enforce mandatory TOTP 2FA | `RSK-02`, `RSK-04` | IT & Infrastructure Lead | Hardening checklist + uncropped config screenshots |
| Configure **P2P Segregation of Duties (RBAC)** and mandatory 3-way match (PO–GRN–Invoice) | `RSK-03` | Finance Head & IT Lead | ERPNext Role Permission Matrix + test walkthrough |
| Establish **Staging Environment** + 14-day High/Critical CVE patch SLA; patch `CVE-2026-72909` | `RSK-01` | IT & Infrastructure Lead | Patch log + version confirmation (`v15.x` latest) |
| Formally block **BudgetCloud India** and adopt mandatory **TPRM & DPA checklist** | `RSK-09` | Finance Head & GRC Analyst | Signed Vendor Go/No-Go Memo (`04-audit-capa-and-tprm/`) |

### Phase 2: Days 31–60 — Technical Controls, Logging & Endpoint Safeguards
**Objective:** Automate resilience, endpoint security, CERT-In compliance logging, and offboarding workflows.

| Priority Action | Linked Risks | Action Owner | Deliverable / Proof |
| :--- | :---: | :--- | :--- |
| Restrict `System Manager` role to 2 named admins, enable field-level masking, disable ad-hoc sharing | `RSK-05` | IT Lead & Finance Head | Privileged user export + masking screenshot |
| Roll out **BitLocker / FileVault full-disk encryption** across all 65 laptops and tie ERPNext ITAM return to HR exit clearance | `RSK-06` | IT Lead & Operations Head | Encryption compliance export + updated HR exit checklist |
| Automate **daily encrypted off-host backups** to AWS S3 (`ap-south-1`) with immutability | `RSK-07` | IT & Infrastructure Lead | AWS Backup policy + 30-day job log sample |
| Deploy **180-day immutable audit log retention** in AWS Mumbai, sync NIC/NPL NTP clocks, and appoint **CERT-In PoC** | `RSK-08` | IT Lead & GRC Analyst | Log retention config + 6-hour incident escalation SOP |
| Automate **HR-to-IT 24-hour JML offboarding ticket** workflow | `RSK-04` | HR Manager & IT Lead | Live JML workflow ticket test |

### Phase 3: Days 61–90 — Audit Readiness, Testing & Continuous Improvement
**Objective:** Prove operating effectiveness (evidence over time) ahead of external ISO/IEC 27001:2022 Stage 1 & Stage 2 audits.

| Priority Action | Linked Risks | Action Owner | Deliverable / Proof |
| :--- | :---: | :--- | :--- |
| Decommission legacy local asset/procurement spreadsheets; enforce **DPDPA data minimization** | `RSK-10` | Operations Head | Decommission sign-off + Evidence Register |
| Conduct first **Quarterly User Access Review (UAR)** & **Backup Restoration Drill** | `RSK-04`, `RSK-07` | IT Lead & Finance Head | Signed UAR sheet + Restoration Test Report |
| Run simulated **Internal ISO 27001 Audit**, validate evidence, and close CAPAs | All (`RSK-01`–`RSK-10`) | GRC Analyst | Internal Audit & CAPA Report (`04-audit-capa-and-tprm/`) |
| Convene first **Quarterly Risk Management Committee** to review Residual Risks & SoA | All (`RSK-01`–`RSK-10`) | Managing Director | Management Review minutes (ISO Clause 9.3) |
