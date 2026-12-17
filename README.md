# 2019 Retail Sales Performance Dashboard
Commercial & E-Commerce Revenue Analysis

**Author:** Mayowa Adeboye  
**Role:** Data Analyst  
**Date:** September 2026  

---

## Project Background

In commercial retail and consumer electronics, tracking product sales velocity, volume concentration, and seasonal purchasing cycles is critical for optimizing supply chains and marketing spend. This project analyzes a comprehensive transactional dataset spanning all 12 calendar months of 2019. The objective was to clean high-volume transactional records, model gross margin dynamics, and build an executive-level Power BI reporting interface to monitor **$34.49M** in gross revenue and over **209,000** units sold.

---

## Dashboard Preview

![Sales Dashboard](Sales_Dashboard.jpg)

---

## Project Objective

- **Data Engineering:** Clean and standardize multi-month transactional records containing 209,000+ line items.
- **Trend & Seasonality Analysis:** Pinpoint seasonal sales peaks across calendar months and evaluate weekday purchasing distributions.
- **Revenue & Volume Drivers:** Contrast high-ticket revenue hardware (MacBook Pro, iPhone) against high-velocity consumables (AAA batteries, charging cables).
- **Geographic Performance:** Monitor metropolitan market penetration across major regional commercial hubs (Boston, New York City, Atlanta).
- **Commercial Storytelling:** Deliver an interactive executive dashboard tracking top-line KPIs and category profitability.

---

## Datasets

- **`sales_data_2019.csv`** – Cleaned transactional records detailing `Order ID`, `Product`, `Quantity Ordered`, `Price Each`, `Order Date`, `Purchase Address`, `City`, and calculated line-item `Sales`.
- **`SALES DASHBOARD.pbix`** – Compiled Power BI Desktop model featuring DAX measures, data relationships, and interactive drill-through visuals.

---

## Data Engineering & Modeling

1. **Extraction & Transformation**
   - Consolidated 12 monthly transactional tables into a unified analytical fact table.
   - Converted string timestamp fields (`Order Date`) into structured date and time dimensions using Power Query.
   - Cleaned and separated delimited street address strings into distinct metropolitan and state identifiers.

2. **Measure Formulations (DAX)**
   - **Total Revenue:** Evaluated total gross transaction value (**$34,492.04K**).
   - **Sales Quantity:** Aggregated total volume of units ordered (**209.08K units**).
   - **Profit Margin:** Calculated overall commercial profitability, yielding a margin of **58.83%**.

3. **Data Integrity & Validation**
   - Handled negative or blank test records to guarantee audit-ready transactional metrics.
   - Unified hardware product taxonomy across laptops, phones, gaming monitors, and power accessories.

---

## Key Findings

- **Top-Line Performance:** The business generated **$34,492.04K** in revenue from **209.08K** items sold, achieving a **58.83%** gross profit margin.
- **Revenue Heavyweights:** High-value devices drove the majority of gross sales, led by **iPhone**, **Google Phone**, **ThinkPad Laptop**, **27in 4K Gaming Monitor**, and **MacBook Pro Laptop**.
- **Volume Drivers:** Unit sales were overwhelmingly dominated by low-cost consumable accessories:
  - **AAA Batteries (4-pack):** ~31K units sold
  - **AA Batteries (4-pack):** ~28K units sold
  - **USB-C Charging Cable:** ~24K units sold
- **Seasonality Patterns:** Monthly sales expanded from **January (~$1.8M)** to an early peak in **April (~$3.4M)**, plateaued through mid-year with a trough in **September (~$2.1M)**, before surging in Q4 to hit an annual peak in **December (> $4.6M)**.
- **Day-of-Week Uniformity:** Purchasing velocity remained remarkably steady across every day of the week, with daily revenue pacing consistently between **$4.9M and $5.0M** (led marginally by Tuesday, Wednesday, and Sunday).
- **Geographic Concentration:** Metropolitan performance concentrated around key urban hubs, with top sales recorded in **Boston**, **New York City**, and **Atlanta**.

---

## Recommendations

1. **Bundle Accessories with Flagship Hardware:** Package high-volume accessories (batteries, USB-C cables) directly with top-earning electronics (MacBook Pro, iPhone, ThinkPad) as checkout add-ons to boost Average Order Value (AOV).
2. **Stage Q4 Inventory Early:** Because sales surge aggressively between October (~$3.8M) and December (> $4.6M), safety stock and warehouse fulfillment should be buffered by late September to prevent out-of-stock events.
3. **Deploy Mid-Year Promotions:** Run targeted mid-year marketing campaigns (such as summer tech promotions) between June and September to counter the annual revenue dip before Q4 ramp-up.
4. **Targeted Regional Distribution:** Prioritize distribution logistics and localized ad budgets in top-tier metro centers (Boston, NYC, Atlanta) to maximize delivery speed and customer retention.

---

## Tools & Techniques

- **Business Intelligence:** Microsoft Power BI Desktop, DAX, Power Query
- **Data Modeling:** Star Schema, Fact/Dimension Relationships, Date Tables
- **Visualizations:** Treemaps, Area Charts, Line Charts, Bar Charts, KPI Cards
- **Documentation:** Markdown, Technical Project Reporting

---

## Project Files

- **`SALES DASHBOARD.pbix`** – Interactive Power BI dashboard report
- **`sales_data_2019.csv`** – Full cleaned 2019 transactional dataset
- **`Sales_Dashboard.jpg`** – High-resolution executive dashboard screenshot

---

## How to Use

1. Clone or download this repository.
2. Open **`SALES DASHBOARD.pbix`** using [Power BI Desktop](https://powerbi.microsoft.com/desktop/).
3. Use the slicers on the report canvas (**City**, **Product**, **Month**, **Day**) to filter and drill down into specific sales segments.

---

## Contact

**Mayowa Adeboye**  
📧 Email: adeboyemayowa86@gmail.com  
🔗 LinkedIn: [linkedin.com/in/mayowaadeboye](https://linkedin.com/in/mayowaadeboye)  

## Repository Link
[View Project on GitHub](https://github.com/MayowaDATA/sales-performance-dashboard)
