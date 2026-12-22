# Multi-Location Studio Analytics & Reporting System

An automated operations and student-tracking reporting system built with **Google Sheets** and **Google Looker Studio**. Designed to manage classes, student passes, attendance, and renewals across multiple studio locations (Delhi, Gurgaon, and Online).

*(Note: All names, metrics, dates, and financial figures shown in the screenshots are **anonymized/dummy data** for privacy.)*

---

## 📊 Dashboards Overview

### 1. Management Overview Dashboard (Student & Passes Sales)
Built for studio management to monitor daily operations, revenue, and student retention from a single screen.

**Key Features:**
* **Interactive Filters:** Filter data dynamically by **Pass Status**, **Location** (Delhi, Gurgaon, Online), **Expiry Alert Filter** (1–3 days before/after expiry), **Follow-up status**, and **Date Range**.
* **KPI Scorecards:** Real-time summary cards for **Total Amount**, **Total Students**, **Active Students**, **Gender Distribution** (Donut Chart), **Renewal Rate**, and **New Passes**.
* **Active Student Table:** Tracks each active client's package, total sessions, remaining sessions, location, visit frequency (*High / Moderate / Low*), pass end date, and total sessions joined.
* **Top 10 Highest-Spending Students:** Highlights top customers based on passes bought, classes joined, current status, and total spend.
* **Package Popularity Chart:** Bar chart comparing demand across pass types (1, 2, 4, 8, 12, 24 Class Passes & Unlimited).

![Management Overview Dashboard](management-dashboard.png)

---

### 2. Student-Level Performance Dashboard
A self-serve individual view designed so students and management can track personal progress safely through a single shared link.

**Key Features:**
* **Row-Level Security (Email Filtering):** Restricts access based on viewer email so management can view all student records, while individual students see only their own data.
* **Individual Tracking:** Displays monthly class counts, attendance history, active and past passes, remaining sessions, and upcoming expiry alerts.

![Student-Level Performance Dashboard](student-dashboard.png)

---

## ⚙️ Backend Workflow (Google Sheets)
* Consolidated and cleaned pass and attendance trackers (removed duplicates and resolved missing entries).
* Standardized unique Student IDs, location lists, and package dropdowns using data validation and lookup formulas (`XLOOKUP`, `VLOOKUP`, `ARRAYFORMULA`).
* Built automated logic to track remaining sessions, classify visit frequency (*High / Moderate / Low*), and flag passes expiring soon.

## 🛠️ Tools Used
* **Google Looker Studio** (Interactive Filters, KPI Scorecards, Calculated Fields, Data Blending, Row-Level Security)
* **Google Sheets** (Data Cleaning, Reconciliation, Validation, Automated Formulas)
* **AI-Assisted Workflow:** Leveraged AI tools to speed up formula drafting, debugging, and documentation while keeping the core data logic and final verification manual.
