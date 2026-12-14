# Solution Approach

## 1. Understand the business questions

The dashboard is organized around three areas:

- **Orders:** order volume, revenue, average order value, category contribution, and geographic distribution.
- **Customers:** customer distribution by state and city, revenue contribution, and review ratings.
- **Sales:** revenue trends, year-over-year comparisons, rolling revenue, delivered orders, GMV, freight value, and items per order.

## 2. Data model

The model screenshot shows the following tables:

| Table | Role indicated by the visible fields |
|---|---|
| `bi_fact_sales` | Sales/order-line information, including category, customer, order, delivery, freight, payment, price, and product fields |
| `bi_fact_order` | Order-level information, including customer, order, delivery, and status fields |
| `bi_fact_review_l...` | Review information, including order ID, review timestamps, and review score |
| `bi_payments_order` | Payment information, including order ID, payment type, installments, and payment value |
| `DimDate` | Calendar attributes such as date, month, month number, month start, and month full name |

The visible model suggests a fact-and-date-dimension structure. Confirm the exact relationship columns, cardinality, and filter direction in Power BI Model view before making changes or describing the model as a fully validated star schema.

## 3. Data preparation

Use Power Query to inspect column types, handle missing or inconsistent values where required, and prepare fields for reporting. Confirm the actual transformations in the PBIX before documenting specific cleaning rules.

A dedicated date dimension is included in the visible model. Month number and month name fields can be used to keep month labels in chronological order rather than alphabetical order.

## 4. Measures and KPIs

The report displays measures or KPI cards for:

- Total revenue
- Total orders
- Total customers
- Average order value
- YoY percentage
- Delivered orders
- Revenue from the previous year
- GMV
- Freight value
- Items per order
- Average review rating
- Rolling 30-day revenue

The exact DAX definitions should be taken from the PBIX measure list. Validate the aggregation grain for each measure—for example, order-level versus order-item-level—before comparing totals across pages.

## 5. Dashboard design

### Page 1 – Orders Trend

- KPI cards for revenue, YoY percentage, average order value, orders, and customers.
- Orders by year-month column chart.
- Top categories by revenue bar chart.
- Revenue/orders/AOV/YoY time-series view.
- Revenue by state map.

### Page 2 – Customers Analytics

- KPI cards for orders, average order value, customers, and average rating.
- Orders by customer state.
- Revenue by customer city map.
- Top categories by revenue doughnut chart.
- Revenue by customer state column chart.
- State-level table with revenue, AOV, and order metrics.

### Page 3 – Sales Trend

- KPI cards for delivered orders, rolling 30-day revenue, previous-year revenue, GMV, freight, and items per order.
- Revenue and previous-year revenue by year-month.
- Revenue YTD trend.
- Rolling 30-day revenue visual and goal comparison.
- Year-month revenue table.
- Category-level detail.

## 6. Validation

Before publishing, validate that:

1. Date fields are connected to the intended date dimension.
2. Month labels are sorted by month number.
3. Revenue, order, and customer measures use the intended grain.
4. Totals reconcile with the underlying data for the same filter context.
5. Filters and interactions behave consistently across report pages.
6. Geographic fields are categorized correctly for map visuals.

## 7. Publish and maintain

Save the report as a `.pbix` file. Include screenshots as static previews and document any required data-source configuration. Do not publish private or restricted source data.
