# Northwind Traders: Global Sales & Operations Analytics Dashboard

## Project Overview

This project was developed as part of a business intelligence challenge for Northwind Traders, a global gourmet food supplier. The objective was to transform transactional and operational data into actionable insights that support executive decision-making across sales performance, product strategy, logistics efficiency, and workforce productivity.

Using Power BI, an interactive dashboard was developed to analyze revenue trends, product performance, regional market contribution, shipping operations, and employee sales productivity.

---

## Business Objectives

The dashboard was designed to answer key business questions including:

- What are the trends in revenue and order volume over time?
- Which product categories generate the highest revenue?
- How does product discontinuation impact overall sales?
- What relationship exists between discounts and revenue performance?
- Which countries and cities contribute the most revenue?
- Which employees generate the highest sales?
- How do shipping costs and delivery performance vary across shippers and regions?

---

## Dataset Overview

The Northwind dataset contains transactional and operational data distributed across multiple tables:

- Customers
- Orders
- Order Details
- Products
- Categories
- Employees
- Shippers

The data model was built using relationships between transactional and dimensional tables to support efficient reporting and analysis.

---

## Data Cleaning & Preparation

The following preprocessing activities were performed:

- Standardized column names for consistency
- Validated data types for dates and numeric fields
- Created date-based fields for time-series analysis
- Retained missing shipped dates as pending deliveries
- Retained missing employee reporting structure values as top-level management
- Established relationships between fact and dimension tables
- Developed DAX measures for revenue, orders, freight costs, delivery time, and performance metrics

---

## Dashboard Structure

### Page 1: Sales & Revenue Overview
- Revenue Trend Analysis
- Order Volume Trend Analysis
- Average Order Value
- Revenue KPIs

### Page 2: Product & Category Intelligence
- Revenue by Category
- Active vs Discontinued Product Revenue
- Discount Impact Analysis
- Product Quantity vs Revenue Analysis

### Page 3: Regional, Operational & People Performance
- Revenue by Country

### Page 4: Operational Efficiency
- Sales Performance by Employee 
- Shipper Cost vs Speed
- Freight Cost by Country

---

## Key Insights

- Revenue performance follows order volume trends, indicating strong demand-driven sales growth.
- Revenue is concentrated within a limited number of high-performing product categories.
- Active products generate the majority of company revenue.
- Countries such as the USA and Germany contribute significantly to total revenue.
- Employee sales contributions vary considerably, highlighting top-performing sales representatives.
- Shipping costs and delivery performance differ across shipping providers, creating opportunities for operational optimization.

---

## Tools & Technologies

- Power BI
- Power Query
- DAX
- Data Modeling
- Data Visualization


---

## Author

**Hassan Mistura**  
Data Analyst
