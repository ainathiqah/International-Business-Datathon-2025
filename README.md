# International Business Datathon 2025 — Business Overview Dashboard

**Team:** Syntax Girls  
**Course:** Bachelor of Computer Science with Honours  
**Institution:** Universiti Utara Malaysia (UUM)  
**Competition:** International Business Datathon  
**Submitted:** 20 October 2025

🔗 **[View Live Dashboard](https://app.powerbi.com/view?r=eyJrIjoiMGEzNDkyMWQtMDk0Mi00MTBiLWI5NWMtMDUzZjhjNzIzZjcyIiwidCI6ImQ0OTRlMTEzLTUyOGUtNDBhYi05MGQ5LTE2MmRlMmZjYTNmMyIsImMiOjEwfQ%3D%3D)**

---

## Overview

A multi-page Power BI dashboard built for a hardware retail case study covering sales, purchases, inventory, employee performance, and customer demographics. Data quality checking was done in Python before modelling and visualisation in Power BI, producing a technical report and a business report with actionable recommendations.

**Dataset:** 8 relational tables (employee, customer, supplier, product, order, order_product, sale, sale_product) covering 2023 to 2025.

---

## Tech Stack

- **Python** — Pandas for data quality checking (missing values, duplicates, data types)
- **Jupyter Notebook** — pre-import validation across all 8 sheets
- **Power Query** — data transformation and derived status columns
- **Power BI** — data modelling, DAX measures, and multi-page interactive dashboard

---

## Repository Structure

    Data/                              # Original dataset
    dataQualityCheck.ipynb             # Python validation notebook
    SyntaxGirls_Dashboard.pbix         # Power BI dashboard file
    SyntaxGirls_Technical_Report.pdf   # Methodology and technical documentation
    SyntaxGirls_Business_Report.pdf    # Findings and business recommendations
    README.md

---

## Methodology

### 1. Data Understanding
Mapped all 8 sheets, identifying key fields and classifying each column as categorical, numerical, or date.

### 2. Data Quality Check (Python)
- Checked missing values per sheet — found nulls in `employee.date_left` (10) and `sale.customer_id` (14,210)
- Checked duplicate IDs and composite keys — found 202 duplicate combinations in `sale_product`
- Validated all numeric columns for invalid entries — 0% invalid across all tables
- Generated a full data quality summary table (rows, columns, missing values, duplicates, column types)

### 3. Power Query Transformation
Rather than deleting incomplete records, derived status columns were created to preserve data integrity:
- `employee_status` — Available or Resigned, based on `date_left`
- `customer_status` — Registered or Unregistered, based on `customer_id`

### 4. Data Modelling
Cross-checked Power BI's auto-detected relationships, then adjusted and added relationships where needed. Nine active relationships were established, including a dedicated date table for time intelligence.

### 5. DAX Measures
15 measures built covering revenue, profit, profit margin, total cost, units sold, remaining stock, customer counts, and transaction totals.

### 6. Visualisation
Four dashboard pages with drill-through navigation:
- Business Performance Overview
- Sales Analysis
- Supplies, Products & Inventory
- Employee & Operational and Customer Demographic Insights

---

## Findings

**Stagnant growth** — Sales stayed flat across all three years (RM 128K, RM 125K, RM 127K) with no meaningful expansion.

**Low margins on top sellers** — Power Drill, Ladder, and Hammer drive the most revenue but sit at roughly 33% margin, the lowest in the catalogue.

**Supplier concentration risk** — Perlis Mega Supply accounts for 61.46% of all product supply, creating a single point of failure.

**Stockout risk** — Several high-demand products are below 150 units remaining.

**High staff turnover** — 7 of 17 employees have resigned, a 41.18% turnover rate. Revenue is also heavily concentrated in the top few performers.

**Weak customer loyalty** — Only 3.33% of customers are registered, and registration has been declining since 2020.

**Cash still dominant** — Cash accounts for 60.37% of payments, ahead of online transfer (29.73%) and credit card (9.9%).

---

## Recommendations Delivered

- Run minimum-purchase contests and bundle high sellers with slow movers to lift retention and inventory turnover
- Encourage FPX and DuitNow adoption for cleaner cashflow tracking
- Diversify suppliers to reduce dependency on Perlis Mega Supply
- Monitor low-stock high-demand items and apply inventory turnover ratio tracking
- Reward top performers, mentor underperformers, and rebalance role distribution
- Introduce loyalty cards and demographic-targeted promotions to grow the registered customer base

---

## Limitations

- Some employee records have null `date_left`, which may affect turnover rate accuracy
- A minor RM 3,729.10 gap between sales and revenue, likely rounding or transaction timing
- The dataset is static, so no market shifts or price changes are reflected
- No qualitative customer feedback available; all insights are transaction-derived

---

## Team

| Name |
|---|
| Siti Ain Athiqah Binti Sahrun |
| Hana Syakirah Binti Hassan Khairullah |
| Muna 'Ilyani Binti Mua'ad |
