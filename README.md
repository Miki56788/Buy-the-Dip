# Buy the Dip? Predicting Which S&P 500 Stocks Recover After a Price Drop

**Course:** Data Mining — Final Project
**Team:** Amina Akhmetova, Timur Fedorov, Madiyar Bolatbek
**Project type:** classification

## Problem
When a stock falls 10 % or more below its 3-month high ("a dip"), will it rise by at least 5 % within the next
20 trading days? We check whether a model can choose dips that recover more often than simply buying every dip.

**Main result (test year 2025):** dips recommended by the model recovered in **39.4 %** of cases vs **34.2 %** for all dips
(average 20-day return +2.9 % vs +1.9 %); final model — logistic regression, test ROC-AUC 0.615.

## Dataset (collected by the team from open sources)
| Source | Data | Link |
|---|---|---|
| Wikipedia | list of S&P 500 companies and sectors | https://en.wikipedia.org/wiki/List_of_S%26P_500_companies |
| Yahoo Finance (`yfinance`) | daily prices 2020–2025 + S&P 500 index | https://finance.yahoo.com |
| FRED | VIX, 10-year Treasury yield | https://fred.stlouisfed.org |

**Published dataset:** https://www.kaggle.com/datasets/miki67/s-and-p-500-daily-prices-2020-2025
196,243 dip records from 483 companies, 15 features, binary target `recovered`.

## Setup
```bash
pip install -r requirements.txt
jupyter notebook
```
Python 3.9+. Internet access is needed for notebook 01 (it downloads the data).

## Run order
Run the notebooks from the `notebooks/` folder, top to bottom, in this order:

| # | Notebook | What it does | Saves to `data/` | Time |
|---|---|---|---|---|
| 1 | `01_data_collection.ipynb` | problem definition, download from Wikipedia / Yahoo / FRED, cleaning | `raw_*.csv`, `prices_clean.csv`, `sp500_index_clean.csv` | 5–10 min |
| 2 | `02_eda_features.ipynb` | building the dip records, preprocessing, EDA, statistical tests, feature engineering, PCA | `dips_model.csv`, `features.json` | 2–3 min |
| 3 | `03_modeling.ipynb` | baseline, 4 models, tuning, test evaluation, feature importance, errors, conclusions | — | 3–5 min |

## File structure
```
├── README.md               # this file
├── CONTRIBUTIONS.md        # who did what
├── requirements.txt        # Python libraries
├── notebooks/
│   ├── 01_data_collection.ipynb
│   ├── 02_eda_features.ipynb
│   └── 03_modeling.ipynb
├── data/                   # created by notebook 01 (raw files are also on Kaggle)
├── report/
│   └── Buy_the_Dip_Report.docx
└── slides/
    ├── Buy_the_Dip_Presentation.pptx
    └── Presentation_Speech.docx
```

## Team contribution
See [CONTRIBUTIONS.md](CONTRIBUTIONS.md).
