# QQQ iNAV

Rebuilds the value of the Invesco QQQ ETF from its daily holdings and compares it with the price QQQ actually closed at. The gap is the ETF's premium or discount. 
It runs for free on GitHub Actions every weekday after the US close and updates this page.

<!-- latest:start -->
**As of November 30, 2026**

| iNAV | QQQ close | Premium / discount | Official NAV |
|---|---|---|---|
| $659.08 | $658.15 | -14.1 bp | $658.70 (2026-11-30) |

![Premium / discount chart](output/chart.png)

<details><summary>Top 10 holdings</summary>

| Ticker | Weight | Close | Move | Contrib. |
|---|---|---|---|---|
| ADBE | 0.00% | $226.43 | -3.56% | -0.0 bp |
| AMD | 0.00% | $427.78 | +0.76% | +0.0 bp |
| ABNB | 0.00% | $178.11 | -0.59% | -0.0 bp |
| ALNY | 0.00% | $162.63 | -0.04% | -0.0 bp |
| GOOG | 0.00% | $291.78 | +7.10% | +0.0 bp |
| GOOGL | 0.00% | $295.16 | +7.35% | +0.0 bp |
| AMZN | 0.00% | $258.74 | +1.82% | +0.0 bp |
| AEP | 0.00% | $127.02 | -0.51% | -0.0 bp |
| AMGN | 0.00% | $466.52 | -1.59% | -0.0 bp |
| ADI | 0.00% | $350.87 | +1.41% | +0.0 bp |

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
