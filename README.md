# 📊 Orders Analysis Dashboard

An interactive **Power BI** dashboard for analyzing order data, providing a comprehensive view of sales, profit, quantities, and discounts across different categories and regions.

## 🎯 Project Overview

This project focuses on analyzing orders data to understand sales performance, profitability, product demand, and geographical trends.

The dashboard helps answer key business questions:
- What are the highest-performing categories?
- Which regions/states generate the most sales and profit?
- How do sales and profit change over time?
- Which products contribute the most to revenue?
- What impact do discounts have on profitability?



## 🗂️ File Contents

| File | Description |
|---|---|
| `orders_analysis_dashboard.pbix` | Full Power BI file including data, model, and report |

## 📄 Report Pages

### 1. Dashboard
The main page, containing:
- 🃏 **KPI Cards**: Total Sales, Total Profit, Total Quantity, Number of Orders (#Orders), and Average Discount
- 📈 **Line Chart**: Sales/Profit trend over time (Order Date / Year)
- 🔻 **Funnel Chart**: Order stages analysis
- 📊 **Column Chart**: Performance comparison by Category / Sub-Category
- 🥧 **Pie Chart**: Sales or Profit distribution by category
- 📋 **Detailed Table**: Product-level data (Product Name) with related metrics

### 2. Map
A geographical analysis page, containing:
- 🗺️ **Interactive Map (Azure Map)**: Sales/Profit distribution by Region and State
- 🃏 KPI cards similar to the Dashboard page
- 📋 Detailed table linked to the map

Each page includes **Slicers** and **Action Buttons** for easy navigation between pages.

## 📌 Dashboard Preview

![Dashboard Preview](screens/dashboard.png)
![Map Preview](screens/map.png)



## 🧮 Key Fields & Metrics

- `Order Date` / `Year`
- `Region` / `State`
- `Category` / `Sub-Category`
- `Product Name`
- `Sales`
- `Profit`
- `Quantity`
- `AVG_Discount`
- `#Orders`

## 📐 DAX Measures

Created DAX measures to calculate key business metrics:
- Total Sales
- Total Profit
- Total Quantity
- Average Discount
- Number of Orders

## 🧹 Data Preparation

Data preparation was performed using Power Query:
- Checked data quality and data types
- Transformed date fields
- Ensured consistent formatting
- Prepared the data model for analysis

## 🛠️ Requirements

- [Microsoft Power BI Desktop](https://www.microsoft.com/en-us/power-platform/products/power-bi/downloads) (latest version)
- No external data source connection needed — the data is embedded in the file

## 🚀 How to Run

1. Download the `orders_analysis_dashboard.pbix` file
2. Open it with Power BI Desktop
3. Use the slicers and action buttons to navigate between the **Dashboard** and **Map** pages

## 📌 Notes

- The model and data can be updated/refreshed via the **Power Query Editor** in Power BI Desktop
- The design uses a custom theme to enhance the overall look of the dashboard


