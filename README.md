# fnp-sales-analysis-excel
Sales Analysis project for an FNP-style e-commerce gift business built in Microsoft Excel. Includes raw data, Power Query ETL, data modeling, PivotTables, revenue trends by month and occasion, top products, geographic analysis, and correlation analysis.

---

## Project Scope & Business Objective

- Analyzed 2023 sales data consisting of **1,000 total orders**
- Generated **$3,520,984 in total revenue**
- Focused on:
  - Seasonal patterns
  - Occasion-based demand
  - Category and product performance
  - Geographic distribution
  - Delivery efficiency

---

## Data Pipeline & Methodology (End-to-End Excel Workflow)

### 1. Data Acquisition
- Sourced raw CSV dataset from GitHub

### 2. Data Modeling & ETL
- Used Excel Power Query to:
  - Remove duplicates
  - Standardize formats
  - Create calculated columns (revenue, order quantity, delivery time)
- Built a structured data model with table relationships

### 3. Analysis Layer
- Developed multiple PivotTables to generate insights

### 4. Visualization Layer
- Designed an interactive dashboard using:
  - PivotCharts
  - Dynamic slicers (Order Date & Occasion)
  - KPI cards

### 5. Additional Statistical Analysis
- Calculated Pearson correlation coefficient:
  - **Order Quantity vs Delivery Time = 0.003478174**
- Insight: No meaningful linear relationship between order size and delivery time

---

## Key Insights from the Dashboard

### Revenue Overview
- **Total Revenue:** $3,520,984  
- **Total Orders:** 1,000  
- **Average Order Value:** $3,520.98  
- **Average Delivery Time:** 5.53 days  

---

### Revenue by Month
- Strong peaks in:
  - **February** (Valentine’s Day & Anniversary)
  - **August** (Raksha Bandhan)
- Secondary peak in **November**
- Opportunity: Seasonal marketing & inventory planning

---

### Revenue by Occasion
- Top contributors:
  1. Anniversary  
  2. Raksha Bandhan  
  3. Valentine’s Day  
  4. Diwali  

---

### Revenue by Category
- **Top Category:** Colors  
- **Strong Performers:** Soft Toys, Sweets  
- **Lower but Stable:** Plants, Mugs  

---

### Top 5 Products by Revenue
1. Magnum Set  
2. Quia Gift  
3. Dolores Gift  
4. Harum Pack  
5. Deserunt Box  

---

### Top 10 Cities by Orders
- Kathmandu  
- Birgunj  
- Pokhara  
- Lalitpur  
- Bharatpur  

 Insight: These are key markets for logistics optimization and localized marketing.

---

### Additional Analysis: Order Quantity vs Delivery Time
- Pearson Correlation: **0.003478174**
- Insight:
  - No relationship between order size and delivery time
  - Indicates efficient fulfillment operations

---

## Tools & Skills Demonstrated

- Power Query (ETL & data cleaning)
- Data modeling & relationships
- Advanced PivotTables & PivotCharts
- Interactive dashboards (slicers & KPI cards)
- Statistical analysis (correlation)
- Data storytelling & visualization

---

## Business Recommendations

- Focus marketing on peak months:
  - February, August, November
- Prioritize top occasions:
  - Anniversary & Raksha Bandhan
- Promote and manage inventory for top 5 products
- Target high-performing cities for expansion
- Leverage operational efficiency:
  - Promote larger bundles without delivery concerns

---

## Conclusion

This project demonstrates strong Excel proficiency and the ability to transform raw data into actionable business insights using end-to-end data analysis techniques within Microsoft Excel.
