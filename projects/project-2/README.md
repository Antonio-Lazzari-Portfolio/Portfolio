# Personnel Cost & Profitability Analysis: Maintenance and Operations Staff (Al-Zour Refinery, Kuwait)

> Excel model that calculates the full monthly and yearly cost of each position and compares it with the payment from the client (KIPIC), including profit, ROI and break-even point. Built during my internship as a Project Cost Controller.
**Model:** [`Cost_Analysis.xlsx`](Cost_Analysis.xlsx)

*Note: all figures have been altered for data privacy reasons.*

## 🎯 Goal
As part of a manpower optimisation (Manpower Summary, August 2024), the task was to assess which positions in the Sulphur, Tankage and Marine areas could be staffed profitably. For each position, the model shows whether the client's monthly payment covers the true total cost of an employee and how long it takes for a hire to pay off.

## ⚙️ Features
- **Full cost per employee:** take-home salary plus annual leave accrual, end-of-service benefit (ESB), sick leave, housing & food allowance, overtime, transportation, visa, air ticket, medical fitness, PPE and consumables
- **Central assumptions as parameters:** allowance and overtime rates as well as visa, ticket and medical costs are entered once and flow through to every position
- **Transport cost comparison:** cost per employee for coaster, bus and car (rent + fuel / number of passengers)
- **Profitability:** monthly and yearly profit, ROI and break-even point (in years, months and days) per position
- **Linked to the manpower summary:** salaries and billing rates are pulled from the `Salaries` sheet (current staffing, Kuwaiti replacement, August 2024 proposal)

## 📊 Results (total, 14 position categories / 19 employees)

| Metric | Value |
|---|---|
| Yearly cost | approx. 265,000 |
| Yearly payment from the client | approx. 376,000 |
| ROI | approx. 42% |
| Break-even | approx. 8.5 months |

Most positions are profitable. A few positions (e.g. Operation Supervisor Sulphur), however, do not cover their costs, which made them visible as candidates for renegotiation or restaffing.

## 🛠️ Technologies
- Excel (linked worksheets, absolute/relative references, central parameters)
- Cost accounting, full-cost calculation, ROI and break-even analysis

## 🚀 Opening the model
```bash
git clone https://github.com/lazzariantonio50-lang/Portfolio.git
cd Portfolio/projects/project-2
# open Cost_Analysis.xlsx in Excel or LibreOffice Calc
```

## 📚 What I learned
- Systematically capturing all hidden cost components of a position (accruals, allowances, ancillary costs)
- Building a model so that assumptions can be changed in one place
- Presenting profitability per position clearly for project management

## 🔮 Next steps
- Add a scenario analysis (e.g. changes in salaries or billing rates)
- Dashboard with charts for project management
