# India's Payment Revolution: UPI vs Credit Cards (2019–2025)

## Overview
An analysis of RBI Payment System Indicator data examining how UPI has disrupted 
traditional card payments in India, and where credit cards are fighting back.

**Tools:** Power BI (Power Query, DAX, Data Visualization)  
**Data Source:** [India Digital Payments & Settlement Systems — RBI (Kaggle)](https://www.kaggle.com/datasets/mohitdatafisci/india-digital-payments-and-settlement-systems-rbi)  
*Original data sourced from RBI Payment System Indicators, compiled on Kaggle*  
**Period:** November 2019 – November 2025

---

## Key Insights

- **UPI owns 94.27% of all transactions by volume** — processing 6.31M lakh transactions vs Credit Cards' 200.60K lakh over the same period
- **Credit cards own high-value transactions** — avg ticket size ₹3,700–5,600 vs UPI's ₹1,300–1,900, signalling payment instrument stratification by value
- **UPI avg ticket is rising** (+47% from 2019 to 2025) while credit card avg ticket is declining — the two are converging
- **Online credit card spend has overtaken physical PoS** — e-commerce and subscriptions are where credit cards are winning
- **Debit card collapse** — avg ticket dropped from ₹3,373 to ₹1,132, fully cannibalised by UPI for everyday transactions
- **Both UPI and CC growth are normalising** — post-COVID hypergrowth is over, markets are maturing

---

## Dashboard Pages

### Page 1 — The Big Shift
UPI dominance story — volume, market share, and the payment shift from 2019 to 2025

![The Big Shift](page1_the_big_shift.png)

### Page 2 — Credit Card Deep Dive
Credit card growth trends, online vs physical spend split, and YoY growth normalisation

![Credit Card Deep Dive](page2_credit_card_deep_dive.png)

### Page 3 — Who Owns What
Average ticket size comparison, total value processed, and UPI growth maturity

![Who Owns What](page3_who_owns_what.png)

---

## Files
| File | Description |
|---|---|
| `RBI_PAYMENTS_ANALYSIS.pbix` | Power BI dashboard (download to interact) |
| `RBI_Payments_Analysis.pdf` | Exported PDF version |
| `RBI_Cleaned_Final.csv` | Cleaned dataset used for analysis |

---

## Tech Stack
- **Power Query** — data cleaning, column selection, type casting, removing junk rows
- **DAX** — calculated columns (avg ticket size), measures (market share %, YoY growth %)
- **Power BI Visuals** — line charts, area charts, donut chart, KPI cards

---

## About
Built as part of a data analytics portfolio targeting fintech and analytics roles.  
Data originates from RBI's public Payment System Indicators reports.
