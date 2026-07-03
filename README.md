# Trader Behavior & Market Sentiment Analysis
### Hyperliquid Trading Performance Across Bitcoin Fear & Greed Regimes

An exploratory data science study of the relationship between market sentiment (the Bitcoin Fear & Greed Index) and trader performance on **Hyperliquid**, a decentralized derivatives exchange. The analysis covers **211,224 trade executions** across two years (May 2023 – May 2025) and **730 daily sentiment readings**.

**Prepared by:** Priyanka M · [LinkedIn](https://linkedin.com/in/decstar06) · priyankapriyanka94642@gmail.com

---

## TL;DR — Key Finding

> **Market sentiment does predict trading performance — but the relationship is asset-dependent and frequently inverted once you decompose the aggregate.**

At the market-wide level, win rate and profitability peak during **Extreme Greed**. But this pattern is driven almost entirely by a single token (**HYPE**, 32% of all trade volume) and **does not hold for Bitcoin** — the asset the sentiment index is actually built on.

For BTC specifically, **Fear outperforms Greed** on both win rate (87.6% vs. 74.9%) and mean realized PnL — a difference confirmed **statistically significant** (Welch's t-test, p < 0.001; two-proportion z-test, p < 0.001).

**Implication:** A blanket "buy the greed" or "buy the fear" rule would take opposite-signed positions depending on whether it was applied to BTC or HYPE. Sentiment-based strategies must be calibrated **per asset**, not market-wide.

---

## Repository Structure

```
.
├── README.md                     # You are here
├── data/                         # Source datasets
│   ├── historical_data.csv       # Hyperliquid trade history
│   └── fear_greed_index.csv      # Bitcoin Fear & Greed Index
├── notebooks/
│   └── analysis.ipynb            # Full analysis pipeline (Colab-ready)
├── report/
│   └── Trader_Sentiment_Analysis_Report.docx   # Formal analytical report
├── dashboard/
│   └── index.html                # Interactive sentiment-vs-performance dashboard
├── figures/                      # Exported charts
│   ├── chart1_winrate_comparison.png
│   ├── chart2_pnl_comparison.png
│   ├── chart3_position_size.png
│   ├── chart4_buy_sell_tilt.png
│   └── chart5_timeseries.png
└── docs/
    └── PRD.docx                  # Product Requirements Document
```

---

## Methodology

The analysis follows an eight-phase pipeline:

1. **Data loading & inspection** — schema validation, row counts, date-range diagnostics.
2. **Cleaning** — timestamp parsing, type casting, null handling. *(A distinct-year frequency check on raw timestamps corrected an initial string-sort artifact that had misreported the date range.)*
3. **Merging** — daily-grain join of trade data to sentiment classification; 6 unmatched records (0.003%) excluded.
4. **Exploratory analysis** — PnL, win rate, position size, and order direction by sentiment regime.
5. **Segmentation** — asset-level decomposition (BTC vs. HYPE vs. aggregate) to test generalizability.
6. **Statistical validation** — Welch's t-test and two-proportion z-test on the BTC Fear-vs-Greed differential.
7. **Visualization** — five charts, each answering a specific business question.
8. **Reporting** — findings translated into actionable, asset-specific strategy recommendations.

> **Note on realized PnL:** ~53% of trade records carry a Closed PnL of exactly zero (position-opening or partial-fill events). All profitability and win-rate metrics are computed on the realized (non-zero) subset to avoid understating effect size; volume and behavioral metrics use the full dataset.

---

## Key Findings

| # | Question | Finding |
|---|----------|---------|
| 1 | Does sentiment predict success consistently? | No — BTC's win-rate pattern is nearly inverted vs. the market aggregate. |
| 2 | Which asset drives the aggregate? | HYPE (32% of volume) — it, not a universal effect, produces the "greed is good" appearance. |
| 3 | Do traders take more risk in Fear or Greed? | Position sizes are ~2.5× larger in Fear, without a proportional improvement in outcome. |
| 4 | Does order flow shift with sentiment? | Extreme Greed is the only regime with a clear Sell-side majority (55%), consistent with profit-taking. |
| 5 | Is the effect stable over time? | Visible PnL volatility tracks trade volume (75% of trades occurred in 2025) — a data-density effect, not a regime shift. |

---

## Interactive Dashboard

The [`dashboard/index.html`](dashboard/index.html) file is a self-contained interactive view. Filter by asset (All / BTC / HYPE) to watch the win-rate and PnL figures recompute live — directly demonstrating the core "aggregate lies, filter by asset" finding.

*(If GitHub Pages is enabled for this repo, a live version is available at the Pages URL.)*

---

## How to Reproduce

1. Open [`notebooks/analysis.ipynb`](notebooks/analysis.ipynb) in [Google Colab](https://colab.research.google.com) or Jupyter.
2. Upload the two files from [`data/`](data/) into the runtime.
3. Run all cells top to bottom.

**Stack:** Python · pandas · NumPy · SciPy · statsmodels · Matplotlib

---

## Limitations

- No leverage field exists in the trade data; position size (USD notional) is used as a risk-appetite proxy.
- The Fear & Greed Index is BTC-specific; applying it to non-BTC assets (68% of volume) assumes sentiment spillover.
- Correlation does not establish causation — broad market conditions may drive both sentiment and outcomes.
- 2023 data is sparse (344 trades) and should be weighted accordingly.

See the [full report](report/Trader_Sentiment_Analysis_Report.docx) for detailed limitations and future work.

---

## License

Prepared as a submission for the PrimeTrade.ai data science evaluation. Datasets belong to their respective owners.
