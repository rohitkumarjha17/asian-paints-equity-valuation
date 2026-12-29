# Asian Paints: Equity Valuation and Financial Model

A three-statement financial model and equity research report on Asian Paints Ltd (NSE: ASIANPAINT), valued with a discounted cash flow (DCF) and comparable company analysis.

**Result:** blended value of **₹1,428 per share** against a price of ₹2,450 (29 December 2026), about 42% lower.

![Valuation range](images/valuation_range.png)

## Files

| File | Contents |
|---|---|
| [Asian_Paints_Valuation_Model.xlsx](Asian_Paints_Valuation_Model.xlsx) | 14-sheet Excel model with live formulas |
| [Asian_Paints_Equity_Research_Report.docx](Asian_Paints_Equity_Research_Report.docx) | 3-page research report |

## What the project covers

- **Three-statement model:** linked income statement, balance sheet and cash flow, FY22 to FY31E, built from five annual reports and 13 quarters of results
- **Forecasts:** revenue, margins, working capital, capex and free cash flow
- **DCF:** 10-year cash flows, CAPM cost of equity, WACC and terminal value
- **Comparable companies:** Berger Paints, Kansai Nerolac, JSW Dulux, Indigo Paints and Pidilite
- **Risk analysis:** bear, base and bull scenarios, sensitivity tables and a reverse DCF

![Forecast](images/forecast.png)

## Valuation summary

| Method | Weight | Low (₹) | Mid (₹) | High (₹) |
|---|---|---|---|---|
| DCF (bear / base / bull) | 60% | 677 | 926 | 1,137 |
| EV/EBITDA | 20% | 1,877 | 2,237 | 3,261 |
| P/E | 20% | 1,768 | 2,122 | 3,054 |

Key base-case inputs: WACC 12.7%, cost of equity 12.8%, terminal growth 6%.

| ₹ crore | FY26A | FY31E |
|---|---|---|
| Revenue | 35,584 | 59,948 |
| EBITDA margin | 18.8% | 19.9% |
| EPS (₹) | 45.1 | 84.9 |

## How to use the model

1. Open the workbook in Microsoft Excel. The sensitivity tables use Excel Data Tables.
2. Change the scenario in cell `C5` of the `Scenarios` sheet.
3. Edit the yellow cells to test your own assumptions.
4. Check that the integrity checks on the `Cover` sheet still pass.

The Word report does not update when the model changes.

## Limitations

- The DCF and the peer multiples disagree sharply. The DCF is conservative: it implies a terminal EV/EBITDA of 8.1x, while the current price would need 32.3x.
- The method weights, the 20% quality premium over peers and the 25x multiple for associates and minority interests are judgements.
- Beta estimates vary widely by source; the model uses 1.05.
- Quarterly and peer data come from Screener.in, not directly from company filings.

Full sources are listed in the `Sources` sheet.

## Disclaimer

This is an educational project, not investment advice. It is not affiliated with Asian Paints Ltd.
