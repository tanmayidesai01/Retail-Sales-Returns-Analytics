# Retail Sales & Returns Analytics

A retail analytics project using **MySQL** and **Power BI** to study sales performance, profitability, product returns and customer segments.

## Objectives

- Track net sales, profit, margin, orders and customers
- Compare performance by category, sub-category, segment and time
- Measure return rates by category, sub-category and sales channel
- Segment customers using RFM (Recency, Frequency, Monetary) analysis

## Dataset

Sample retail data covering January 2023 to December 2025.

| Table | Rows | Description |
|---|---|---|
| customers | 500 | Name, segment, city, state, signup date |
| products | 100 | Category, sub-category, list price, unit cost |
| orders | 2,500 | Date, sales channel, payment method, status |
| orderitems | 4,708 | Quantity, price, discount, cost, return flag |
| datetable | 1,096 | Calendar attributes |

## Tools Used

- **MySQL / MySQL Workbench:** data checks, analysis queries and relationship model
- **Power BI:** data model, DAX measures and interactive dashboard

## SQL Analysis

- Duplicate, missing-value and negative-quantity checks
- Overall KPIs and top 10 products by sales
- RFM customer segmentation using `NTILE`
- Month-over-month sales growth using `LAG`

## Dashboard Pages

1. **Sales Performance:** net sales, profit, margin, new customers and monthly sales trend
2. **Product Analysis:** sub-category profit, customer segments, orders by city and average order value
3. **Return Analysis:** return rate, refunds and returns by category, sub-category, channel and year

## Key Results

| Metric | Value |
|---|---|
| Net sales | 165.13 million |
| Profit | 59.64 million |
| Profit margin | 36.1% |
| Orders | 2,500 |
| Ordering customers | 498 |
| Units sold | 14,318 |
| Return rate (order lines) | 4.8% |
| Value of returned lines | 7.57 million |

- **Technology** is the largest category, with 72% of net sales. **Phones** is the top sub-category.
- **Online** has the highest sales and the lowest return rate (3.9%); **Marketplace** has the highest (6.0%).
- **Office Supplies** has the highest category return rate (5.2%).
- **Consumer** is the largest segment, with 64% of net sales.
- The return rate fell from 5.7% in 2024 to 3.1% in 2025.

*Totals include all order statuses, including cancelled orders.*

## Author

**Tanmayi Dadaso Desai**
