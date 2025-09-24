# Superstore Sales & Profit Insights Dashboard  

This project uses the **Superstore dataset** to build an interactive **Power BI dashboard** that uncovers sales and profitability trends across categories, regions, and customer segments.  

The goal is to demonstrate **data storytelling** through visualisations — turning raw sales data into actionable business insights.  

---

## Features of the Dashboard
- **KPI Cards (Top Section)**  
  - Total Sales  
  - Total Profit (with conditional formatting: green if positive, red if negative)  
  - Profit Margin %  
  - Number of Orders  

- **Sales & Profit Over Time (Line Chart)**  
  - Trend analysis by month/year  
  - Highlights profit dips despite sales growth  

- **Category & Sub-Category Performance (Bar Chart)**  
  - Sales vs Profit comparison across categories  
  - Drill down into sub-categories  

- **Regional/Geographic Analysis (Map/Treemap)**  
  - Sales size by region/state  
  - Profit color-coded (green = profit, red = loss)  

- **Discount vs Profit (Scatter Plot)**  
  - Shows the impact of heavy discounting on profitability  

- **Orders by Category (Donut Chart)**  
  - Share of total orders across Furniture, Office Supplies, and Technology  

---

## Data Preparation
- Converted **Order Date** & **Ship Date** to `MM-DD-YYYY` format  
- Removed duplicates using `Row ID`  
- Created new DAX measures:  
  - `Profit Margin % = DIVIDE(SUM(Profit), SUM(Sales), 0)`  
  - `Number of Orders = DISTINCTCOUNT(Order ID)`  
- Added Year, Month, Quarter columns for time-series analysis  

---

## Documentation
A detailed explanation of the dashboard design, visuals, and insights is available here:  

👉 [Download Dashboard Report (PDF)](Superstore_Dashboard.pdf)  


## Tools Used
- **Power BI** → Data visualization & storytelling  
- **Power Query** → Data cleaning & transformation  
- **DAX** → Calculated measures for advanced insights  

---
