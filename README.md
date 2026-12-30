# Texas Roadhouse (TXRH) Valuation Model

An FCFF discounted cash flow valuation and integrated three-statement model for Texas Roadhouse, built in Excel.
Originally developed for MSc coursework at Brunel University London, then independently extended.

## Key results (valuation date: May 2026)
- Base case value: **$129 per share**, 28% below the $179 market price
- Scenario range: **$101 to $168 per share** (conservative to optimistic)
- Sensitivity range: **$96 to $202 per share** (WACC and terminal growth +/- 1 percentage point)
- FY2025 back-test: reported revenue came in 5.5% and EBIT 10.2% below a forecast made from FY2022-24 trends

## Screenshots
<img width="1777" height="560" alt="image" src="https://github.com/user-attachments/assets/9fceb7ad-2f64-4023-b933-631761b810fe" />
<img width="1822" height="592" alt="image" src="https://github.com/user-attachments/assets/95a99925-6ab5-4042-ab3d-28052cc5d2bb" />

## Workbook structure
| Sheet | What it does |
|---|---|
| Model Guide | How the sheets link, key simplifications |
| DCF valuation | 5-year FCFF forecast, WACC (CAPM) and terminal value (Gordon Growth), with scenario switches |
| 3-Statement Model | Linked income statement, balance sheet and cash flow (FY2023A to FY2030E) with a balance check |
| Sensitivity | Implied share price across WACC and terminal growth assumptions |
| Variance FY2025 | Forecast vs reported FY2025 results, with explanations |
| Valuation Summary | Football field chart of valuation ranges against the share price |
| Historical Financials | Reported FY2016-FY2025 figures used by the model, plus FY2026E-FY2027E input assumptions |

## Key modelling choices
- Operating lease liabilities are excluded from debt by default (switch), because lease costs are already deducted in EBIT under US GAAP.
- Cost of debt = risk-free rate + 1.5% credit spread, as the company has no bank borrowings.
- Buybacks absorb surplus cash above a minimum balance, so the model never needs a revolving facility.

## What I learned
Back-testing showed how small growth and margin assumptions compound over several years.
I now test forecasts against actual results before trusting them.

## Data
Historical figures from Texas Roadhouse annual reports (Form 10-K), FY2016-FY2025. Share price as of May 2026.
Personal educational project. Not investment advice.
