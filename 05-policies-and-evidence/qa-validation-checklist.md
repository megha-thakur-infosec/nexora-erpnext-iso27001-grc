# Quality Assurance (QA) & Technical Validation Checklist

| Document Metadata | Details |
| :--- | :--- |
| **Document ID** | `NEX-GRC-008` |
| **Purpose** | Pre-publication cross-file audit verifying ID consistency, risk arithmetic, framework accuracy, and repository hygiene |
| **Validated By** | Megha Thakur |
| **Validation Date** | December 2026 |

---

## 1. Cross-File Consistency & Integrity Audit

| QA Check Area | Verification Question Tested | Audited Result | Status |
| :--- | :--- | :--- | :---: |
| **Asset ID Referential Integrity** | Do all `Asset_ID` values referenced in `risk-register.csv` (`AST-01`–`AST-07`) exist in `asset-inventory.csv` (`AST-01`–`AST-08`) with explicit Asset Owners? | **100% Match** — 8 owned assets logged; all 10 risks map cleanly to valid Asset IDs. | **PASS** |
| **Risk Arithmetic (`L × I`)** | Do all 10 rows in `risk-register.csv` calculate `Inherent_Score = Inherent_L × Inherent_I` and `Residual_Score = Residual_L × Residual_I` accurately? | **100% Verified** — Every inherent (`20,16,20,20,15,16,15,12,20,9`) and residual (`8,2,8,4,4,4,3,3,3,2`) score verified. | **PASS** |
| **Residual <= Inherent Rule** | Does every treated risk show `Residual_Score < Inherent_Score` and fall within Nexora's Risk Appetite (`<= 9`)? | **100% Verified** — Highest residual score is `8` (`RSK-01`, `RSK-03`), strictly below `<= 9` threshold. | **PASS** |
| **Executive Summary Row Reconciliation** | Do the before/after risk counts in `risk-treatment-and-90day-roadmap.md` and `README.md` equal the exact 10 rows in `risk-register.csv`? | **Exact Match** — Inherent (`4 Critical, 4 High, 2 Medium, 0 Low = 10`); Residual (`0 Critical, 0 High, 2 Medium, 8 Low = 10`). | **PASS** |
| **Gap-to-Risk Linkage** | Does every gap in `iso27001-gap-analysis.csv` (`GAP-01`–`GAP-12`) trace to a valid `Risk_ID` and keep Management Clauses (`4–10`) separate from Annex A Controls? | **100% Verified** — 4 Management Clauses (`GAP-01`–`GAP-04`) separated from 8 Annex A gaps (`GAP-05`–`GAP-12`). | **PASS** |
| **Framework Version Accuracy** | Are all control numbers aligned strictly to **ISO/IEC 27001:2022** (not legacy 2013 IDs) and **NIST CSF 2.0** (including the `Govern (GV)` function)? | **100% Verified** — Zero legacy 2013 IDs (`A.9`, `A.12`, `A.17`); NIST CSF 2.0 `GV`, `ID`, `PR`, `DE`, `RS`, `RC` all verified. | **PASS** |
| **SoA Exclusion Discipline** | Are excluded Annex A controls backed by valid scope-based justifications rather than cost/convenience excuses? | **100% Verified** — Only `A.8.25` and `A.8.28` excluded (zero custom ERP coding); `A.5.23` and `A.8.8` retained. | **PASS** |
| **Evidence Link & Privacy Hygiene** | Does every Evidence ID (`EVD-01`–`EVD-12`) point to a valid repo path using strictly anonymized dummy records? | **100% Verified** — All 12 file paths validated; zero real PII or confidential employer records present. | **PASS** |
| **Repository Naming Hygiene** | Are all folders and deliverables strictly lowercase with hyphens (no spaces or mixed-case folder paths) for cross-platform GitHub compatibility? | **100% Verified** — All 5 folders and 13 files follow `lowercase-with-hyphens` naming conventions. | **PASS** |

---

## 2. QA Sign-Off

All cross-file references, risk scoring calculations, framework version citations (`ISO/IEC 27001:2022`, `NIST CSF 2.0`, `India DPDPA`, `CERT-In 2022`), and GitHub relative hyperlinks passed final verification with **zero discrepancies**.
