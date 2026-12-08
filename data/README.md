# Data

The data files are not stored in this repository (the price file is too large for GitHub).

- **Download:** https://www.kaggle.com/datasets/miki67/s-and-p-500-daily-prices-2020-2025
- **Or create them:** run `notebooks/01_data_collection.ipynb` — it downloads everything into this folder.

| File | Content | Source |
|---|---|---|
| `raw_companies.csv` | S&P 500 tickers, company names, GICS sectors | Wikipedia |
| `raw_prices.csv` | daily Open / High / Low / Close / Volume 2020–2025, adjusted for splits and dividends | Yahoo Finance |
| `raw_sp500_index.csv` | daily S&P 500 index (^GSPC) | Yahoo Finance |
| `raw_macro.csv` | VIX and 10-year Treasury yield | FRED |
