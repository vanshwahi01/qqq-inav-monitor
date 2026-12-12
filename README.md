# QQQ iNAV

Rebuilds the value of the Invesco QQQ ETF from its daily holdings and compares it with the price QQQ actually closed at. The gap is the ETF's premium or discount. 
It runs for free on GitHub Actions every weekday after the US close and updates this page.

<!-- latest:start -->
**As of December 11, 2026**

| iNAV | QQQ close | Premium / discount | Official NAV |
|---|---|---|---|
| $640.69 | $640.57 | -1.8 bp | $640.69 (2026-12-11) |

![Premium / discount chart](output/chart.png)

<details><summary>Top 10 holdings</summary>

| Ticker | Weight | Close | Move | Contrib. |
|---|---|---|---|---|
| AAPL | 8.84% | $338.65 | -0.81% | -7.2 bp |
| MSFT | 5.82% | $439.91 | -0.38% | -2.2 bp |
| NVDA | 5.38% | $127.53 | +1.56% | +8.4 bp |
| AMZN | 4.78% | $252.39 | +1.00% | +4.8 bp |
| MU | 3.93% | $756.75 | +6.62% | +26.0 bp |
| META | 3.43% | $687.34 | +5.85% | +20.1 bp |
| AMD | 3.26% | $420.28 | +3.15% | +10.3 bp |
| TSLA | 3.24% | $349.17 | +0.37% | +1.2 bp |
| WMT | 2.97% | $124.17 | -0.36% | -1.1 bp |
| SPCX | 2.93% | $144.76 | +3.98% | +11.6 bp |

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
