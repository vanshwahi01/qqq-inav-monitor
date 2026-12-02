# QQQ iNAV

Rebuilds the value of the Invesco QQQ ETF from its daily holdings and compares it with the price QQQ actually closed at. The gap is the ETF's premium or discount. 
It runs for free on GitHub Actions every weekday after the US close and updates this page.

<!-- latest:start -->
**As of December 2, 2026**

| iNAV | QQQ close | Premium / discount | Official NAV |
|---|---|---|---|
| $668.35 | $668.42 | +1.1 bp | $669.85 (2026-12-01) |

![Premium / discount chart](output/chart.png)

<details><summary>Top 10 holdings</summary>

| Ticker | Weight | Close | Move | Contrib. |
|---|---|---|---|---|
| AAPL | 8.59% | $351.55 | +0.10% | +0.9 bp |
| NVDA | 6.33% | $152.13 | -2.89% | -18.3 bp |
| MSFT | 5.93% | $475.01 | -0.09% | -0.6 bp |
| AMZN | 4.75% | $262.50 | +0.01% | +0.0 bp |
| MU | 3.82% | $736.92 | +0.73% | +2.8 bp |
| TSLA | 3.74% | $423.49 | -0.23% | -0.8 bp |
| AMD | 3.50% | $462.10 | -0.35% | -1.2 bp |
| META | 3.23% | $646.82 | -0.18% | -0.6 bp |
| GOOGL | 2.95% | $293.71 | -2.09% | -6.2 bp |
| WMT | 2.87% | $128.22 | +0.68% | +2.0 bp |

</details>
<!-- latest:end -->

Dashboard with a zoomable chart: download [`output/index.html`](output/index.html) and open it in a browser.

## How it works

1. Download QQQ's holdings from Invesco: the number of shares it owns of each stock, plus cash.
2. Get each stock's closing price from Yahoo Finance.
3. **iNAV** = (Σ shares × close + cash) ÷ QQQ shares outstanding.
4. **Premium / discount** = QQQ close vs iNAV, in basis points.
5. Run a few data checks (missing prices, possible stock splits, a valuation that doesn't reconcile with Invesco's weights), save everything to SQLite, and rebuild the dashboard and this page.

## Run it

```bash
pip install -r requirements.txt
python inav.py backfill --days 60   # build some history
python inav.py daily                # today's run
open output/index.html
```

## Notes

- End of day only. Real iNAVs are published every 15 seconds from live prices.
- There's no free source for shares outstanding (Yahoo's was 40% off), so it's backed out from the official NAV on the holdings date.
- The shaded history is valued with today's holdings, so it drifts the further back it goes.
