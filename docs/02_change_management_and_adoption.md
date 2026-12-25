# Change Management & BI Adoption Strategy

## 1. Legacy Deprecation & Parallel Run Protocol
To build stakeholder trust and eliminate shadow spreadsheets without disrupting daily operations, every migrated asset follows a **4-phase sunsetting timeline**:

| Phase | Duration | Activities | Exit Criteria |
| :--- | :--- | :--- | :--- |
| **1. Soft Launch (UAT)** | Week 1–2 | Power users test the new Power BI App against legacy reports. Log discrepancies in the QA tracker. | Zero critical discrepancies; UAT checklist signed. |
| **2. Parallel Run** | Week 3–6 (30 days) | Both legacy and Power BI reports remain active. Banner added to legacy reports directing users to Power BI. | ≥ 80% of target users viewing the new Power BI asset. |
| **3. Read-Only Freeze** | Week 7–8 | Legacy report refresh is paused; historical snapshots remain accessible in read-only mode. | No blocking escalations from business sponsors. |
| **4. Sunset & Archive** | Week 9+ | Legacy report is removed from production workspaces and archived per compliance policy. | 100% traffic migrated to certified Power BI App. |

## 2. Role-Based Training Tiers
- **Tier A — Executives & Directors (30 min):** Navigating the Power BI App, high-level KPI interpretation, bookmarking, and automated email subscriptions.
- **Tier B — Regional & Operations Managers (60 min):** Applying slicers/filters, drill-through analysis, mobile app usage, and understanding RLS scope.
- **Tier C — Functional Analysts (90 min):** Connecting Excel safely via *Analyze in Excel* to certified Power BI semantic models (no raw CSV exports).

## 3. BI Adoption KPIs (Tracked via Power BI Usage Metrics)
- **Monthly Active Users (MAU) %:** Target ≥ 85% of licensed business users within 60 days post-launch.
- **Legacy Export Reduction:** Target ≥ 70% drop in manual CSV/Excel downloads from legacy systems.
- **Support Ticket Volume:** Track "Data Discrepancy" vs. "How-To" tickets to refine training and data dictionaries.
