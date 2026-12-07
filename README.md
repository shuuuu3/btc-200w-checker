# BTC 200週線チェッカー

A single-file HTML checker that shows where the BTC price stands against its
200-week moving average.

On load it fetches BTCUSDT weekly klines from the Binance public API
(`data-api.binance.vision`), computes the 200-week moving average of the most
recent 200 weekly closes, and displays:

- 現在価格 — the latest weekly close
- 200週移動平均 — the 200-week moving average
- 乖離率 — the distance between the two, in percent
- 最悪目安 — the level 35.7% below the moving average, a worst-case reference
  taken from the 2022 cycle bottom (the 2022 low sat 35.7% under the 200-week line)

No libraries, no build step. Open `index.html` in a browser.

## Built with Grok

This file was generated with Grok (grok.com, account shuuuu3) on 2026-12-07 as
a work sample for the Grok for Builders application. The code was reviewed and
its arithmetic verified against the same API before publishing.
