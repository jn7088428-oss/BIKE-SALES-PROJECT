# Bike Sales Analysis (2011–2016)

End-to-end data cleaning, feature engineering, and sales performance analysis using Python (`pandas`, `numpy`, `openpyxl`) and Excel (`Sales`, `Products`, `Locations`, pivot tables, and dashboards).

## Project Structure

- `data/BK_Sales.csv.xlsx` — Raw sales dataset (`113,036` rows across 18 columns).
- `data/BK_Sales cleaned.xlsx` — Deduplicated dataset (`112,036` rows) with calculated `Gross Revenue`, `Discount`, and `Discount Pct` fields plus `Products` and `Locations` reference sheets.
- `notebooks/BK_Sales.ipynb` — Python script for duplicate removal, date/categorical formatting, revenue/discount calculations, and dimension table creation.
- `images/bike_sales_insights_summary.png` — Summary visual of net revenue by category, country, and year.

## Key Business Insights (2011–2016)

Across **January 1, 2011 – July 31, 2016**, the cleaned dataset (`112,036` records) covers **1,333,705 units sold**, **$94,688,588.00 in gross revenue**, **$84,826,772.00 in net revenue** (mean: **$757.14**, median: **$226.00**), **$9,861,816.00 in discounts** (**10.41%** of gross revenue), and **$32,046,239.00 in profit** (**37.78%** net profit margin).

![Bike Sales Insights Summary](images/bike_sales_insights_summary.png)

- **Category Performance:**
  - **Bikes** lead net revenue at **$61,434,484.00** (**72.42%**) and profit at **$20,399,726.00** (**33.21%** margin; **36,201 units**), led by **Road Bikes** (**$33,150,708.00**) and **Mountain Bikes** (**$21,020,794.00**).
  - **Accessories** lead unit volume (**1,042,791 units**) and margin (**58.63%**; **$8,807,194.00** profit on **$15,022,766.00** net revenue), led by **Helmets** (**$5,738,482.00**) and **Tires and Tubes** (**$4,598,124.00**).
  - **Clothing** generates **$8,369,522.00** (**9.87%** of net revenue) and **$2,839,319.00** profit (**33.92%** margin; **254,713 units**).
- **Top Products:** **Road-150 Red, 62** (**$3,810,023.00**) and **Mountain-200 Black, 38** (**$3,345,501.00**) lead revenue, while **Water Bottle - 30 oz.** (162,047 units) and **Patch Kit/8 Patches** (155,310 units) lead unit volume.
- **Geography, Demographics & Trends:** The **United States** (**$27,777,098.00**) and **Australia** (**$21,196,395.00**) account for **57.74%** of net revenue; **Adults (35–64)** and **Young Adults (25–34)** drive **85.87%** of net revenue; annual revenue climbed from **$8,951,966.00** (2011) to **$19,945,703.00** (2015), with **$17,637,789.00** through July 2016.

## Recommended Actions

1. **Bundle High-Margin Accessories with Bikes:** Attach **Helmets**, **Tires and Tubes**, and **Water Bottles** (**58.63%** margin) to **Road** and **Mountain Bike** orders to raise overall profitability.
2. **Audit Discounting in High-Discount Regions:** Review discount impact in **Australia** (**$4,107,311.00** in discounts) and **France** (**$1,410,963.00**) to protect net margins.
3. **Standardize Product Category Labels & Export Keys:** Enforce a single category/sub-category mapping per product and export the normalized `sales_df` (`Lo_Id`, `Product_Id`) in `BK_Sales.ipynb`.
4. **Focus Campaigns on Core Segments:** Target **Adults (35–64)** and **Young Adults (25–34)** in top markets while building demand in smaller regions.# BIKE-SALES-PROJECT
