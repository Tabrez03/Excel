# 📈 PR. Final Project — Data Intelligence Dashboard

**An end-to-end, formula-driven Excel analytics suite transforming 250 raw sales records into interactive business intelligence, statistical models, and executive storytelling.**

---

## 📌 Project Overview

The **Data Intelligence Dashboard** is a comprehensive final project designed to demonstrate advanced Microsoft Excel capabilities—from automated date/text engineering and customer segmentation to scenario modeling, linear regression, and executive visualization. Built with a refined **Slate & Teal** corporate theme, every metric, table, and chart updates dynamically without hardcoded outputs.

> **Deliverable File:** `PR_Final_Project_Completed.xlsx`  
> **Dataset Scope:** 250 Transaction Records | 50 Unique Customers | Multi-Region & Multi-Category

---

## 📑 Workbook Architecture

| Sheet Name | Primary Purpose | Key Excel Functions & Features |
| :--- | :--- | :--- |
| **`Project Instructions`** | Project brief & milestone tracking | 13-point completion checklist with `Done` status badges |
| **`Raw Data`** | Cleaned 250-row source + engineered fields | `EOMONTH`, `NOW()`, `DATEDIF`, `TODAY()`, `UPPER/LEFT/MID`, Conditional Formatting, Freeze Panes |
| **`Customer Analysis`** | Customer-level performance & ranking | `SUMIFS`, `COUNTIF`, `RANK`, Top 10 Conditional Highlighting, Dynamic `INDEX/MATCH` Table |
| **`Product & Text Lab`** | Product leaders & cross-list comparison | Top Product Trackers, Central vs. West List Comparison, Excel 365 `FILTER()` Reference |
| **`Monthly & Pivot`** | Time-series growth & multi-dimensional pivots | MoM Growth with custom `▲` / `▼` formatting, Region × Category Matrix, Payment Summary |
| **`What-If & Regression`** | Forecasting, sensitivity & statistics | Scenario Manager (+20%, +10%, Base, -10%, Custom), Descriptive Stats, Linear Regression & Scatter Plot |
| **`Dashboard`** | Executive one-page visual summary | 4 Live KPI Cards, 4 Native Charts (Bar, Pie, Line, Product Bar), Executive Data Storytelling |

---

## ✨ Core Analytical Highlights

### 1. Automated Data Engineering (`Raw Data`)
* **Dynamic Time Intelligence:** Automatically computes `Order_Month`, `Month_End` (`=EOMONTH`), `Tenure_Years` (`=DATEDIF`), `Days_Since_Order` (`=TODAY()`), and live `Timestamp` (`=NOW()`).
* **Text Manipulation:** Generates standardized `Customer_Abbr` codes using nested `UPPER()`, `LEFT()`, and `MID()` formulas.
* **Visual Prioritization:** Highlights the Top 10 highest-value transactions in green with AutoFilter and Freeze Panes enabled for smooth navigation.

### 2. Customer & Product Intelligence (`Customer Analysis` & `Product & Text Lab`)
* **50-Customer GroupBy Matrix:** Aggregates total spend, order frequency, and rank dynamically via `SUMIFS`, `COUNTIF`, and `RANK`.
* **Dynamic Top 10 Lookup:** Extracts the top-performing accounts automatically using `INDEX()` and `MATCH()`.
* **List Comparison Lab:** Identifies overlapping customers between **Central** and **West** regions alongside a ready-to-use Excel 365 `FILTER()` formula reference.

### 3. Growth Tracking & Pivot Summaries (`Monthly & Pivot`)
* **MoM Trend Indicators:** Tracks monthly revenue momentum with custom number formatting displaying green upward (**▲**) and red downward (**▼**) arrows.
* **Cross-Tab Analytics:** Breaks down revenue across **Region × Category** and **Payment Method** distributions.

### 4. Predictive Modeling & What-If Scenarios (`What-If & Regression`)
* **Interactive Scenario Manager:** Compare **Best (+20%)**, **Moderate (+10%)**, **Base**, **Conservative (-10%)**, and **Custom Input** projections side by side.
* **Statistical Profiling:** Full Descriptive Statistics (`AVERAGE`, `MEDIAN`, `STDEV.S`, `VAR.S`, `MIN`, `MAX`, `SUM`, `COUNT`).
* **Linear Regression:** Models `Total_Amount vs. Quantity` paired with a native Scatter Chart and linear trendline.

### 5. Executive Dashboard (`Dashboard`)
* **4 Live KPI Cards** for instant performance snapshots.
* **4 Native Excel Charts:** Regional Revenue Bar Chart, Payment Method Pie Chart, Monthly Revenue Line Chart, and Product Performance Bar Chart.
* **Data Storytelling Box:** Concise executive summary translating numbers into actionable business takeaways.

---

## 🎨 Design & Usability Standards

* **Slate & Teal Corporate Theme:** Clean typography, balanced whitespace, subtle row striping, and crisp table borders for a polished, human-crafted presentation.
* **100% Formula-Driven:** Zero hardcoded summary figures—updating the source data cascades across every sheet and chart.
* **Interactive Modeling:** Clearly marked input cells allow effortless What-If testing during live presentations.

---

## 🚀 How to Use

1. Open **`PR_Final_Project_Completed.xlsx`** in Microsoft Excel.
2. Press **`Ctrl + S`** (or **`F9`**) once upon opening so Excel refreshes volatile functions (`=NOW()`, `=TODAY()`) and dynamic lookups.
3. Start on the **`Dashboard`** tab for the executive overview and storytelling insights.
4. Explore **`What-If & Regression`** to adjust custom growth assumptions and inspect the live scenario impact.

---

*Crafted for final project submission — Clean, professional, and presentation-ready.*