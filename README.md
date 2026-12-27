# Retail sales analysis in Excel

**Manohar Singh | January 2024 to December 2026 | Synthetic data**

Which year had the highest sales, and which was most profitable? In this dataset, 2024 led on sales and 2026 on gross profit. The difference comes through in the margin.

[Download the Excel workbook](Retail_Sales_Analysis_Dashboard.xlsx?raw=true) and open it in desktop Excel. Start on Project_Overview and use the navigation buttons. Filter by year, region, category or channel, or select a date range on the timeline. Clear all filters to reproduce the figures below.

<img width="1432" height="775" alt="Sales_Dashboard" src="https://github.com/user-attachments/assets/bc5c492b-dc02-41a4-907d-bdc2ddb2a5fc" />

| Year | Net sales (INR) | Gross profit (INR) | Gross margin |
|---|---:|---:|---:|
| 2024 | 58,315,495.50 | 12,434,777.35 | 21.32% |
| 2025 | 57,782,273.50 | 12,679,688.19 | 21.94% |
| 2026 | 57,982,830.00 | 13,040,465.78 | 22.49% |

Electronics accounted for 74.74% of net sales. Laptops alone generated INR 93.30 million. Comparing margins by product and discount band would help explain the annual change before making pricing decisions.

<img width="1446" height="775" alt="Customer_Dashboard" src="https://github.com/user-attachments/assets/71750f54-9220-4117-95c1-fc6bd40b98be" />


## How the numbers were calculated

- **Raw_Data** contains 10,000 synthetic rows. Removing 50 exact duplicates left 9,950 orders. The original data is included for audit.
- **Cleaned_Data** standardises dates and labels. Twenty nonpositive quantities and twenty discounts above 100% were flagged. No rows had both problems. Missing shipment dates for cancelled orders were left blank.
- **Project_Documentation** summarises the cleaning and validation steps. Cancellation and return rates use all 9,910 valid orders as the denominator. This is an order-status view, not a cohort return rate.
- **Sales_Dashboard** counts only valid delivered orders for revenue and cost. Net sales equal quantity times unit price after discount. Gross profit deducts quantity times unit cost. Gross margin divides total gross profit by total net sales. Average order value is INR 19,990.88.
- **Customer_Dashboard** compares order outcomes, payment preferences, gender, states, salespeople and discount bands. The 35 unknown payment modes are included in delivered orders.
- **Pivot_Tables** contains 23 PivotTables supporting 11 charts and KPI cards. The four slicers and timeline share connections across dashboards. **Business_Insights** summarises recommendations. **Project_Documentation** lists objectives, methods and future work.

The graphics above are static summaries. The interactive dashboards are in the workbook. Results describe simulated transactions and cannot establish why a customer cancelled or returned an order.
