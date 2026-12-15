# Velora Sales Dashboard (Excel)

An interactive Excel dashboard for a US office-products retailer, built from 8,314 order lines between January 2021 and August 2024.

![Velora Sales Dashboard](Dashboard.png)

## What it shows

- Total sales and total profit, filtered by year and month with slicers
- Number of customers per year
- Sales by US state on a filled map
- Sales and profit split by category (Furniture, Office Supplies, Technology)
- Profit by sub-category inside each category, so loss-making products stand out

## Findings from the full dataset (all years)

| Metric | Value |
|---|---|
| Total sales | $1.93M |
| Total profit | $248K (12.9% margin) |
| Customers / states / products | 789 / 49 / 1,829 |
| Top states by sales | California, New York, Texas |

- **Furniture sells almost as much as the other categories but earns far less.** It brought $622K in sales and only $18K in profit, against $108K for Office Supplies and $122K for Technology.
- **Three sub-categories lose money overall:** Tables (−$12.3K), Bookcases (−$2.4K) and Supplies (−$0.2K).
- 2023 was the best year ($609K in sales). The 2024 figure is lower because the data stops in August.

## How it was built

- **Data sheet:** one row per order line with Order Date, Customer, State, Category, Sub-Category, Product, Sales, Quantity and Profit.
- **21 pivot tables** feed the charts.
- **7 charts**, including a filled map of the US states.
- **Year and Month slicers** connect to every pivot table, so the whole dashboard filters at once.

## Files

| File | Description |
|---|---|
| `Sales and Profit Data.xlsx` | Raw data, pivot tables and the dashboard sheet |
| `Dashboard.png` | Screenshot of the dashboard (filtered to May 2024) |

## Tools

Microsoft Excel: Pivot Tables, Pivot Charts, Slicers, Map Chart
