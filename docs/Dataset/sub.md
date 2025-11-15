# Dataset Directory - Keywords Summary

## Indices
- **DJI**: Dow Jones Industrial Average (see [Processed_DJI.csv_docs.md](Processed_DJI.csv_docs.md))
- **NASDAQ**: NASDAQ Composite index (see [Processed_NASDAQ.csv_docs.md](Processed_NASDAQ.csv_docs.md))
- **NYSE**: New York Stock Exchange Composite (see [Processed_NYSE.csv_docs.md](Processed_NYSE.csv_docs.md))
- **Russell / RUT**: Russell 2000 small-cap index (see [Processed_RUSSELL.csv_docs.md](Processed_RUSSELL.csv_docs.md))
- **S&P / S&P 500**: Standard & Poor's 500 (see [Processed_SP.csv_docs.md](Processed_SP.csv_docs.md))

## Feature Categories
- **Close**: Closing price of index
- **Volume**: Trading volume
- **mom / momentum**: Momentum technical indicators
- **ROC**: Rate of Change indicators (5, 10, 15, 20 day)
- **EMA**: Exponential Moving Averages (10, 20, 50, 200 day)

## Macro-Economic
- **DTB**: Treasury bill rates (4-week, 3-month, 6-month)
- **DGS**: Treasury constant maturity rates (5-year, 10-year)
- **DAAA / DBAA**: Corporate bond yields (AAA/BAA rated)

## Commodities
- **Oil**: Crude oil prices (WTI)
- **Gold**: Gold spot and futures prices
- **Brent**: Brent crude oil
- **copper-F**: Copper futures
- **wheat-F**: Wheat futures
- **silver-F / XAG**: Silver prices
- **GAS-F**: Natural gas futures

## Foreign Exchange
- **GBP, JPY, CAD, CNY**: Major forex pairs vs USD
- **EUR, AUD, NZD, CHF**: Additional forex rates
- **Dollar index**: US Dollar strength measure

## Stock Tickers
- **AAPL**: Apple Inc.
- **AMZN**: Amazon.com Inc.
- **MSFT**: Microsoft Corp.
- **GE, JNJ, JPM, WFC, XOM**: Other major stocks

## Other Indices
- **FCHI**: CAC 40 (France)
- **FTSE**: FTSE 100 (UK)
- **GDAXI**: DAX (Germany)
- **HSI**: Hang Seng (Hong Kong)
- **SSEC**: Shanghai Composite (China)
- **GSPC**: S&P 500 index value
- **IXIC**: NASDAQ Composite value

## Data Concepts
- **time series**: Sequential data indexed by date
- **technical indicators**: Computed metrics from price/volume
- **features**: Input variables for prediction (82 total)
- **preprocessed / processed**: Feature engineering already applied
- **CSV**: Comma-separated values file format
- **Date**: Trading date index
- **Name**: Index identifier column

## Cross-References
- [Global Keywords Index](../keywords.md)
- [Root Directory Keywords](../root/sub.md)
