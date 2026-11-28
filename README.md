# Super Store Sales Dashboard (Power BI)

An interactive Power BI dashboard analysing sales, profit, shipping and customer segments for a US superstore.

![Dashboard preview (filtered to the South region)](images/dashboard_preview.png)

*Preview shown with the region slicer set to South. Use the slicer to switch between Central, East, South and West.*

## Business questions
- Which regions, categories and sub-categories drive sales and profit?
- How are orders shipped and paid for?
- How do sales and profit change over time?

## Key insights (all regions)
- Total sales: **$1.56M**
- **West** leads regional sales ($522K); **South** is lowest ($252K)
- **Office Supplies** is the top category ($643K), ahead of Technology and Furniture
- Top 3 sub-categories: **Phones, Chairs, Binders**
- **58%** of orders ship via Standard Class
- Overall profit margin: **11.19%**

## What I built
- **Data cleaning in Power Query:** removed duplicates, fixed data types, handled blanks
- **DAX measures:** `DATEDIFF` for average delivery time, `SUMMARIZE` for time-series aggregation
- **Interactive region slicer:** all visuals update together
- **Visuals:** sales by category, sub-category, ship mode, payment mode and customer segment; sales and profit by US state on a map; sales and profit over time
- **15-day sales forecast** using Power BI's built-in forecasting

## Tech stack
Power BI Desktop, DAX, Power Query (M language)

## Dataset
Superstore Sales dataset, publicly available on Kaggle.

## Repository contents
- `images/dashboard_preview.png`: dashboard screenshot

## Author
Sreyalakshmi M K, M.Sc. Applied Statistics & Data Analytics, Amrita School of Arts and Sciences, Kochi
