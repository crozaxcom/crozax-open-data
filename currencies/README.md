# World Currency Exchange Rates vs US Dollar (Daily)

How many units of each currency one US dollar buys, every day, for 160 currencies (ISO 4217). From 2026-09-02 to 2026-12-10. The wide file has the 40 most used currencies as columns (easy in Excel or Google Sheets); the long file has every currency, one row per day and currency.

## Columns

| Column | Meaning |
|---|---|
| date | Day (YYYY-MM-DD) |
| EUR, GBP, JPY … | Units of that currency per 1 US dollar (wide file) |
| currency | ISO 4217 code (long file) |
| units_per_usd | Units of the currency per 1 US dollar (long file) |

## Source and method

Daily reference rates from the open fawazahmed0 currency-api (CC0, github.com/fawazahmed0/exchange-api), filtered to official ISO 4217 currencies and checked by CROZAX. These are mid-market reference rates, not bank buying or selling rates. Live converter: https://crozax.com/tools/currency-converter

## License and citation

CC BY 4.0. Free to use, share and adapt, also commercially, with credit: **Source: CROZAX (crozax.com)**.
Education and information only, not financial advice.

Published by [CROZAX](https://crozax.com), part of the open data collection https://github.com/crozaxcom/crozax-open-data. Questions or corrections: support@crozax.com
