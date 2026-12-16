# Kalshi NFL price history

Daily snapshot of every open Kalshi NFL market (moneylines, spreads, totals,
player props), filed by NFL regular-season week (1-18).

```
data/2026/
  index.json                  weeks + last update
  week-08/
    snapshots/2026-10-25.json full snapshot for that day
    history.csv               one row per market per day
    movement.json             price path per market + top movers
```

Runs daily at 15:00 UTC via `.github/workflows/daily.yml`; run it by hand from
the Actions tab. Week numbers count from `NFL_WEEK1_TUESDAY` (Tue–Mon weeks).

Run locally: `pip install -r requirements.txt && python kalshi_history.py`

Futures, preseason and out-of-range markets are skipped: the futures history file passed GitHub's 100 MB limit in December 2026 and every push failed.
