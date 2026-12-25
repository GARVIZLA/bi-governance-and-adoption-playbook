# Business Requirements Document (BRD) & KPI Intake Form

> **Purpose:** Standardize stakeholder requests before any Snowflake view or Power BI report enters development. Prevents scope creep and ambiguous metric definitions.

## 1. Request Metadata
- **Request ID:** `[e.g., BI-2026-042]`
- **Date Submitted:** `[YYYY-MM-DD]`
- **Business Sponsor / Owner:** `[Name & Department]`
- **Target Audience:** `[e.g., Regional Managers, Finance, Executive Team]`
- **Legacy Report Replaced (if any):** `[Report Name / URL / Excel File]`
- **Priority:** `[Critical / High / Medium / Low]`

## 2. Business Problem & Decision Supported
*What specific business decision will this dashboard or KPI enable? What pain point does it solve?*
- `[Describe in 2–3 sentences]`

## 3. KPI Definition Table
| KPI Name | Business Formula (Plain English) | Grain / Level of Detail | Target / Threshold | Data Source (Snowflake) |
| :--- | :--- | :--- | :--- | :--- |
| *e.g., Net Revenue* | *Sum of gross billed amount minus discounts for PAID invoices* | *Club / Day / Tier* | *≥ $1.2M / month* | `BI_SEMANTIC.FACT_MEMBERSHIP_BILLING` |
| | | | | |

## 4. Filtering, Security & Refresh Requirements
- **Required Slicers / Dimensions:** `[e.g., Date Range, Region, Club, Membership Tier]`
- **Row-Level Security (RLS):** `[ ] Corporate (All)   [ ] Regional   [ ] Club-level`
- **Refresh Frequency:** `[ ] Daily (6:00 AM)   [ ] Weekly   [ ] Monthly   [ ] Near Real-Time`
- **Historical Depth Required:** `[e.g., Trailing 24 months]`

## 5. Sign-Off
- **Business Sponsor Approval:** `_____________________` | Date: `__________`
- **BI Lead Review:** `_____________________` | Date: `__________`
