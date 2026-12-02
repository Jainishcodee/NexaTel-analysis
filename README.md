# NexaTel Customer Churn Analytics

End-to-end customer churn analytics project for **NexaTel Digital Services Pvt. Ltd.**, analyzing **~757,000 records across 24 interconnected tables** to identify why subscribers are leaving, quantify revenue at risk, and recommend targeted 90-day retention actions.

---

## Project Structure & Deliverables

| Phase | Deliverable | Description |
|---|---|---|
| **Phase 1** | `Phase1_DataCleaning_Jainish.ipynb` | Profiles all 24 CSVs, reconciles against `data_quality_issue_log.csv`, validates 34 foreign keys, and exports clean tables to `cleaned_data/`. |
| **Phase 2** | `Phase2_EDA_Jainish.ipynb` & `eda_charts/` | 10 annotated EDA charts (saved as PNGs) exploring churn across tenure, billing cycles, complaints, segments, states, data usage, ARPU, network quality, and retention campaigns. |
| **Phase 3** | `Phase3_KPIs_Jainish.ipynb` | Calculates all 10 board KPIs plus the **Bonus Monthly Cohort Retention Analysis** (`chart_11_cohort_retention_heatmap.png` & CSV summaries in `cleaned_data/`). |
| **Phase 4** | `Phase4_Dashboard_Jainish.xlsx` | 5-page interactive Excel dashboard (`Page1_Executive_Overview`, `Page2_Customer_Segment`, `Page3_Service_Support`, `Page4_Network_Regional`, `Page5_Campaigns_Revenue`) with KPI cards, filterable Excel tables, 13 native charts, conditional formatting heat-tables, and insight callout boxes. |
| **Phase 4** | `Phase4_Report_Jainish.docx` | 2–3 page plain-language Management Summary Report addressed to the Chief Customer Officer. |

### Reference & Supporting Files
- `NexaTel_Project_PRD.docx` — Project brief, phase tasks, KPI definitions, and rubric.
- `NexaTel_Data_Dictionary.docx` & `NexaTel_ERD.pdf` — Table/column definitions and Entity Relationship Diagram.
- `schema.sql` — SQL schema across 24 tables with primary and foreign key definitions.
- `data_quality_issue_log.csv` — Reference log of 20 intentionally injected data quality issues.
- `cleaned_data/` — 23 cleaned analytical CSVs, `quarantine_orphan_payments.csv`, and KPI summary tables (`kpi_summary.csv`, `segment_kpi_summary.csv`, `monthly_kpi_trend.csv`, `cohort_retention_monthly.csv`).

---

## Key Findings & KPI Snapshot

- **Customer Base:** **19,000** unique customers (**15,494** Active / **3,506** Churned; **18.45%** cumulative churn).
- **Monthly Churn Trend:** Nearly tripled from **0.44%** (Apr 2025) to **1.26%** (Mar 2026), with the **Mass** segment reaching **2.49%** in Mar 2026 (breaching the `< 2.10%` target).
- **Revenue & CLV:** Active Subscription MRR is **Rs.15.03M** (Primary-Plan MRR: **Rs.13.29M**), Blended ARPU is **Rs.857.95**, Blended CLV (70% GM) is **Rs.47,664** (Premium **Rs.61,806** vs. Mass **Rs.7,034**), and cumulative MRR lost to churn is **Rs.2.25M/month** (**Rs.27.06M annualized**).
- **Top Churn Drivers:**
  1. **Early-Tenure & Monthly Billing Exposure:** **74.90%** churn in the `0–3m` tenure band (vs. **8.33%** at `3y+`), sharp retention decay in late-2025 cohorts, and **3.14×** higher churn on Monthly (**22.54%**) vs. Annual (**7.17%**) plans.
  2. **Unresolved Complaints & Support Friction:** **44.31%** of complaints remain unresolved; churn climbs from **15.11%** (`0` unresolved) to **48.32%** (`3+` unresolved). Overall FCR is **40.41%** (**70.22%** on resolved tickets vs. `> 78%` target).
  3. **Localized Network Black Spots:** Churn rises to **28.16%** when dropped-call rates exceed `5%` (vs. **14.29%** under `1%`), led by the **East** region (**19.67%** churn, **2.67%** avg dropped calls) and **Odisha** (**21.62%** churn).
- **Immediate Retention Opportunity:** **1,181** active high-risk customers account for **Rs.820,198/month** (**Rs.9.84M/year**) in recurring revenue at risk; **Plan Upgrade** offers achieved the highest retention (**85.24%**), while Postpaid & Fiber contract renewal (**76.52%**) trails the `> 88%` target.

---

## Tech Stack
- **Python:** `pandas`, `numpy`, `matplotlib`, `openpyxl`, `python-docx`, `nbformat`
- **Reporting & Visualization:** Microsoft Excel (`.xlsx`), Microsoft Word (`.docx`), Jupyter Notebooks (`.ipynb`)

---

## Challenges Encountered
- **Navigating 24 Interconnected Tables:** Mapping primary and foreign keys across 757k records, preserving `+91` phone and 6-digit PIN formatting, fixing mixed `DD-MM-YYYY` and `YYYY/MM/DD` dates, and distinguishing genuine operational backlogs (`44.31%` unresolved complaints) from injected data errors.
- **Advanced Excel Dashboarding:** Moving beyond basic spreadsheets to build a 5-page executive dashboard using gridless layouts, merged KPI cards, named Structured Excel Tables (`tbl_*`) for interactive filtering, custom `"Rs."#,##0` / `0.00"%"` formatting, 3-color conditional formatting heat-tables, and 13 cleanly anchored native charts.
