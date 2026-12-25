# QQQ iNAV

Rebuilds the value of the Invesco QQQ ETF from its daily holdings and compares it with the price QQQ actually closed at. The gap is the ETF's premium or discount. 
It runs for free on GitHub Actions every weekday after the US close and updates this page.

<!-- latest:start -->
**As of December 24, 2026**

| iNAV | QQQ close | Premium / discount | Official NAV |
|---|---|---|---|
| $680.72 | $680.84 | +1.7 bp | $677.36 (2026-12-23) |

![Premium / discount chart](output/chart.png)

<details><summary>Top 10 holdings</summary>

| Ticker | Weight | Close | Move | Contrib. |
|---|---|---|---|---|
| AAPL | 7.50% | $345.67 | +0.95% | +7.1 bp |
| MSFT | 5.15% | $466.63 | +1.40% | +7.2 bp |
| NVDA | 5.11% | $141.83 | +0.72% | +3.7 bp |
| AMZN | 4.45% | $274.21 | +0.35% | +1.6 bp |
| AVGO | 4.30% | $398.38 | -0.32% | -1.4 bp |
| META | 3.64% | $736.89 | +0.91% | +3.3 bp |
| SPCX | 3.55% | $155.15 | +0.15% | +0.6 bp |
| MU | 3.53% | $760.19 | -1.41% | -5.0 bp |
| AMD | 3.51% | $481.10 | -1.34% | -4.7 bp |
| TSLA | 3.51% | $393.52 | -0.13% | -0.5 bp |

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
