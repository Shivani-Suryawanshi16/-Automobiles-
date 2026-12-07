# Automobile Sales & Profit Margin Analysis (2012–2015)

## Executive Summary
This project analyzes international automobile sales transactions from **2012 through 2015** across the **UK, USA, Switzerland, France, Germany, and Spain**. Covering luxury and classic brands—including **Aston Martin, Rolls Royce, Jaguar, Bentley, MGB, Triumph, and TVR**—the analysis tracks **£31.70M** in total sales (**£21.46M** total record cost), uncovers cost leakage on discounted vehicles, and delivers pricing strategies to protect profit margins.

---

## Dashboard & Visual Showcase

### 1. Executive KPIs & Sales Growth
![KPIs and Sales Growth](kpi-sales-growth.png)

### 2. Top Models & Monthly Seasonality
![Top Models and Seasonality](top-models-seasonality.png)

### 3. Regional Sales & Profit Margin Overview
![Regional Sales and Margin](regional-sales-margin.png)

### 4. Vehicle Type & Record Cost Breakdown
![Vehicle Type and Cost](vehicle-type-cost.png)

### 5. Brand & Country Performance Matrix
![Brand and Country Matrix](brand-country-matrix.png)

### 6. Cost Leakage & Negative Sales Audit
![Negative Sales Histogram](negative-sales-histogram.png)

---

## Key Business Insights
* **Brand Performance Disparities:** Luxury brands like **Aston Martin** (£10.69M) and **Rolls Royce** (£7.36M) command the highest individual sale prices (£110,000–£181,250), while classic sports lines like **MGB** and **Triumph** operate in a lower tier (£22,500–£42,250).
* **The "Cost Price" Trap:** Several high-ticket transactions resulted in operational losses because base acquisition costs exceeded final sale prices (e.g., a 2013 Aston Martin Vanquish sold for £110,000 against a £125,000 base cost).
* **Geographic & Category Concentration:** The **United Kingdom** and **USA** generate the highest sales volume, with **Coupes** (£15.43M) and **Saloons** (£14.29M) driving the vast majority of revenue.
* **Overhead Volatility:** Fixed spare parts (£1,950–£2,570 on certain lines) and labor charges act as heavy margin erasers on lower-priced classic models.

## Strategic Recommendations
* **Enforce Dynamic Pricing Floors:** Implement automated pricing controls so no vehicle sells below its **Total Record Cost** (Cost Price + Delivery + Spare Parts + Labor), maintaining at least a **15% net profit margin buffer** on luxury lines.
* **Optimize Classic Car Overheads:** Standardize refurbishment workflows and parts sourcing for **MGB** and **Triumph** lines to protect margins on lower-ticket sales.
* **Audit High-Discount Channels:** Require management approval for large discounts (£2,500–£5,050) on flagship models like the Aston Martin Vanquish and Rolls Royce Camargue.

## Methodologies & Tools Used
* **Data Modeling & Calculations:** Created a unified `Total Record Cost` metric and parsed `Invoice Date` dimensions (`YEAR()`, `DATENAME()`) to track seasonal and annual growth.

