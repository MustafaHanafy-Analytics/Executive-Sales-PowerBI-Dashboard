# Executive Sales & Profitability Dashboard (Power BI)

![Executive Sales Dashboard Banner](hero-banner.jpg)

## Business Objective
An executive-level Power BI sales and profitability dashboard designed to give leadership an instant, single-screen view of revenue performance, gross margin health, regional market share, and product-level drivers—with full interactive filtering across **Year, Quarter, Region, and Country**.

---

## Dashboard Preview
![Executive Sales Performance Dashboard](dashboard-overview.png)

---

## Key Insights (2013 Performance)
* **Strong Top-Line & Margin Health:** Generated **$16.4M in Total Revenue** (+179.9% YoY) with **$6.8M in Gross Profit** (**41.4% Gross Margin**) across **53K units sold** and **21K orders** ($768 Average Order Value).
* **Regional Concentration:** **North America** leads revenue share at **40.04%**, followed by **Europe (33.42%)** and **Pacific (26.54%)**.
* **Top Markets:** The **United States ($5.46M / 33.4%)** and **Australia ($4.34M / 26.5%)** together drive nearly **60%** of total company revenue.
* **Product Drivers:** The **Mountain-200** bike line dominates the top-performing products, led by *Mountain-200 Black, 42* and *Mountain-200 Silver, 38* at **$0.97M** each.

---

## Data Model & Technical Architecture
![Power BI Star Schema Data Model](data-model.png)

* **Star Schema Design:** Built a clean one-to-many star schema centered on `fact_InternetSales`, connected to 5 dimension tables (`dim_Date`, `dim_Customer`, `dim_Product`, `dim_SalesTerritory`, and `dim_Currency`).
* **Organized DAX Layer:** Centralized all business logic into a dedicated `#Measures` table covering `Total Revenue`, `Total Cost`, `Gross Profit`, `Gross Margin %`, `Units Sold`, `Total Orders`, `Avg Order Value`, `% of Revenue`, and gap-free `YoY Growth %` time intelligence.
* **Custom UI/UX:** Built on a custom 1920×1080 dark-mode layout with synced slicers for executive readability.

---

## Tools Used
* **Power BI Desktop** (Data Modeling, DAX, Interactive Visuals)
* **Power Query (M)** (Data Cleaning & Transformation)
* **Custom SVG/UI Design** (1080p Executive Canvas)
