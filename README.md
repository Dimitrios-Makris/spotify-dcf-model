# Spotify Technology S.A. | Three-Statement Model and DCF

Integrated income statement, balance sheet and cash flow (FY2023A to FY2030E) driving an unlevered DCF, with trading comps, reverse DCF, sensitivities and a football field. Built in Excel from public filings. EUR m unless stated; fiscal year ends 31 December.

- **Model:** [`Dimitrios_Makris_Spotify_DCF_Model.xlsx`](Dimitrios_Makris_Spotify_DCF_Model.xlsx) (13 sheets, about 1,000 formulas; outputs are formula-driven except the scenario snapshot noted under Limitations)
- **Author:** Dimitrios Makris, Quantitative Finance Club of UoTA
- **Valuation date:** 20 November 2026, on the 30 September 2026 balance sheet

---

## Result

| Scenario | DCF value per share (EUR) | vs market |
|---|---|---|
| Bear | 216 | -59% |
| **Base** | **255** | **-51%** |
| Bull | 291 | -45% |
| Market reference (USD 577.03 at EUR/USD 1.099) | 525 | |

| Method | Low | High |
|---|---|---|
| DCF, WACC +/-0.5pp and g +/-0.5pp | 231 | 287 |
| DCF, Bear to Bull (cost cases only) | 216 | 291 |
| Peer EV/EBITDA 2026E | 210 | 246 |
| Peer EV/EBITDA 2027E | 213 | 241 |
| **Market reference** | **525** | |

Base case: WACC 9.6%, terminal growth 2.5%, EBIT margin rising from 12.8% (FY25A) to 16.4% (FY30E). Enterprise value EUR 43.0bn, net cash EUR 9.4bn, terminal value 76% of EV (11.4x 2030E EBITDA, terminal value rolled to year-end). Peer EV/EBITDA on three names gives EUR 210 to 246.

## What the market price implies

The DCF sits at roughly half of the market price. The reverse DCF solves for the EBIT margin that closes the gap at model revenue, WACC and terminal growth: **38.8% in every year and in perpetuity, 3.0x the FY25A margin.**

| EBIT margin | FY23A | FY24A | FY25A | FY26E | FY27E | FY28E | FY29E | FY30E | Market-implied |
|---|---|---|---|---|---|---|---|---|---|
| % of revenue | -3.4 | 8.7 | 12.8 | 14.1 | 14.9 | 15.6 | 16.2 | 16.4 | **38.8** |

The model does not claim the stock is overvalued. It shows how much has to come from outside this operating case: faster revenue growth, a much higher terminal margin, a longer growth runway, or a lower discount rate. At the market price Spotify trades on 36.2x 2026E EV/EBITDA against a peer median of 12.4x.

## Base case drivers

| | FY26E | FY27E | FY28E | FY29E | FY30E |
|---|---|---|---|---|---|
| Premium subscribers, growth | 8.5% | 7.0% | 6.0% | 5.0% | 4.0% |
| Premium ARPU, growth | 1.0% | 1.0% | 1.0% | 1.0% | 1.0% |
| Ad-supported MAU, growth | 8.0% | 6.0% | 5.0% | 4.0% | 3.0% |
| Ad revenue per MAU, growth | 0.0% | 2.0% | 2.0% | 2.0% | 2.0% |
| Cost of revenue, % of revenue | 67.0% | 66.6% | 66.3% | 66.0% | 66.0% |
| Sales and marketing, % of revenue | 8.4% | 8.3% | 8.2% | 8.1% | 8.0% |
| R&D, growth | 7% | 6% | 5% | 5% | 4% |
| G&A, growth | 5% | 4% | 4% | 3% | 3% |
| **Revenue (EUR m)** | 18,969 | 20,644 | 22,203 | 23,656 | 24,966 |
| **EBIT margin** | 14.1% | 14.9% | 15.6% | 16.2% | 16.4% |

Revenue grows at a 7.8% CAGR from FY25A (17,186). Gross margin rises from 32.0% to 34.0%.

**Scenarios change costs only.** Bear and Bull vary cost of revenue, sales and marketing, R&D and G&A. Revenue drivers are identical in all three cases, so the Bear to Bull range does not capture subscriber, ARPU or MAU risk. Use the sensitivity tables and the reverse DCF for that.

## Sensitivities

EUR per share, Base case.

| WACC / g | 1.5% | 2.0% | 2.5% | 3.0% | 3.5% |
|---|---|---|---|---|---|
| 8.6% | 257 | 272 | 289 | 308 | 332 |
| 9.1% | 244 | 256 | 270 | 287 | 307 |
| **9.6%** | 232 | 243 | **255** | 269 | 286 |
| 10.1% | 221 | 231 | 241 | 254 | 268 |
| 10.6% | 212 | 220 | 230 | 240 | 253 |

EBIT margin shift, all years (three of the five WACC columns on the Sensitivity sheet):

| EBIT margin shift, all years | WACC 8.6% | 9.6% | 10.6% |
|---|---|---|---|
| -4pp | 232 | 206 | 187 |
| -2pp | 260 | 230 | 208 |
| 0 | 289 | **255** | 230 |
| +2pp | 317 | 279 | 251 |
| +4pp | 345 | 304 | 273 |

Sensitivity grids are closed-form (`SUMPRODUCT` over the cash flow vector), so they recalculate live without data tables.

## Model structure

| Sheet | Content |
|---|---|
| Cover | Scenario selector output, switches, colour code |
| Assumptions | All inputs: growth drivers, cost paths by scenario, WACC, capital structure, dilution |
| Revenue | Premium subscribers x ARPU; ad-supported MAU x revenue per MAU; check against top-down case |
| Capex & D&A | Fixed-asset roll-forward |
| Income Statement | FY23A to FY30E |
| Balance Sheet | Balances in every period |
| Cash Flow Statement | Derived from the other two statements; ties to balance sheet cash |
| DCF | UFCF, discounting, terminal value, equity bridge, diagnostics, integrity checks |
| Sensitivity | WACC vs g; EBIT margin vs WACC |
| Reverse DCF | Market-implied EBIT margin, by WACC |
| Comps | Netflix, Universal Music Group, Warner Music Group |
| Football Field | Valuation ranges against market price |
| Notes & Sources | Every key assumption with location and basis |

Colour code: blue input, black formula, green cross-sheet link, yellow key assumption. Switches: scenario (Bear/Base/Bull), revenue case (bottom-up/top-down), mid-year convention, WACC override.

## Method

**Operating forecast**
- Revenue: Premium subscribers x ARPU; ad-supported MAU x revenue per MAU.
- Cost of revenue and sales and marketing as % of revenue; R&D and G&A as growth rates (semi-fixed).
- Working capital held at FY25A ratios, with no trend assumed (negative, from payment timing and deferred revenue). Capex 1.2 to 1.4x D&A.
- Stock-based compensation stays in EBIT; it is not added back.

**Free cash flow and discounting**
- UFCF = EBIT x (1 - t) + D&A - capex - change in NWC.
- Mid-year discounting from the 30-Sep-2026 balance sheet date. FY26 contributes the Q4 stub only (25.2% of the year, pro-rata).
- Terminal value: Gordon growth on a normalised 2031 year. Terminal capex is 1.2x D&A and the terminal NWC change is 2030E NWC x g, not the 2030E growth rate.
- Equity value is rolled from 30-Sep to the 20-Nov valuation date at the cost of equity.

**Cost of capital**

| Input | Value |
|---|---|
| Risk-free rate | 3.0%, long-dated government yield, rounded |
| Equity risk premium | 5.5% |
| Beta (levered) | 1.2, assumed |
| Cost of equity | 9.6% |
| Pre-tax cost of debt | 4.5% |
| Tax rate | 25% |
| Weights | Market value; debt is leases only (exchangeable notes were cash-settled in March 2026) |
| WACC | 9.57% |

**Equity bridge (30-Sep-2026)**
- Cash and short-term investments 9,888 (6,032 + 3,856) less lease liabilities 452 = net cash 9,436.
- Shares: 205.5m basic. Dilution by treasury stock method from the FY2025 20-F: 4.67m options at USD 198.32 and 1.32m RSUs. Diluted shares are computed at DCF value for the DCF price and at market price for market cap, which keeps the calculation non-circular.

## Integrity checks

Seven live checks on the DCF sheet, all passing in the delivered file: balance sheet balances; cash ties to cash flow statement; WACC greater than g and g within long-run nominal growth; sensitivity centre equals DCF price; football field snapshot current; revenue build within 3% of top-down; historical cash flow ties.

## Limitations

**Inputs and data**
- **Market price:** USD 577.03 is the NYSE close on 20-Nov-2026 and EUR/USD 1.099 is the Banca d'Italia reference rate for the same day. Both are inputs on the Comps sheet. Update them before relying on the market comparison and the reverse DCF.
- **Peers:** three names, EV/EBITDA only. Netflix net debt and EBITDA are estimates; Universal Music and Warner Music EBITDA are consensus figures. Warner Music has a September fiscal year. Treat the comps range as a cross-check.
- **Assumptions:** beta, cost of debt, equity risk premium, terminal growth and the cost paths are the author's assumptions. Beta has no regression behind it.
- **Tax:** the FY25 effective rate was 0.5% (12 on 2,224 pre-tax). The model uses 25%, in line with the 9M-2026 effective rate of 24.5%.

**Model mechanics**
- **Scenario snapshots:** Bear and Bull in the football field are pasted runs from 7-Dec-2026, not live. DCF check C61 flags if they go stale; re-run by switching the selector.
- **Historical cash flow:** derived from the balance sheet with a balancing line (FY24 and FY25). FY23 is not reconciled.
- **Capex roll-forward:** carries an undecomposed other-movements line (FY24 644, FY25 934).

## Sources

- Spotify Technology S.A., Form 6-K for Q3 2026 (SEC): cash and short-term investments, lease liabilities, shares outstanding, buybacks, notes settlement, 9M effective tax rate.
- Spotify Technology S.A., Form 20-F FY2025 (SEC): segment data, subscribers and MAU, options and RSUs.
- Market data, 20 November 2026: Spotify USD 577.03 NYSE close (Yahoo Finance) and EUR/USD 1.099 (Banca d'Italia reference rate), both 20 November 2026; peer market caps from Investing.com, Alpha Spread and Yahoo Finance; peer EBITDA consensus from Alpha Spread; Netflix net debt and EBITDA are the author's estimates from secondary sources (TickerNerd, Seeking Alpha). Sources are recorded in the cell comments on the Comps sheet.
- Spotify filings are on [SEC EDGAR](https://www.sec.gov/cgi-bin/browse-edgar?action=getcompany&CIK=1639920&type=20-F).

## Use

Open the workbook in Excel and enable calculation. Change inputs only in blue cells on the Assumptions sheet. To run another case, set the scenario selector (Assumptions C42: 1 Bear, 2 Base, 3 Bull). The workbook uses no macros and no external links.

## Disclaimer

Educational work built only from public information. It is not investment advice and does not represent the views of any employer or institution.
