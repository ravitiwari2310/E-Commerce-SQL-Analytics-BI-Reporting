
# 🛒 E-Commerce Sales & Customer Analytics Dashboard

**Power BI | Power Query | DAX**

An interactive Power BI dashboard built to explore e-commerce sales, customer behaviour, order trends, and delivery performance.

The project covers three main areas: order trends, customer analytics, and overall sales performance. It brings different aspects of e-commerce data together to make it easier to track revenue, understand customers, and identify sales patterns.

---

## ★ About the Project

The idea behind this project was to analyse how an e-commerce business performs across its sales and customer activities.

I used Power BI to explore order patterns, revenue trends, customer locations, product categories, delivery outcomes, and customer reviews.

**Work covered in this project:**

- Analysed order volume and revenue trends.
- Compared sales performance across product categories.
- Explored customer distribution by state and city.
- Examined customer review ratings.
- Tracked delivery performance and order status.
- Created time-based measures for YoY growth and rolling 30-day revenue.
- Built an interactive three-page Power BI dashboard.

---

## ★ Dashboard Pages

The report is divided into three pages, each focusing on a different part of the business.

### 1. Orders Trend

![Orders Trend](assets/screenshots/orders_trend.webp)

This page gives an overview of order activity and revenue over time.

**Analysis includes:**
- Order volume over time
- Total revenue
- Average Order Value (AOV)
- Revenue by product category
- Revenue distribution across locations

### 2. Customers Analytics

![Customers Analytics](assets/screenshots/customers_analytics.webp)

This page focuses on customer behaviour and geographical performance.

**Analysis includes:**
- Orders by state and city
- Revenue by customer location
- Category-wise revenue contribution
- Customer review ratings
- Comparison of customer activity across locations

### 3. Sales Trend

![Sales Trend](assets/screenshots/sales_trend.webp)

This page focuses on sales performance and business growth.

**Analysis includes:**
- Sales and revenue trends
- Year-over-Year (YoY) comparison
- Rolling 30-day revenue
- Delivered orders
- Gross Merchandise Value (GMV)
- Freight value
- Items per order

---

## ★ Data Model

The Power BI model uses fact tables and a date dimension to support sales, order, payment, and review analysis.

The visible model includes:

| Table | Purpose |
|---|---|
| `bi_fact_sales` | Sales and item-level information |
| `bi_fact_order` | Order-related information |
| `bi_fact_review_l...` | Customer review information |
| `bi_payments_order` | Payment-related information |
| `DimDate` | Date-based analysis and time intelligence |

![Data Model](assets/screenshots/data_model.webp)

---

## ★ Key Metrics

Some of the important metrics covered in the dashboard:

| Metric | What it shows |
|---|---|
| Total Revenue | Overall revenue generated |
| Total Orders | Number of orders placed |
| Total Customers | Number of customers |
| Average Order Value | Average revenue per order |
| YoY % | Growth compared to the previous year |
| Delivered Orders | Number of successfully delivered orders |
| Previous Year Revenue | Revenue from the previous year |
| GMV | Gross Merchandise Value |
| Freight Value | Total shipping and freight charges |
| Items per Order | Average number of items in an order |
| Average Review Rating | Average customer review score |

*The displayed values change depending on the selected dates, slicers, and filters.*

---

## ★ Tools & Technologies

| Tool | Purpose |
|---|---|
| Power BI Desktop | Dashboard development and data modelling |
| Power Query | Data preparation and transformation |
| DAX | KPI calculations and time-based analysis |
| Relational Data Modelling | Organising fact tables and date dimensions |

---

## ★ Repository Structure

```text
.
├── README.md
│
├── docs/
│   ├── PROBLEM_STATEMENT.md
│   ├── SOLUTION_APPROACH.md
│   └── PROJECT_DOCUMENTATION.md
│
├── assets/
│   └── screenshots/
│       ├── data_model.webp
│       ├── orders_trend.webp
│       ├── customers_analytics.webp
│       └── sales_trend.webp
│
├── Ecommerce sales dashboard.pbix
└── supply chain dashboard.pbix
```

---

## ★ How to Run

1. Clone or download this repository.
2. Install [Power BI Desktop](https://www.microsoft.com/en-us/power-platform/products/power-bi/desktop).
3. Open `Ecommerce sales dashboard.pbix`.
4. If prompted, update the data-source paths and credentials.
5. Refresh the data if the source files are available.
6. Explore the dashboard using the report pages, slicers, and filters.

The `supply chain dashboard.pbix` file is a separate dashboard and can be opened independently.

---

## ★ Notes

- The screenshots are static previews. Open the PBIX file to interact with the dashboard.
- Data-source paths and refresh settings may need to be updated on another system.
- Check the model relationships in Power BI Desktop before making changes.
- Source datasets are not included in this repository.
- Make sure any data shared publicly is permitted for redistribution.

---

*Built using Power BI to explore e-commerce sales, customer behaviour, and business performance.*
