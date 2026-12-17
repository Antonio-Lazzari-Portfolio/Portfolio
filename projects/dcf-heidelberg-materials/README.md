# DCF Company Valuation: Heidelberg Materials AG

> Valuation of Heidelberg Materials AG (ticker HEI, ISIN DE0006047004) using the discounted cash flow method as of the valuation date 31 Dec 2024, including financial due diligence, forecast and derivation of the cost of capital. Grade 1.7
**Model:** [`DCF.xlsx`](DCF.xlsx)

## Goal
To determine the fundamental enterprise value and value per share of Heidelberg Materials and compare it with the share price on 30 Dec 2024.

## Approach
1. **Financial due diligence:** vertical and horizontal analysis of the income statement and balance sheet (2021-2024), plus analysis of net working capital and the cash conversion cycle
2. **Three-stage forecast:**
   - short term (2025-2027): revenue growth per segment based on a weighted average of historical development, with conservative, realistic and aggressive scenarios
   - medium term (2028-2032): GDP forecasts of the relevant markets as a proxy, weighted by each region's share of revenue
   - terminal value: growth rate derived from the 2021-2032 revenue CAGR (approx. 2.8%)
3. **Cost of capital:**
   - risk-free rate from the Svensson yield curve (Deutsche Bundesbank data)
   - beta via regression against the DAX (CAPM) and alternatively via a peer group (Holcim, CRH, Saint-Gobain)
   - cost of debt from market values of the bonds
4. **Valuation:** DCF using the WACC approach, with the APV approach for comparison

## Results (base case)

| Metric | Value |
|---|---|
| WACC | approx. 12.0% |
| Enterprise value | approx. €15.3bn |
| Equity value | approx. €10.2bn |
| Value per share (WACC) | approx. €56 |
| Value per share (APV) | approx. €53 |
| Share price 30 Dec 2024 | €117.92 |

The model therefore arrives at a considerably lower value than the market on the valuation date. A key driver is the comparatively high cost-of-capital assumption (beta approx. 1.4, market risk premium approx. 9%).

## Methods & Tools
- Excel (financial model with scenarios)
- DCF (WACC and APV), CAPM, peer-group beta (unlevering/relevering)
- Nelson-Siegel-Svensson model for the risk-free rate
- Data sources: 2024 annual report, S&P Capital IQ, Deutsche Bundesbank, Yahoo Finance

## What I learned
- Building a complete valuation model from due diligence to value per share
- Justifying assumptions (growth, beta, capital structure) and assessing their impact on the result
- Differences between the WACC and APV approaches in practice
