# User Acceptance Testing (UAT) & Production Sign-Off Checklist

- **Asset / App Name:** `[e.g., Club Operations & Billing App]`
- **Release Version:** `[e.g., v1.0.0]`
- **Environment Validated:** `TEST / UAT`
- **QA Lead:** `[Name]` | **Business Approver:** `[Name]`

## 1. Functional & Data Reconciliation Gates
- [ ] **Row Counts:** Migrated fact tables match legacy extracts within expected grain rules.
- [ ] **Financial Totals:** Revenue, refunds, and adjustments reconcile within approved tolerance (`<= $0.01` or agreed threshold).
- [ ] **Null & Key Integrity:** Zero null primary/foreign keys or orphaned dimension records.
- [ ] **DAX & Business Logic:** KPIs match approved BRD definitions (including filters, time intelligence, and edge cases).

## 2. Security, Performance & UX Gates
- [ ] **Row-Level Security (RLS):** Verified with test accounts across at least two restricted roles plus one unrestricted role; no data leakage.
- [ ] **Refresh & Latency:** Scheduled dataset refresh completes inside SLA window with zero failures.
- [ ] **Visual & Layout QA:** No truncated labels, broken visuals, overlapping slicers, or mobile view defects.
- [ ] **Deprecation Notice:** Legacy report/export displays sunset banner and pointer to the certified Power BI App.

## 3. Sign-Off Decision
- `[ ] APPROVED FOR PROD`  |  `[ ] APPROVED WITH CONDITIONS`  |  `[ ] REJECTED (Return to DEV)`
- **Notes / Open Defects:** `[List ticket IDs or N/A]`
- **Approver Signature:** `_____________________`  |  **Date:** `__________`
