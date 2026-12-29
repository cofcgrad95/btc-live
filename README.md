# BTC Live (iPhone Home Screen web app)

Live BTC/USD dashboard as a static PWA.

- **Live site:** https://cofcgrad95.github.io/btc-live/
- **Repo:** https://github.com/cofcgrad95/btc-live

All asset paths are relative so the app works under the `/btc-live/` GitHub Pages subpath.

## Add to an iPhone Home Screen

1. Open https://cofcgrad95.github.io/btc-live/ in **Safari** (not Chrome).
2. Tap the Share button, then **Add to Home Screen**.
3. The icon should read **BTC Live**.
4. Open it from the Home Screen so it runs standalone (no Safari chrome).

iOS Safari suspends WebSockets when the app is backgrounded. This page
reconnects automatically on `visibilitychange` and `pageshow` when you return.

The service worker caches only the app shell (HTML, manifest, icons). It never
caches live prices or candle API responses.

An 8/21 EMA Cross panel shows the 8- and 21-period exponential moving averages
on weekly, monthly, and quarterly UTC candles built from daily Coinbase BTC-USD history (and Bitstamp BTCUSD before July 20, 2015) (closed candles only),
including the most recent cross and a linked price + EMA chart.

A High/Low panel lets you pick a period (all-time through 1 minute) and shows the high, the low, the range, and where the current price sits, with times in Pacific Time. Long-range daily candles are cached in this browser for about an hour.

Display only — this page never places orders, never asks you to sign in, and
never connects to an exchange account.

A 5% move alert strip at the top of the page flags when Bitcoin (five-exchange USD average vs the saved reference price) or IBIT (vs the previous close) is 5% or more up or down.

An IBIT (iShares Bitcoin Trust ETF, NASDAQ) panel shows the latest price, previous close, today's $ and % change, day high/low, market session, quote time in Pacific Time, and source. Quotes come from CNBC's public keyless quote feed; if that fails and a Twelve Data key is saved in this browser by MKT Live, Twelve Data is the fallback. An editable cost basis (default $40.00, saved only in this browser) shows gain/loss vs basis, and a small IBIT vs BTC line compares IBIT's change vs previous close with BTC's change vs the Coinbase price 24 hours earlier.
