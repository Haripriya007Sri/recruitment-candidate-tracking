# Project 2: Recruitment and Candidate Tracking System

## Project Overview
A complete **Recruitment and Candidate Tracking System** built in Microsoft Excel. It streamlines applicant tracking, multi-round interview logging, hiring funnel analytics, and role-wise recruitment reporting.

## Objective
To give HR and Talent Acquisition teams a structured, formula-driven Excel system to track candidates from application through resume screening, interviews, and final selection.

## Problem Statement
Recruitment spreadsheets often lose track of candidate statuses across multiple interview rounds and require manual counting for weekly hiring reports. This workbook solves that using centralized dropdown validation, `INDEX/MATCH` lookups, conditional formatting, AutoFilters, and an automated KPI dashboard.

## Technologies Used
- **Microsoft Excel** (`.xlsx` OpenXML workbook)
- **Excel Formulas**: `INDEX`, `MATCH`, `IFERROR`, `COUNTIF`, `COUNTIFS`, `COUNTA`, `SUM`, `IF`
- **Excel Features**: Data Validation (Dropdown Lists), Conditional Formatting, AutoFilters, Freeze Panes, Native Charts (Column & Pie)
- **CSV Datasets**: `candidates.csv`, `interviews.csv`

## Folder Structure
```text
02_Recruitment_Candidate_Tracking/
├── Recruitment_Candidate_Tracking.xlsx   # Complete Excel workbook (Dashboard, Candidate Tracker, Interview Log, Lists)
├── candidates.csv                        # 30 sample candidate records
├── interviews.csv                        # 24 sample interview log entries
├── User_Guide.md                         # Beginner-friendly step-by-step usage guide
└── README.md                             # Project documentation
```

## Features and Functionalities
1. **Candidate Tracker (`Candidate_Tracker`)**:
   - Tracks Candidate ID, Candidate Name, Email, Phone Number, Applied Job Role, Application Date, Resume Screening Status, Interview Status, and Final Selection Status.
   - Dropdowns for Job Role, Resume Screening Status, Interview Status, and Final Selection Status.
   - Color-coded conditional formatting across all three status columns.
2. **Interview Log (`Interview_Log`)**:
   - Tracks Candidate ID, Candidate Name (auto-filled), Applied Job Role (auto-filled), Interview Round, Interview Date, Interviewer, Interview Feedback, and Interview Result.
   - Color-coded conditional formatting for `Pass`, `Pending`, `Hold`, and `Fail`.
3. **Recruitment Dashboard (`Dashboard`)**:
   - **KPI Cards**: Total Candidates, Shortlisted Candidates, Interview Scheduled, Selected Candidates, and Rejected Candidates.
   - **Job Role-wise Applications**: Hiring funnel breakdown across Software Engineer, Data Analyst, HR Specialist, Product Manager, QA Engineer, and Sales Executive.
   - **Final Selection & Interview Result Summaries**: Status counts and native Column + Pie charts.

## Dataset Information
- `candidates.csv`: 30 candidate applications (`CAN001`–`CAN030`) across 6 job roles.
- `interviews.csv`: 24 interview records spanning HR Screening, Technical, Managerial, and Final HR rounds.

## Installation & Execution Instructions
1. Ensure **Microsoft Excel** (2016 or later, or Microsoft 365) is installed.
2. Open `Recruitment_Candidate_Tracking.xlsx` in Microsoft Excel and click **Enable Editing** if prompted.
3. Follow `User_Guide.md` to add candidates or log interviews.

## Testing Results
- **OOXML & Archive Integrity**: Verified `Recruitment_Candidate_Tracking.xlsx` opens cleanly as a ZIP archive with forward-slash OPC entry paths and parsed all 14 internal XML parts with 0 XML errors.
- **Dataset Verification**: Verified 30 candidates and 24 interview records against `Dashboard` KPI and role-wise formula logic.

## Screenshots
Open `Recruitment_Candidate_Tracking.xlsx` in Excel and capture screenshots of `Dashboard`, `Candidate_Tracker`, and `Interview_Log` for your portfolio.

## Project Outcome
Delivered a clean, functional Excel ATS (Applicant Tracking System) with realistic multi-role recruitment data, automated lookups, status formatting, and executive funnel charts.

## Known Limitations
- Summary tables on `Dashboard` are formula-driven rather than pre-built binary PivotCaches; users can insert an ad-hoc PivotTable from `Candidate_Tracker` via **Insert > PivotTable**.
