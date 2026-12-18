# Sales Forecast with Python: Levi Strauss & Co.

> Group project (Group 4) for the colloquium in Managerial Accounting & Cost Analysis (MACA) at the University of Tübingen, based on the Harvard Business School case on Levi Strauss & Co. and its AI-based sales forecast with Wipro. We build a simple regression forecast of monthly gross sales in Python, test it out of sample, forecast 2022 and give recommendations to the CFO.

**Notebook:** [`Group 4_MACA_Colloquium_Jupyter Notebook_V5.ipynb`](Group%204_MACA_Colloquium_Jupyter%20Notebook_V5.ipynb)

## Goal
Can internal unit projections predict Levi Strauss's monthly gross sales (US and Canada), and how far should the CFO trust an algorithmic forecast compared with the manual bottom-up forecast?

## Approach
1. **Case analysis:** why the CFO partnered with Wipro instead of improving the manual forecast; main implementation challenges (data quality, employee trust, black-box model) and one measure for each
2. **Data preparation:** monthly unit projections and realized gross sales 2014–2021 plus projections for 2022 (pandas); annual totals show the COVID-19 drop in 2020 (about −25%)
3. **Regression model:** OLS of monthly gross sales on projected units (`np.polyfit`), forecast per month, own MAPE function and R²
4. **Out-of-sample test:** model trained on 2014–2017 and tested on 2018–2021, with MAPE and signed error per year
5. **Forecast 2022:** projections checked against the case exhibit, annual forecast and a plausibility check against reported revenue growth
6. **Recommendations:** how to use the AI forecast, how to react to a possible slowdown (inventory, prices, marketing) and what to tell investors about guidance

## Key findings
- Projected units explain about **96%** of the variation in monthly gross sales (R² = 0.963) with an average error of **4.1%** (MAPE)
- The slope of **USD 23.56 per unit** is the realized revenue per projected unit, far below list prices because of discounts, the wholesale channel and the product mix
- Out of sample the error stays at 3.6–5.3% (peak in 2020), but the model **over-forecasts in every test year** by about 2–3%
- Forecast 2022: about **USD 2.35bn** gross sales (+10% vs. 2021), adjusted down to about USD 2.30bn (+7%) for the known bias
- Recommendation: take the algorithm seriously as one of two inputs, react to a slowdown first through faster inventory processes rather than broad price cuts, and do not raise guidance on a Q1 boosted by the ERP launch

## Technologies
- Python 3, Jupyter Notebook
- pandas, NumPy (OLS regression with `polyfit`)
- Forecast metrics: MAPE, R², signed percentage error, train/test split

> The case data (HBS supplementary Excel files 9-224-736 and 9-224-738) is not included in this repository; the notebook shows the saved outputs.

## What I learned
- Building and checking a forecast model step by step instead of trusting a single fit
- Why out-of-sample testing matters: a model that fits the past well can still be biased when conditions change
- Translating model results into concrete recommendations for finance, operations and investor communication
