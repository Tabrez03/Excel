<div align="center">

# 📊 PR. 2 Analyzer — Sales & Profit Analytics Workbook

**A comprehensive, formula-driven Excel analytics suite built to transform raw sales data into actionable business insights.**

![Excel](https://img.shields.io/badge/Microsoft_Excel-217346?style=for-the-badge&logo=microsoft-excel&logoColor=white)
![Status](https://img.shields.io/badge/Status-Completed-success?style=for-the-badge)
![Tasks](https://img.shields.io/badge/Tasks_Completed-10%2F10-blue?style=for-the-badge)
![Data](https://img.shields.io/badge/Dataset-200_Orders-orange?style=for-the-badge)

</div>

---

## 📌 Project Overview

**PR. 2 Analyzer** is an end-to-end spreadsheet analytics project designed to analyze a 200-record sales dataset across multiple regions, product categories, and customer segments. Instead of relying on static values, the workbook uses dynamic Excel formulas, statistical modeling, conditional formatting, and interactive charts so that every KPI and visual updates automatically when underlying data changes.

> **Deliverable File:** `PR_2_Analyzer_Completed.xlsx`

---

## 📑 Workbook Architecture

| Sheet Name | Primary Purpose | Key Excel Features Used |
| :--- | :--- | :--- |
| **`Project Instructions`** | Reference guide & completion tracker | Status tracking (`Done` badges) |
| **`Dataset`** | Cleaned 200-row source data + calculated fields | `Net Sales`, `Profit Margin %`, `Order Month`, `NOW()`, Conditional Formatting |
| **`Top Customers`** | Customer performance & high-value lookup | `SUMIFS`, `COUNTIF`, `AVERAGEIFS`, `RANK`, `INDEX/MATCH`, AutoFilter |
| **`What-If Analysis`** | Discount impact & sensitivity modeling | Interactive input cell, 0%–30% Scenario Table, Line Chart |
| **`Regression & Stats`** | Statistical profiling & Profit prediction | Descriptive Stats, `CORREL`, `RSQ`, `STEYX`, `SLOPE`, `INTERCEPT`, Scatter Plot |
| **`Monthly Growth`** | Month-over-Month (MoM) trend tracking | Custom number formatting with `▲` / `▼` growth indicators |
| **`Pivot Summary`** | Multi-dimensional regional & category breakdown | Cross-tab matrix via `SUMIFS`, summary tables |
| **`Dashboard`** | Executive one-page visual summary | 4 Live KPI Cards, 4 Native Charts (Bar, Pie, Line, Profit Bar), Key Findings |

---

## ✅ Completed Tasks Checklist (10 / 10)

- [x] **Task 1 — Top 10 Customers Highlighting:** Automated conditional formatting highlighting the highest-revenue customers out of 30 unique accounts.
- [x] **Task 2 — What-If Discount Analysis:** Interactive yellow input cell allowing instant discount % simulation alongside a 0%–30% scenario table and visual trendline.
- [x] **Task 3 — Linear Regression (Profit vs. Sales):** ToolPak-style regression output (`CORREL`, `RSQ`, `STEYX`, `INTERCEPT`, `SLOPE`) paired with a scatter chart and a dynamic Profit Predictor.
- [x] **Task 4 — Descriptive Statistics:** Full statistical profile including Mean, Median, Mode, Standard Deviation, Variance, Kurtosis, Skewness, Range, Min, Max, Sum, and Count.
- [x] **Task 5 — Monthly Growth Indicators:** MoM Sales and Profit comparison featuring custom number formatting with green upward (**▲**) and red downward (**▼**) arrows.
- [x] **Task 6 — Dynamic Timestamping:** Live timestamp column implemented on the main dataset using the `=NOW()` function.
- [x] **Task 7 — Dynamic High-Value Lookup:** Filtered Top 10 customer lookup table powered by nested `INDEX()` and `MATCH()` formulas.
- [x] **Task 8 — Cross-Tab Pivot Summary:** Region × Product Category matrix and standalone summaries driven by dynamic `SUMIFS` logic.
- [x] **Task 9 — Executive Dashboard:** Clean corporate layout combining 4 live KPI cards with 4 native Excel charts.
- [x] **Task 10 — Actionable Insights:** Concise key findings summary embedded directly on the dashboard for quick decision-making.

---

## 🎨 Design & Usability Standards

- **Clean Corporate Palette:** Dark navy headers, subtle alternating row striping, crisp borders, and high-contrast status indicators.
- **100% Formula-Driven:** Zero hardcoded summary values—every metric recalculates automatically.
- **Interactive Inputs:** Editable assumption cells (e.g., Discount % in *What-If Analysis*) are clearly highlighted in soft yellow for effortless scenario testing.

---

## 🚀 How to Use

1. Download and open **`PR_2_Analyzer_Completed.xlsx`** in Microsoft Excel.
2. Press **`Ctrl + S`** (or **`F9`**) once after opening so Excel refreshes the `=NOW()` timestamps and all dynamic array/lookup calculations.
3. Navigate to the **`Dashboard`** tab for the high-level executive view.
4. Use the **`What-If Analysis`** yellow input cell to test different discount percentages and observe the live profit impact.

---

<div align="center">

*Prepared for academic/project submission — Clean, human-crafted layout & analytics.*

</div>