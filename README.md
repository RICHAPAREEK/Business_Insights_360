# 📊 Business Insights 360 – Power BI Analytics Project

![Power BI](https://img.shields.io/badge/Tool-PowerBI-yellow)
![SQL](https://img.shields.io/badge/Database-MySQL-blue)
![DAX](https://img.shields.io/badge/Language-DAX-orange)
![Excel](https://img.shields.io/badge/DataSource-Excel-green)
![Status](https://img.shields.io/badge/Project-Completed-brightgreen)

---

# 🚀 Project Overview

**Business Insights 360** is an end-to-end **Power BI analytics solution** built for **AtliQ Hardware**, a global company that sells computers and accessories through retailers, distributors, and direct sales channels.

The project integrates multiple datasets and builds an **interactive 360° business dashboard** to help stakeholders analyze performance across:

- Finance
- Sales
- Marketing
- Supply Chain

The dashboard replaces static reporting with **real-time, data-driven insights for strategic decision making.**

---

# 🏢 Business Problem

AtliQ Hardware previously relied on **Excel-based reports and intuition-based decisions**.

After facing financial losses from opening a store based on outdated reports, the company decided to implement **modern business intelligence using Power BI**.

### Goals of this project:

- Provide **end-to-end visibility of business performance**
- Improve **profitability and cost monitoring**
- Enhance **sales and product analytics**
- Improve **forecast accuracy in supply chain**

---

# 🛠 Tools & Technologies

| Tool | Purpose |
|----|----|
| **Power BI Desktop** | Dashboard creation |
| **SQL (MySQL)** | Data extraction |
| **Excel / CSV** | Data sources |
| **DAX** | Business metrics and KPIs |
| **DAX Studio** | Performance optimization |

---

# 🗂 Data Sources

### Dimension Tables
- `dim_customer` – customer details, channels, markets
- `dim_market` – 27 markets across multiple regions
- `dim_product` – divisions, categories, variants

### Fact Tables
- `fact_sales_monthly` – actual sales quantity
- `fact_forecast_monthly` – forecasted sales quantity

### Supporting Tables
- `gross_price`
- `manufacturing_cost`
- `freight_cost`
- `pre_invoice_deductions`
- `post_invoice_deductions`

---

# 🧩 Data Modeling

The project uses a **Snowflake Schema** to improve scalability and query performance.

Key modeling steps:

- Data transformation using **Power Query**
- Establishing relationships between dimension and fact tables
- Creating **advanced DAX measures**
- Optimizing calculations using **DAX Studio**

---

# 📊 Dashboard Views

## 💰 Finance View

Provides a complete **Profit & Loss (P&L) analysis**.

Key metrics include:

- Gross Sales
- Net Sales
- Cost of Goods Sold (COGS)
- Gross Margin
- Net Profit
- Profit Margin %

Users can analyze P&L across **regions, customers, products, and time periods**.

---

## 📉 Sales View

Analyzes **customer performance and revenue contribution**.

Key insights include:

- Net Sales by Customer
- Gross Margin by Customer
- Customer profitability matrix
- Revenue growth trends

---

## 📦 Marketing View

Helps evaluate **product performance** across categories and regions.

Key insights include:

- Net Sales by Product Category
- Gross Margin by Product
- Profitability vs Growth comparison

---

## 🚚 Supply Chain View

Focuses on **forecast accuracy and demand planning**.

Key metrics include:

- Forecast Accuracy %
- Net Forecast Error
- Risk profiling for customers and products

---

---

# 📌 Business Impact

The dashboard enables leadership to:

- Monitor **financial performance in real time**
- Identify **high-performing customers and products**
- Optimize **cost structure and margins**
- Improve **forecasting and supply chain planning**

---
