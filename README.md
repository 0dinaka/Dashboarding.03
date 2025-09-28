# 📊 AdventureWorks Sales Performance Dashboard

This repository contains an **interactive Excel dashboard** built on the AdventureWorks dataset.  
The project demonstrates **data modeling with Power Pivot, DAX calculations, PivotTables, and PivotCharts** to deliver actionable business insights.

When prompted, enable external data connections.

---

## 🚀 Project Overview
- Dataset: **AdventureWorks Sales** (121,253 records across 7 worksheets)
- File Size: ~26MB (may cause lag on lower-spec PCs)
- Tools: Microsoft Excel (Power Pivot, PivotTables, PivotCharts, Slicers)
- No VBA was used in this project

---

## 🖼️ Dashboard Preview

![Dashboard Preview](TablesRelationships.png)
![Dashboard Preview](DashboardPreview.png)

> Example of the interactive dashboard showing sales channels, revenue by region, and KPIs.

---

## 🗂️ Data Model
The workbook contains 7 worksheets:
- **Sales Order_data** – Channel, SalesOrderLineKey, Sales Order
- **Sales Territory_data** – SalesTerritoryKey, Region, Country, Group
- **Sales_data** – Core fact table with sales, costs, discounts, and amounts
- **Reseller_data** – Reseller details (ID, Business Type, Location)
- **Date_data** – DateKey, Fiscal Year, Quarter, Month
- **Product_data** – Product details (SKU, Category, Subcategory, Price)
- **Customer_data** – Customer details (ID, Location)

Relationships were created in Power Pivot linking all dimension tables to **Sales_data**.

---

## 🧮 DAX Calculations
Additional calculated columns:
- **Order Date**
- **Reseller**
- **Region**
- **List Price**
- **Product Category**
- **Fiscal Quarter**
- **Month**
- **Profit & Loss** = Sales Amount – Total Product Cost
- **Discount %**

---

## 📊 PivotTables & KPIs
Seven PivotTables were created:
1. Sales Channel (Internet vs Reseller)
2. Revenue by Region
3. Profit by Channel (2018–2020)
4. Revenue by Fiscal Year
5. Revenue by Category
6. Total Quantity by Category
7. Profit by Fiscal Year (Region vs Year)

**Key KPIs:**
- Transactions: **121,253**
- Total Quantity Sold: **274,776**
- Total Sales: **₦109,809,274**
- Profit: **₦12,551,366**

---

## 📈 Dashboard Visuals
The dashboard includes:
- **Distribution Channels** – Doughnut chart
- **Regional Profit per Fiscal Year** – Clustered bar chart
- **Revenue by Fiscal Year** – Combo chart (Profit & Loss as bars, Sales Amount as line)
- **Total Quantity Sold** – Bar chart
- **Revenue by Category** – Pie chart

**Interactivity:** 4 slicers (Channel, Product Category, Region, Fiscal Quarter) connected across all PivotTables.

---

## ⚠️ Notes
- File size is ~26MB and may cause lag on some PCs.
- No VBA was used—only Excel’s native Power Pivot, DAX, and Pivot features.

---

## 📂 Repository Contents
- `AdventureWorks_Sales_Dashboard.xlsx` – Main workbook
- `README.md` – Project documentation
- `Documentation.docx` – Detailed write-up
- `DashboardPreview.png` – Dashboard screenshot
- `TablesRelationships.png` – Tables Relationship screenshot
