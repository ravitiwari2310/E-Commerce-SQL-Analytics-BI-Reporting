# E-Commerce Sales & Customer Analytics Dashboard

An interactive Power BI project for exploring e-commerce sales performance, order trends, customer behaviour, category performance, delivery outcomes, and customer reviews.

## Project overview

This repository contains Power BI dashboard files and supporting documentation for an e-commerce analytics project. The report is organized into three analytical views:

1. **Orders Trend** – tracks order volume over time, revenue, average order value, category revenue, and geographic revenue distribution.
2. **Customers Analytics** – examines orders and revenue by customer state and city, category contribution, and customer review ratings.
3. **Sales Trend** – presents sales and revenue trends, year-over-year comparisons, rolling 30-day revenue, delivered orders, GMV, freight value, and items per order.

The Power BI model uses a set of fact tables and a date dimension. The visible model includes `bi_fact_sales`, `bi_fact_order`, `bi_fact_review_l...`, `bi_payments_order`, and `DimDate`.

## Repository structure

```text
.
├── README.md
├── docs/
│   ├── PROBLEM_STATEMENT.md
│   ├── SOLUTION_APPROACH.md
│   └── PROJECT_DOCUMENTATION.md
├── assets/
│   └── screenshots/
│       ├── data_model.webp
│       ├── orders_trend.webp
│       ├── customers_analytics.webp
│       └── sales_trend.webp
├── Ecommerce sales dashboard.pbix
└── supply chain dashboard.pbix
```

> Add the two `.pbix` files to the repository root before publishing. Power BI files are binary project files and are not reproduced by this documentation package.

## Dashboard previews

### Orders Trend
![Orders Trend](assets/screenshots/orders_trend.webp)

### Customers Analytics
![Customers Analytics](assets/screenshots/customers_analytics.webp)

### Sales Trend
![Sales Trend](assets/screenshots/sales_trend.webp)

### Data model
![Data Model](assets/screenshots/data_model.webp)

## Key metrics shown in the report

- Total revenue
- Total orders
- Total customers
- Average order value (AOV)
- Year-over-year (YoY) percentage
- Delivered orders
- Revenue from the previous year
- Gross merchandise value (GMV)
- Freight value
- Items per order
- Average review rating

Metric values can change with slicers, filters, and the selected reporting period. Use the Power BI report as the source of truth for the current figures.

## Tools and technologies

- **Power BI Desktop** – data model, DAX measures, and interactive report pages
- **Power Query** – data preparation and transformation (where applied in the PBIX)
- **DAX** – KPI calculations and time-based analysis
- **Relational data modelling** – fact tables and a date dimension

## How to use

1. Clone or download this repository.
2. Open `Ecommerce sales dashboard.pbix` in Power BI Desktop.
3. If Power BI prompts for data-source credentials or file paths, update the source settings to match your local data location.
4. Refresh the data if the source files are available.
5. Navigate through the report pages and use the available filters to explore the metrics.

The `supply chain dashboard.pbix` file is a separate related dashboard artifact. Open it independently in Power BI Desktop.

## Notes

- The screenshots are static previews; interact with the `.pbix` report to use filters and cross-highlighting.
- The exact source-file names, refresh configuration, and full relationship cardinalities should be verified in Power BI Desktop before publishing.
- Do not commit confidential, licensed, or personally identifiable source data. If the dataset is publicly available, include its official source and license here.

## Author

Add your name, LinkedIn profile, and contact details here.
