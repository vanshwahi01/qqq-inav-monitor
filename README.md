# QQQ iNAV

Rebuilds the value of the Invesco QQQ ETF from its daily holdings and compares it with the price QQQ actually closed at. The gap is the ETF's premium or discount. 
It runs for free on GitHub Actions every weekday after the US close and updates this page.

<!-- latest:start -->
**As of December 9, 2026**

| iNAV | QQQ close | Premium / discount | Official NAV |
|---|---|---|---|
| $653.75 | $653.69 | -0.8 bp | $649.83 (2026-12-08) |

![Premium / discount chart](output/chart.png)

<details><summary>Top 10 holdings</summary>

| Ticker | Weight | Close | Move | Contrib. |
|---|---|---|---|---|
| AAPL | 8.93% | $352.27 | -0.50% | -4.5 bp |
| MSFT | 6.13% | $457.89 | -3.98% | -24.4 bp |
| NVDA | 5.42% | $132.82 | +2.28% | +12.3 bp |
| AMZN | 4.83% | $257.55 | -0.72% | -3.5 bp |
| MU | 3.58% | $739.08 | +11.11% | +39.8 bp |
| META | 3.39% | $651.17 | -1.43% | -4.8 bp |
| TSLA | 3.31% | $349.02 | -4.30% | -14.2 bp |
| AMD | 3.26% | $437.85 | +4.51% | +14.7 bp |
| WMT | 2.93% | $126.22 | -0.07% | -0.2 bp |
| GOOGL | 2.89% | $282.54 | -0.71% | -2.0 bp |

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
