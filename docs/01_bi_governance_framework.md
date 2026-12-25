# Enterprise BI Governance Framework

## 1. Power BI Workspace Architecture & Deployment Pipeline
To prevent uncontrolled edits in production, all enterprise BI assets follow a 3-stage deployment pipeline:
- **DEV (Development):** Restricted to BI Engineers and Data Analysts for modeling, DAX optimization, and unit testing.
- **TEST (UAT):** Read-only for Business Stakeholders to execute User Acceptance Testing and reconcile against legacy extracts.
- **PROD (Production):** Controlled release via Power BI Apps. Direct report editing is disabled for end users.

## 2. Dataset Certification Tiers
| Tier | Label | Owner | Criteria | Usage Policy |
| :--- | :--- | :--- | :--- | :--- |
| **Tier 1** | **Certified** | BI CoE / Data Engineering | Passed automated QA, Star Schema, documented DAX, RLS verified | Official single source of truth for executive decisions |
| **Tier 2** | **Promoted** | Functional Analysts | Validated against business logic, pending formal CoE review | Approved for departmental operational reporting |
| **Tier 3** | **Sandbox** | Self-Service Users | Ad-hoc or exploratory analysis | Not approved for cross-department or executive reporting |

## 3. RACI Matrix for BI Governance
| Activity | BI Consultant / Analyst | Data Engineering | Business Sponsor | End Users |
| :--- | :---: | :---: | :---: | :---: |
| KPI Definition & BRD | **R** | C | **A** | I |
| Snowflake Semantic Views | C | **R/A** | I | I |
| Power BI Model & DAX | **R** | C | I | I |
| Automated QA Reconciliation | **R/A** | C | I | I |
| UAT Sign-Off | C | I | **R/A** | C |
| Legacy Report Sunset | **R** | C | **A** | I |

*(R = Responsible, A = Accountable, C = Consulted, I = Informed)*

## 4. Security & Row-Level Security (RLS)
- Access is managed exclusively through **Microsoft Entra ID (Azure AD) security groups**, never individual user emails.
- **Regional / Club Managers:** Dynamic RLS filters data using `USERPRINCIPALNAME()` mapped to assigned `region_code` or `club_id`.
- **Executives & Finance:** Unrestricted access to aggregated corporate views, with audit logging enabled.
