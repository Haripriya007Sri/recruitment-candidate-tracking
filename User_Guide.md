# Step-by-Step User Guide — Recruitment & Candidate Tracking System

Welcome! This guide explains how to use `Recruitment_Candidate_Tracking.xlsx` in Microsoft Excel.

---

## 1. Opening the Workbook
1. Double-click `Recruitment_Candidate_Tracking.xlsx` to open it in Microsoft Excel.
2. Click **Enable Editing** if prompted so all formulas, dropdowns, and charts update automatically.

---

## 2. Worksheets Overview
1. **`Dashboard`** — Hiring funnel KPI cards, Job Role-wise Applications table, Final Selection Status & Interview Result summaries, and two charts.
2. **`Candidate_Tracker`** — Master applicant tracker with dropdowns and conditional formatting for Screening Status, Interview Status, and Final Selection Status.
3. **`Interview_Log`** — Round-by-round interview log. Selecting a `Candidate ID` automatically fills `Candidate Name` and `Applied Job Role`.
4. **`Lists`** — Reference table powering all dropdown menus.

---

## 3. Daily Recruitment Workflow

### A. Adding a New Candidate
1. Open **`Candidate_Tracker`** and click the first blank row (row 32).
2. Enter a new **Candidate ID** (e.g., `CAN031`), **Candidate Name**, **Email**, and **Phone Number**.
3. Select **Applied Job Role** from the dropdown and enter **Application Date** (`YYYY-MM-DD`).
4. Update **Resume Screening Status**, **Interview Status**, and **Final Selection Status** using the dropdowns.

### B. Logging an Interview
1. Open **`Interview_Log`** and scroll to the first blank row (row 26).
2. Select the **Candidate ID** from the dropdown — **Candidate Name** and **Applied Job Role** populate automatically.
3. Choose the **Interview Round** (`Round 1 - HR Screening`, `Round 2 - Technical`, `Round 3 - Managerial`, or `Final HR Discussion`).
4. Enter **Interview Date**, **Interviewer**, **Interview Feedback**, and select **Interview Result** (`Pass`, `Pending`, `Hold`, `Fail`).

### C. Filtering & Ad-Hoc Pivot Tables
- Use the header row AutoFilters on `Candidate_Tracker` or `Interview_Log` to filter by job role, status, or interviewer.
- To create an ad-hoc Pivot Table, click inside `Candidate_Tracker` (`A1:I31`) and go to **Insert > PivotTable**.
