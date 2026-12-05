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
on 1-hour, 4-hour, and daily Coinbase BTC-USD candles (closed candles only),
including the most recent cross and a linked price + EMA chart.

A High/Low panel lets you pick a period (all-time through 1 minute) and shows the high, the low, the range, and where the current price sits, with times in Pacific Time. Long-range daily candles are cached in this browser for about an hour.

Display only — this page never places orders, never asks you to sign in, and
never connects to an exchange account.
