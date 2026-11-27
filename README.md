# Caledonia Mining (CMCL): Valuing a Zimbabwean Gold Miner

**What is this stock worth, and what do you have to believe to pay US$17?**

An Excel valuation of Caledonia Mining Corporation Plc (NYSE American: CMCL), built from the company's own filings. It values one producing mine (Blanket) and one development project (Bilboes), then tests the answer against gold price, discount rate and royalty changes.

**Author:** Marlvin James Mukarati, BSc (Hons) Operations Research and Statistics, NUST
**Date:** 27 November 2026
**Status:** Student research project. Not investment advice.

---

## Result in one table

| Scenario | Gold price (US$/oz) | Value per share | Against US$17.04 |
|---|---|---|---|
| Bull | 4,400 | US$40.63 | +138% |
| **Base** | **3,600** | **US$23.53** | **+38%** |
| Base with 10% royalty tier | 3,600 | US$19.40 | +14% |
| Bear | 3,000 | US$10.47 | -39% |

Share price of US$17.04 is the 25 November 2026 close (market cap about US$329m).

**Conclusion:** fairly valued to modestly undervalued, with a very wide range. About 69% of base value comes from the Bilboes project, which needs about US$583m to build and has raised about US$150m. The current price implies the market values Bilboes at roughly 36% of its NPV. I use 60%, which is my judgement.

The one-page summary is in `Caledonia_Investor_Summary.pdf`.

## What is in this repository

| File | What it is |
|---|---|
| `Caledonia_Valuation_Model.xlsx` | The model. Live formulas, every input sourced, check cells that must read zero |
| `Caledonia_Investor_Summary.pdf` | One-page investor note |
| `README.md` | This document |

### Workbook sheets

| Sheet | Purpose |
|---|---|
| README | Colour legend, sources, change log |
| Historicals | Income statement, balance sheet, cash flow (FY2024, FY2025, H1 2025, H1 2026) and operating data |
| Inputs | All assumptions, with source or reasoning on each row. Yellow cells are my judgement or need confirming |
| Forecast | Blanket Mine, 2027 to 2034: production, costs, royalty, tax, capex, free cash flow |
| DCF | Equity bridge for the active scenario |
| Bilboes | The project's cash flows from the NI 43-101 report, repriced to the scenario gold price |
| Scenarios | Bull, base, bear and royalty stress, plus a table of value per share against gold price and discount rate |

**To change scenario:** on the Inputs sheet set "Active scenario" to 1 (base), 2 (bull) or 3 (bear). Colour code: blue is a hardcoded input, black is a formula, green links to another sheet.

## Method

1. **Historicals.** Extracted the income statement, balance sheet and cash flow from the FY2025 Form 20-F (audited) and the Q2 2026 interim statements (unaudited). Subtotals are formulas and are checked against reported totals.
2. **Blanket forecast, 2027 to 2034.** Production starts at 70,000 oz and falls 2% a year. On-mine cost is US$1,700/oz, rising 3% a year. Royalty follows Zimbabwe's price tiers. Tax is 25.75% on EBITDA less capex, because capex is deducted in full in the year it is spent. No terminal value, because reserves were positive for eleven years from 2024.
3. **Bilboes.** Took the report's post-tax free cash flows, repriced them to a long-term gold price (about 70% of the scenario price, the same ratio as the report's consensus to its spot price), moved part of 2026 capex into 2027 to match company guidance, and discounted at about 10.2% real.
4. **Equity bridge.** Blanket value less the 26% minority, plus Bilboes (risk-adjusted), plus net cash with the convertible notes at face value, plus exploration assets at book value. Divided by 19,335,079 shares.
5. **Scenarios and sensitivity.** Gold price, discount rate and royalty.

## Key assumptions

| Input | Value | Source |
|---|---|---|
| Discount rate (WACC) | 13.5% | Calculated, see below |
| Cost of equity | 17.8% | Risk-free 4.44% plus beta 0.84 times (4.23% mature market premium plus 11.66% Zimbabwe country risk premium) |
| Beta | 0.84 | Damodaran 2026 Precious Metals industry beta (Yahoo's 5-year beta for CMCL is 0.77) |
| Country risk premium | 11.66% | Damodaran country risk table, January 2026, Zimbabwe row |
| Debt weight | 34% | US$150m notes plus other debt, against market cap of US$329m |
| Cost of debt | 7.06% | Effective rate on the convertible notes, Q2 2026 statements note 23 |
| Tax rate | 25.75% | Zimbabwe, MD&A Q2 2026 |
| Minority share of Blanket | 26% | Q2 2026 statements note 5 |
| Bilboes value factor | 0.6 | **My judgement**, see limitations |
| Royalty | 3%, 5% or 10% by gold price | MD&A Q2 2026 (5% between US$1,200 and US$5,000, 10% above) |

## Findings

- **Bilboes is the story.** Risk-adjusted it is about 69% of base equity value. Blanket is about 24%.
- **Blanket's margin erodes.** With a flat gold price and 3% cost inflation, margin per ounce falls from about US$890 in 2027 to about US$190 in 2034, using the company's 2026 AISC guidance (US$2,500 to 2,700) as the starting point.
- **Gold price is the main driver.** Each US$300 fall in gold removes about US$7 per share.
- **Cash is misleading.** US$172m of cash sits against US$150m of convertible notes at face value, leaving net cash of only about US$3m.
- **The H1 2026 royalty of 6.7% of revenue was an artefact.** Gold was above US$5,000 for part of the half, which triggers the 10% tier. At US$3,600 the rate is 5%.

### Sensitivity: value per share (US$)

| Gold price | 11% | 13% | 15% |
|---|---|---|---|
| 3,000 | 12.78 | 10.89 | 9.28 |
| 3,600 | 27.28 | 24.23 | 21.57 |
| 4,200 | 41.54 | 37.32 | 33.64 |

## Limitations

I would rather state these than have them found.

1. **The Bilboes value factor (0.6) is judgement, not data.** At 1.0 the base value rises from about US$23.5 to about US$34. It reflects that the project is unfinanced, unbuilt and in a high-risk jurisdiction.
2. **The Bilboes report is dated August 2025,** before the 2026 budget changes. It assumes a 5% royalty. Its own royalty line works out to about 4% of revenue, and I use a more conservative 6.5% (5% government plus 1.5% to private royalty holders).
3. **The two assets use different price decks.** Blanket uses the scenario price held flat in nominal terms. Bilboes uses a long-term real price. They are not perfectly consistent.
4. **Blanket's forecast stops in 2034.** The October 2026 NI 43-101 update (effective 30 June 2026) raises measured and indicated resources 22% to 2.18 Moz (measured +48%, inferred -30%) at a US$3,000/oz price. But it declares no mineral reserves, no life-of-mine plan and no economic analysis, so I treat it as upside and keep the forecast to 2034.
5. **Working capital at Blanket is ignored,** and net cash includes the minority's share of Blanket's cash, which the filings do not let me separate.
6. **H1 2026 figures are unaudited,** and I did not use the Q3 2026 financial statements. Updated 2026 guidance (production 69,000 to 72,500 oz, capex US$94.3m) came from announcements I saw online and is not in the documents I used.
7. **The January 2026 Damodaran data is used.** A July 2026 update exists, and I could not verify its Zimbabwe row. Its figures would give a lower discount rate, near 10.8%.
8. **No Monte Carlo simulation.** Scenarios and sensitivity tables only.
9. **Blanket's enterprise value is floored at zero** in the scenario table, on the basis that the mine would be mothballed rather than run at a loss. Closure costs are not modelled.

## Sources

- Caledonia Mining Corporation Plc, Annual Report on Form 20-F for FY2025 (filed 24 April 2026)
- Caledonia, unaudited condensed interim financial statements, quarter and half year ended 30 June 2026
- Caledonia, Management's Discussion and Analysis, 10 August 2026
- DRA Projects (Pty) Ltd for Caledonia, Bilboes Gold Project NI 43-101 Technical Report (feasibility study), May 2026
- Caledonia, Bilboes Gold Project feasibility study results presentation
- Aswath Damodaran, country default spreads and risk premiums, January 2026
- Yahoo Finance for the CMCL share price and beta (25 November 2026)
- Gold price: AOL / USA Today daily gold price page, 25 November 2026

## How this was built

I used Claude (Anthropic) to help build and check the workbook and to draft this document. Every input is cited to a company filing or dataset, the model contains check cells that tie to reported figures, and the judgement calls are listed above.

## Disclaimer

This is an educational project. It is not investment advice.
