# Power BI Dashboard: Heidelberg Materials AG (FY2021-2025)

> Interactive financial report on Heidelberg Materials AG based on the 2021-2025 annual reports: P&L, balance sheet, inventories, investments and scenarios, built as a Power BI project (PBIP) with its own data model and around 100 DAX measures. Complements the [DCF valuation](../dcf-heidelberg-materials/).
**Project:** [`PowerBI_HeidelbergMaterials_FY2025_EN.zip`](PowerBI_HeidelbergMaterials_FY2025_EN.zip)

![Overview page of the dashboard (FY2025)](dashboard_overview_EN.png)
*Overview page: KPI cards, five-year trends and group areas for FY2025*

## Goal
To present Heidelberg Materials' development over five years the way a management controlling report would: key figures at a glance, variances to the prior year explained, and the impact of price, volume and cost changes on earnings simulated.

## Features
Five report pages:
- **Overview:** KPI cards (revenue, RCOBD, RCO and margin, profit for the year, EPS, dividend, free cash flow, ROIC) with prior-year comparison and five-year trend
- **Profit & Loss:** earnings bridge from revenue to profit for the year, prior-year comparison per line item, analysis by group area (Europe, North America, Asia-Pacific, Africa-Mediterranean-Western Asia)
- **Balance Sheet & Inventories:** equity ratio, net debt, leverage ratio, inventory days and trade working capital
- **Investment Analysis:** capex and financial investments (incl. M&A), capex/D&A, cash conversion, return on segment assets per group area
- **Sensitivity Analysis:** what-if parameters for price, volume, material, personnel and other operating costs; scenario RCO vs. the base case and the 2026 guidance

## Technologies
- Power BI Desktop (PBIP format: report and semantic model as text files, version-controllable with Git)
- Data model with a fact table, line items, group areas and year tables
- DAX (prior-year values, variances, KPIs, what-if parameters, bridge steps)
- Custom colour theme (theme JSON)
- Data source: Heidelberg Materials AG annual reports 2021-2025 (prepared as CSV and embedded in the model)

## Opening the project
1. Download and unzip `PowerBI_HeidelbergMaterials_FY2025_EN.zip`
2. Open `HeidelbergMaterials_FY2025_EN.pbip` in Power BI Desktop
3. Click **Refresh** (or "Refresh now" in the yellow bar). The data is stored in the model itself, so no file path has to be changed

The `Data/` folder contains the same figures as CSV files for reference.

## What I learned
- Building a clean data model for financial data (line items, segments, years)
- Implementing controlling KPIs and prior-year comparisons in DAX
- Visualising earnings bridges and scenario analyses clearly
