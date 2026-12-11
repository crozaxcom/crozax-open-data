# Pakistan Gold and Dollar Rates (Daily, CROZAX)

Daily USD/PKR interbank rate and reference gold rates in Pakistan (24K and 22K per tola, 24K per 10 grams), published by [CROZAX](https://crozax.com).
Updated automatically every day. Live rates: [gold rate in Pakistan](https://crozax.com/gold-rate-pakistan), [dollar rate in Pakistan](https://crozax.com/dollar-rate-pakistan).

- Coverage: USD/PKR from 2024-11-01, gold from 2026-11-18, latest row 2026-12-11
- Files: `data/pakistan-gold-dollar-daily.csv` (one row per day) and `data/pakistan-gold-dollar-monthly.csv` (monthly average, high, low)
- Same data on the website: https://crozax.com/data/crozax-gold-dollar-daily.csv and https://crozax.com/gold-rate-history

## Columns (daily file)

| Column | Meaning |
|---|---|
| date | Day (YYYY-MM-DD) |
| usd_pkr_interbank | US dollar to Pakistani rupee, interbank reference rate |
| gold_usd_per_oz | International gold spot price, US dollars per troy ounce |
| gold_24k_pkr_per_tola | 24K gold, Pakistani rupees per tola (11.6638 g) |
| gold_22k_pkr_per_tola | 22K gold, rupees per tola (24K x 22/24) |
| gold_24k_pkr_per_10g | 24K gold, rupees per 10 grams |

## Method

Gold in rupees = gold spot (USD per ounce) x USD/PKR / 31.1035 grams, then x 11.6638 for one tola. This is a reference rate:
local sarafa (bazaar) rates can differ slightly. Gold spot is recorded daily by CROZAX from gold-api.com; USD/PKR comes from open
currency rates. Full method: https://crozax.com/data-sources

## License and citation

CC BY 4.0. Free to use, share and adapt, also commercially, with credit: **Source: CROZAX (crozax.com)**.
Education and information only, not financial advice.

Questions or corrections: support@crozax.com
