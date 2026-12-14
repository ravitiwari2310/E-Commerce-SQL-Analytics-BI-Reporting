# Project Documentation

## 1. Project summary

This Power BI project provides an interactive overview of e-commerce sales, orders, customers, product categories, delivery-related indicators, and customer reviews.

The report contains three pages: Orders Trend, Customers Analytics, and Sales Trend.

## 2. Data model overview

The model screenshot shows these tables:

- `bi_fact_sales`
- `bi_fact_order`
- `bi_fact_review_l...`
- `bi_payments_order`
- `DimDate`

Examples of visible fields include `order_id`, `customer_id`, `customer_city`, `customer_state`, `category`, `delivered_date`, `delivery_days`, `estimated_date`, `freight_value`, `price`, `product_id`, `order_status`, `payment_type`, `payment_value`, `review_score`, and calendar fields in `DimDate`.

The model image is a partial view of the Power BI Model canvas. Refer to the PBIX file for complete table names, relationships, and measures.

## 3. Report pages

### Orders Trend

This page focuses on order activity and revenue over time. It includes KPI cards, a monthly order trend, a category revenue ranking, a combined time-series view, and revenue by state.

### Customers Analytics

This page examines customer activity across states and cities. It includes order counts by state, revenue by city, category revenue contribution, revenue by state, and a state-level summary table. Average review rating is also shown as a KPI.

### Sales Trend

This page focuses on sales performance over time. It includes delivered orders, rolling 30-day revenue, previous-year revenue, GMV, freight value, and items per order. The visuals include monthly revenue comparisons, a YTD revenue trend, a rolling-revenue visual, and a year-month detail table.

## 4. KPI glossary

| KPI | Meaning |
|---|---|
| Total Revenue | Revenue measure displayed in the report; confirm its exact inclusion rules in DAX |
| Total Orders | Count of orders under the current filter context |
| Total Customers | Count of customers under the current filter context |
| Average Order Value (AOV) | Average revenue per order, according to the measure definition |
| YoY % | Percentage change compared with the corresponding prior-year period |
| Delivered Orders | Orders classified as delivered by the report's logic |
| Revenue LY | Revenue for the previous-year comparison period |
| GMV | Gross merchandise value as defined by the report measure |
| Freight Value | Freight/shipping amount represented in the model |
| Items per Order | Average number of items associated with an order |
| Average Rating | Average review score under the current filter context |
| Rolling 30D Revenue | Revenue over a rolling 30-day period |

**Important:** KPI definitions can vary by business rule and data grain. Use the DAX measures in the PBIX as the authoritative definitions.

## 5. How to open the report

1. Install Power BI Desktop.
2. Open the relevant `.pbix` file.
3. Resolve any data-source path or credential prompts.
4. Refresh the report if the source data is available.
5. Use the report tabs, slicers, and visual interactions to explore the data.

## 6. Repository contents

- `Ecommerce sales dashboard.pbix` – e-commerce report.
- `supply chain dashboard.pbix` – separate supply-chain report.
- `assets/screenshots/` – static screenshots of the data model and report pages.
- `docs/` – project problem statement, solution approach, and documentation.

## 7. Items to complete before public release

- Add the official dataset source and license.
- Verify all DAX measure definitions and relationship settings.
- Add author/contact details.
- Confirm that the PBIX files do not contain private credentials or restricted data.
