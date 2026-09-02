# 2019 Retail Sales Performance Dashboard
Commercial & E-Commerce Revenue Analysis

**Author:** Mayowa Adeboye  
**Role:** Data Analyst  
**Date:** September 2026  

---

## Project Background

In commercial retail and consumer electronics, tracking product sales velocity, volume concentration, and seasonal purchasing cycles is critical for optimizing supply chains and marketing spend. This project analyzes a comprehensive transactional dataset spanning all 12 calendar months of 2019. The objective was to clean high-volume transactional records, model gross margin dynamics, and build an executive-level Power BI reporting interface to monitor **$34.49M** in gross revenue and over **209,000** units sold[cite: 2].

---

## Dashboard Preview

![Sales Dashboard](Sales_Dashboard.jpg)

---

## Project Objective

- **Data Engineering:** Clean and standardize multi-month transactional records containing 209,000+ line items[cite: 2].
- **Trend & Seasonality Analysis:** Pinpoint seasonal sales peaks across calendar months and evaluate weekday purchasing distributions[cite: 1, 2].
- **Revenue & Volume Drivers:** Contrast high-ticket revenue hardware (MacBook Pro, iPhone) against high-velocity consumables (AAA batteries, charging cables)[cite: 1, 2].
- **Geographic Performance:** Monitor metropolitan market penetration across major regional commercial hubs (Boston, New York City, Atlanta)[cite: 1].
- **Commercial Storytelling:** Deliver an interactive executive dashboard tracking top-line KPIs and category profitability[cite: 2].

---

## Datasets

- **`sales_data_2019.csv`** – Cleaned transactional records detailing `Order ID`, `Product`, `Quantity Ordered`, `Price Each`, `Order Date`, `Purchase Address`, `City`, and calculated line-item `Sales`.
- **`SALES DASHBOARD.pbix`** – Compiled Power BI Desktop model featuring DAX measures, data relationships, and interactive drill-through visuals[cite: 2].

---

## Data Engineering & Modeling

1. **Extraction & Transformation**
   - Consolidated 12 monthly transactional tables into a unified analytical fact table.
   - Converted string timestamp fields (`Order Date`) into structured date and time dimensions using Power Query.
   - Cleaned and separated delimited street address strings into distinct metropolitan and state identifiers.

2. **Measure Formulations (DAX)**
   - **Total Revenue:** Evaluated total gross transaction value (**$34,492.04K**)[cite: 2].
   - **Sales Quantity:** Aggregated total volume of units ordered (**209.08K units**)[cite: 2].
   - **Profit Margin:** Calculated overall commercial profitability, yielding a margin of **58.83%**[cite: 2].

3. **Data Integrity & Validation**
   - Handled negative or blank test records to guarantee audit-ready transactional metrics.
   - Unified hardware product taxonomy across laptops, phones, gaming monitors, and power accessories.

---

## Key Findings

- **Top-Line Performance:** The business generated **$34,492.04K** in revenue from **209.08K** items sold, achieving a **58.83%** gross profit margin[cite: 2].
- **Revenue Heavyweights:** High-value devices drove the majority of gross sales, led by **iPhone**, **Google Phone**, **ThinkPad Laptop**, **27in 4K Gaming Monitor**, and **MacBook Pro Laptop**[cite: 1, 2].
- **Volume Drivers:** Unit sales were overwhelmingly dominated by low-cost consumable accessories:
  - **AAA Batteries (4-pack):** ~31K units sold[cite: 1, 2]
  - **AA Batteries (4-pack):** ~28K units sold[cite: 1, 2]
  - **USB-C Charging Cable:** ~24K units sold[cite: 1, 2]
- **Seasonality Patterns:** Monthly sales expanded from **January (~$1.8M)** to an early peak in **April (~$3.4M)**, plateaued through mid-year with a trough in **September (~$2.1M)**, before surging in Q4 to hit an annual peak in **December (> $4.6M)**[cite: 1, 2].
- **Day-of-Week Uniformity:** Purchasing velocity remained remarkably steady across every day of the week, with daily revenue pacing consistently between **$4.9M and $5.0M** (led marginally by Tuesday, Wednesday, and Sunday)[cite: 1, 2].
- **Geographic Concentration:** Metropolitan performance concentrated around key urban hubs, with top sales recorded in **Boston**, **New York City**, and **Atlanta**[cite: 1].

---

## Recommendations

1. **Bundle Accessories with Flagship Hardware:** Package high-volume accessories (batteries, USB-C cables) directly with top-earning electronics (MacBook Pro, iPhone, ThinkPad) as checkout add-ons to boost Average Order Value (AOV)[cite: 1, 2].
2. **Stage Q4 Inventory Early:** Because sales surge aggressively between October (~$3.8M) and December (> $4.6M), safety stock and warehouse fulfillment should be buffered by late September to prevent out-of-stock events[cite: 1, 2].
3. **Deploy Mid-Year Promotions:** Run targeted mid-year marketing campaigns (such as summer tech promotions) between June and September to counter the annual revenue dip before Q4 ramp-up[cite: 1, 2].
4. **Targeted Regional Distribution:** Prioritize distribution logistics and localized ad budgets in top-tier metro centers (Boston, NYC, Atlanta) to maximize delivery speed and customer retention[cite: 1].

---

## Tools & Techniques

- **Business Intelligence:** Microsoft Power BI Desktop, DAX, Power Query[cite: 2]
- **Data Modeling:** Star Schema, Fact/Dimension Relationships, Date Tables
- **Visualizations:** Treemaps, Area Charts, Line Charts, Bar Charts, KPI Cards[cite: 1]
- **Documentation:** Markdown, Technical Project Reporting

---

## Project Files

- **`SALES DASHBOARD.pbix`** – Interactive Power BI dashboard report[cite: 2]
- **`sales_data_2019.csv`** – Full cleaned 2019 transactional dataset
- **`Sales_Dashboard.jpg`** – High-resolution executive dashboard screenshot

---

## How to Use

1. Clone or download this repository.
2. Open **`SALES DASHBOARD.pbix`** using [Power BI Desktop](https://powerbi.microsoft.com/desktop/)[cite: 2].
3. Use the slicers on the report canvas (**City**, **Product**, **Month**, **Day**) to filter and drill down into specific sales segments[cite: 1].

---

## Contact

**Mayowa Adeboye**  
📧 Email: adeboyemayowa86@gmail.com  
🔗 LinkedIn: [linkedin.com/in/mayowaadeboye](https://linkedin.com/in/mayowaadeboye)  

## Repository Link
[View Project on GitHub](https://github.com/MayowaDATA/sales-performance-dashboard)
