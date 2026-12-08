# QQQ iNAV

Rebuilds the value of the Invesco QQQ ETF from its daily holdings and compares it with the price QQQ actually closed at. The gap is the ETF's premium or discount. 
It runs for free on GitHub Actions every weekday after the US close and updates this page.

<!-- latest:start -->
**As of December 7, 2026**

| iNAV | QQQ close | Premium / discount | Official NAV |
|---|---|---|---|
| $644.03 | $644.16 | +2.0 bp | $654.76 (2026-12-04) |

![Premium / discount chart](output/chart.png)

<details><summary>Top 10 holdings</summary>

| Ticker | Weight | Close | Move | Contrib. |
|---|---|---|---|---|
| AAPL | 8.66% | $349.46 | +1.04% | +9.0 bp |
| NVDA | 5.75% | $130.87 | -5.72% | -32.9 bp |
| MSFT | 5.74% | $458.57 | +1.90% | +10.9 bp |
| AMZN | 4.71% | $255.26 | +0.29% | +1.4 bp |
| MU | 3.89% | $678.12 | -6.73% | -26.2 bp |
| TSLA | 3.70% | $368.12 | -10.36% | -38.3 bp |
| AMD | 3.49% | $428.69 | -4.98% | -17.4 bp |
| META | 3.19% | $650.60 | +3.98% | +12.7 bp |
| WMT | 2.92% | $125.72 | -0.82% | -2.4 bp |
| GOOGL | 2.87% | $287.75 | +0.83% | +2.4 bp |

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
