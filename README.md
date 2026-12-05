# Sales Dashboard — Excel Analysis Project

## Overview
This project takes a raw sales dataset (2,000 orders across a full calendar year) and turns it into a fully interactive Excel dashboard using PivotTables, PivotCharts, Slicers, and a Timeline filter. The workbook is structured to separate raw data, planning, and the final dashboard so the analysis is easy to follow and reproduce.

## Dataset
- **Source:** Internal sales transactions export (`Sales_Data` sheet)
- **Size:** 2,000 rows × 12 columns
- **Date range:** January 2026 – December 2026

| Column | Description |
|---|---|
| Order ID | Unique order reference |
| Date | Order date |
| Region | Sales region (North, South, East, West, Central) |
| Sales Channel | Online, Retail Store, Marketplace, Corporate Sales |
| Customer Type | New or Returning customer |
| Product Category | Product grouping (Computers, Monitors, Storage, Networking, Accessories, Office Supplies) |
| Product | Specific product name |
| Salesperson | Employee who closed the order |
| Quantity | Number of units sold |
| Unit Price | Price per unit |
| Discount | Discount applied to the order |
| Revenue | Final sales amount after discount |

## Workbook Structure
| Sheet | Purpose |
|---|---|
| `Sales_Dashboard` | Final interactive dashboard — KPIs, charts, slicers, timeline |
| `Dashboard_Plan` | Maps each business question to the dashboard element and source column used to answer it |
| `Sales_Data` | Cleaned raw data, formatted as an Excel Table |
| `Supporting_Pivots` | Underlying PivotTables that feed the dashboard charts and KPI cards |

## Business Questions → Dashboard Elements
| Business Question | Dashboard Element | Column(s) Used |
|---|---|---|
| What is our total revenue? | Total Revenue KPI | Revenue |
| How many orders did we receive? | Total Orders KPI | Order ID |
| How many units did we sell? | Total Quantity Sold KPI | Quantity |
| What is the average order value? | Average Order Value KPI | Revenue |
| How does revenue trend over the year? | Revenue by Month chart | Date, Revenue |
| Which region performs best? | Revenue by Region chart | Region, Revenue |
| Which product category drives the most revenue? | Revenue by Product Category chart | Product Category, Revenue |
| Which sales channel contributes most? | Revenue by Sales Channel chart | Sales Channel, Revenue |
| What are our best-selling products? | Top 5 Products by Revenue chart | Product, Revenue |

## Data Cleaning & Quality Checks
Before building any PivotTable, the following checks were performed on `Sales_Data`:
- Converted the raw range into an Excel Table for dynamic range referencing.
- Verified there are no blank column headers.
- Verified there are no fully blank rows inside the dataset.
- Confirmed the `Date` column is recognized as a true Date type (required for month-level grouping in the timeline).
- Confirmed `Revenue` and `Quantity` are numeric (required for SUM aggregations).
- Checked `Region` and `Product Category` for inconsistent spelling/casing to avoid duplicate slicer entries.
- Checked `Order ID` for duplicates — **0 duplicates found** across 2,000 rows.
- Checked for blank cells across all columns — **0 blank cells found**.

## Tools Used
- Microsoft Excel (PivotTables, PivotCharts, Slicers, Timeline)
- Excel Tables for structured, dynamic data ranges

## Key Insights
- Total revenue across the year: **$2,452,084**, from 2,000 orders (average order value ≈ **$1,226**).
- **North** and **Central** are the top-performing regions, each contributing over $550K in revenue, while **West** is the lowest at ~$421K.
- **Computers** is by far the leading product category (~$1.35M, over half of total revenue), followed by Monitors (~$527K).
- **Online** is the top-performing sales channel (~$792K), ahead of Corporate Sales and Retail Store.
- The top single product is the **Gaming Laptop** (~$433K in revenue), followed by the Laptop Air 13 and Laptop Pro 14.
- Monthly revenue peaks in **November** (~$274K) and **March** (~$237K), with the lowest month being **July** (~$151K).

## How to Use
1. Open `Excel_Sales_Dashboard.xlsx`.
2. Go to the `Sales_Dashboard` sheet.
3. Use the Slicers (Region, Product Category, Sales Channel) and the Timeline (Date) to filter the dashboard interactively — all charts and KPIs update automatically.


## Dashboard Preview

### Sales Dashboard
![Sales Dashboard](images/sales-dashboard.png)

### Dashboard Plan
![Dashboard Plan](images/dashboard-plan.png)


## Author
Vaishali Chauhan
