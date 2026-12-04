# Excel Sales Data Analysis — European QSR Operations

![Executive Sales Dashboard](assets/excel-sales-executive.png)

## Business Objective
Audit and analyze multi-city quick-service restaurant (QSR) transaction records across five European markets (**Lisbon, London, Madrid, Berlin, Paris**) to evaluate channel mix, product revenue concentration, territory/manager performance, and weekly demand cadence.

---

## Dataset Overview
- **Source Workbook:** `9. Sales-Data-Analysis.xlsx` (Nov 7, 2022 – Dec 29, 2022)
- **Records:** `254` unique orders (`Order ID` `10452`–`10713`), `0` duplicates, `0` null values.
- **Dimensions:** `Product` (5), `Purchase Type` (3), `Payment Method` (3), `Manager` (5), `City` (5).

### Data Audit & Fixes Applied
1. **Manager & Categorical Whitespace Normalization:** Cleaned **10 inconsistent whitespace variants** in `Manager` (e.g., `"Pablo   Perez"`, `"       Pablo Perez"`, `"Joao    Silva"`) plus trailing spaces in `Purchase Type` and `Payment Method` into a standardized `Cleaned_Sales_Data` sheet.
2. **Dynamic Revenue & Executive Summary Formulas:** Added `Cleaned_Sales_Data` (`=Price*Quantity` row formulas) and an `Executive_Summary` sheet driven by `SUMIFS`, `COUNTIF`, `SUMIF`, and `IFERROR` formulas.
3. **Chronological Trend & Territory Clarity:** Corrected the original dashboard's descending-by-sales weekday ordering (`Wed → Sat`) to chronological `Mon → Sun` ordering and surfaced exact revenue shares across every city and product bar.

---

## Key Verified Metrics

| Metric | Verified Value | Context |
| --- | --- | --- |
| **Total Revenue** | **$769,515.86** | `$332.1K` (Nov) → `$437.4K` (Dec, `+31.7%` MoM) |
| **Total Orders** | **254** | Zero duplicate records |
| **Total Units Sold** | **116,995.31** | `460.61` average basket units |
| **Average Order Value** | **$3,029.59** | Range: `$1,000.00` – `$16,074.44` |
| **Top Product** | **Burgers** | `$377.0K` (`49.0%` of revenue, `52` orders) |
| **Top Channel** | **Online** | `$305.2K` (`39.7%`, `107` orders) |
| **Top Payment Method** | **Credit Card** | `$361.7K` (`47.0%`, `120` orders) |
| **Top Cities (1:1 Manager)** | **Lisbon · Joao Silva** | `$241.7K` (`31.4%`), followed by **London · Tom Jackson** (`$211.2K`, `27.4%`) |

---

## Methodology (Excel, Power Query & Power BI)
- **Data Cleaning:** Trimmed leading/trailing whitespace and collapsed internal multi-spaces across categorical dimensions (`Cleaned_Sales_Data`).
- **Excel Modeling:** Built dynamic `SUMIF` / `COUNTIF` / `IFERROR` KPI tables (`Executive_Summary`) referencing structured transaction columns.
- **BI Visualization:** Paired the Excel model (`9. Sales-Data-Analysis.xlsx`) and Power BI report (`task_dash_board.pbix`) with an Obsidian & Silver executive audit chart (`assets/excel-sales-executive.png`; original screenshot preserved in `assets/original-dashboard.png`).

---

## Actionable Insights
1. **Protect Burger Core & Bundle High-Volume Sides:** Burgers drive **49.0%** of revenue (`$377.0K`) across only 52 orders; pairing Fries (`$125.7K`, `32.0K` units) and Beverages (`$103.2K`, `35.0K` units) into higher-margin digital bundles lifts Online AOV.
2. **Investigate 1:1 City/Manager Variance:** `Manager` and `City` map strictly 1:1. Lisbon and London generate **58.8%** (`$452.9K`) of total revenue; Paris (`$79.8K`, `10.4%`) and Berlin (`$100.6K`, `13.1%`) warrant localized channel promotions.
3. **Prioritize Digital & Mid-Week Capacity:** Online (`39.7%`) and In-store (`37.1%`) account for **76.8%** of sales, with mid-week demand peaking **Wednesday (`$117.8K`) – Thursday (`$116.2K`)** before dipping on **Friday–Saturday (`~$101.7K`)**.
