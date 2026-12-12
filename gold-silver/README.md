# Gold and Silver Spot Prices (Daily OHLC, CROZAX)

Daily open, high, low and close of spot gold (XAU) and silver (XAG) in US dollars per troy ounce, recorded by CROZAX from live readings every few minutes. From 2026-11-18 to 2026-12-12, one row per Pakistan-time day, growing every day. Live: https://crozax.com/gold-rate-pakistan.

## Columns

| Column | Meaning |
|---|---|
| date | Day (YYYY-MM-DD, Pakistan time) |
| gold_open_usd_oz … gold_close_usd_oz | Gold spot open, high, low, close (USD per troy ounce) |
| silver_open_usd_oz … silver_close_usd_oz | Silver spot open, high, low, close (USD per troy ounce) |
| gold_silver_ratio | Gold close divided by silver close |

## Source and method

Spot prices from gold-api.com (commercial use permitted), read by the CROZAX server every few minutes; open, high, low and close are from those readings, so they can differ slightly from exchange settlement prices.

## License and citation

CC BY 4.0. Free to use, share and adapt, also commercially, with credit: **Source: CROZAX (crozax.com)**.
Education and information only, not financial advice.

Published by [CROZAX](https://crozax.com), part of the open data collection https://github.com/crozaxcom/crozax-open-data. Questions or corrections: support@crozax.com
