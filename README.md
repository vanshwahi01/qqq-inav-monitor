# QQQ iNAV

Rebuilds the value of the Invesco QQQ ETF from its daily holdings and compares it with the price QQQ actually closed at. The gap is the ETF's premium or discount. 
It runs for free on GitHub Actions every weekday after the US close and updates this page.

<!-- latest:start -->
**As of December 28, 2026**

| iNAV | QQQ close | Premium / discount | Official NAV |
|---|---|---|---|
| $678.81 | $678.67 | -2.0 bp | $680.72 (2026-12-24) |

![Premium / discount chart](output/chart.png)

<details><summary>Top 10 holdings</summary>

| Ticker | Weight | Close | Move | Contrib. |
|---|---|---|---|---|
| AAPL | 7.53% | $343.76 | -0.55% | -4.2 bp |
| MSFT | 5.20% | $463.73 | -0.62% | -3.2 bp |
| NVDA | 5.12% | $141.85 | +0.01% | +0.1 bp |
| AMZN | 4.45% | $274.04 | -0.06% | -0.3 bp |
| AVGO | 4.27% | $404.12 | +1.44% | +6.2 bp |
| META | 3.66% | $729.11 | -1.06% | -3.9 bp |
| SPCX | 3.54% | $154.47 | -0.44% | -1.6 bp |
| TSLA | 3.49% | $385.83 | -1.95% | -6.8 bp |
| MU | 3.46% | $746.26 | -1.83% | -6.3 bp |
| AMD | 3.45% | $484.13 | +0.63% | +2.2 bp |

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
