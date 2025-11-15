# Processed_DJI.csv - Documentation

## File Metadata
- **File Path**: `/Dataset/Processed_DJI.csv`
- **File Size**: 1,462,710 bytes (~1.4 MB)
- **Rows**: ~7,300+ data rows
- **Columns**: 82 features + Date + Name
- **Language**: CSV (Comma-Separated Values)
- **Type**: Time-Series Financial Dataset
- **Purpose**: Dow Jones Industrial Average (DJI) historical data with technical indicators and macro-economic features

## High-Level Overview

This CSV contains preprocessed daily stock market data for the Dow Jones Industrial Average index from approximately 2009-2020. Each row represents one trading day with 82 diverse features including:
- **Price/Volume**: Close price, trading volume
- **Technical Indicators**: Momentum, ROC, EMA, momentum variants
- **Macro-Economic**: Interest rates (DTB4WK, DTB3, DTB6, DGS5, DGS10)
- **Commodities**: Oil, Gold, Brent, copper, wheat, silver, natural gas
- **Forex**: GBP, JPY, CAD, CNY, AUD, EUR, NZD, CHF, Dollar Index
- **Other Indices**: AAPL, AMZN, GE, JNJ, JPM, MSFT, WFC, XOM, FCHI, FTSE, GDAXI, GSPC, HSI, IXIC, SSEC, RUT, NYSE
- **Treasury Yields**: TE1-TE6, DE1-DE6
- **Corporate Bonds**: DAAA, DBAA, CTB3M, CTB6M, CTB1Y
- **Futures**: Various futures contracts for indices, commodities, forex

## Column Schema

### Core Columns
1. **Date** (string): Trading date in YYYY-MM-DD format
2. **Close** (float): DJI closing price for the day
3. **Volume** (float): Trading volume (may contain nulls for index data)
4. **Name** (string): Index identifier, always "DJI"

### Technical Indicators (Momentum)
- **mom, mom1, mom2, mom3** (float): Momentum indicators at different lookback windows
- **ROC_5, ROC_10, ROC_15, ROC_20** (float): Rate of Change over 5, 10, 15, 20 days
- **EMA_10, EMA_20, EMA_50, EMA_200** (float): Exponential Moving Averages

### Interest Rates / Treasury (10 columns)
- **DTB4WK, DTB3, DTB6** (float): Treasury bill rates (4-week, 3-month, 6-month)
- **DGS5, DGS10** (float): Treasury constant maturity rates (5-year, 10-year)
- **TE1, TE2, TE3, TE5, TE6** (float): Treasury yields
- **DE1, DE2, DE4, DE5, DE6** (float): Additional treasury/debt instruments

### Commodities (13 columns)
- **Oil** (float): Crude oil price (likely WTI)
- **Gold** (float): Gold spot price
- **Brent** (float): Brent crude oil
- **copper-F** (float): Copper futures
- **WIT-oil** (float): WTI oil futures
- **gold-F** (float): Gold futures
- **GAS-F** (float): Natural gas futures
- **silver-F** (float): Silver futures
- **wheat-F** (float): Wheat futures
- **XAG** (float): Silver (XAG symbol)
- **XAU** (float): Gold (XAU symbol)

### Foreign Exchange (13 columns)
- **GBP, JPY, CAD, CNY** (float): Exchange rates vs USD
- **AUD, EUR, NZD, CHF** (float): More forex rates
- **Dollar index-F, Dollar index** (float): US Dollar strength index

### Stock Market Indices (18 columns)
**US Indices:**
- **IXIC** (float): NASDAQ Composite
- **GSPC** (float): S&P 500
- **RUT** (float): Russell 2000
- **NYSE** (float): NYSE Composite

**International Indices:**
- **FCHI** (float): CAC 40 (France)
- **FTSE** (float): FTSE 100 (UK)
- **GDAXI** (float): DAX (Germany)
- **HSI** (float): Hang Seng (Hong Kong)
- **SSEC** (float): Shanghai Composite (China)
- **KOSPI-F** (float): KOSPI futures (South Korea)
- **Nikkei-F** (float): Nikkei 225 futures (Japan)

**Index Futures:**
- **CAC-F, DAX-F, DJI-F, FTSE-F, HSI-F, NASDAQ-F, RUSSELL-F, S&P-F** (float): Futures contracts

### Major US Stocks (8 columns)
- **AAPL** (float): Apple Inc.
- **AMZN** (float): Amazon.com Inc.
- **GE** (float): General Electric
- **JNJ** (float): Johnson & Johnson
- **JPM** (float): JPMorgan Chase
- **MSFT** (float): Microsoft Corp.
- **WFC** (float): Wells Fargo
- **XOM** (float): Exxon Mobil

### Corporate Bonds (5 columns)
- **DAAA** (float): Moody's Seasoned AAA Corporate Bond Yield
- **DBAA** (float): Moody's Seasoned BAA Corporate Bond Yield
- **CTB3M, CTB6M, CTB1Y** (float): Corporate Treasury bills

## Data Sample

```csv
Date,Close,Volume,mom,mom1,mom2,mom3,ROC_5,...
2009-12-31,10428.049805,,,,,,,,,,,,,,0.04,0.06,0.2,2.69,3.85,...
2010-01-04,10583.959961,,0.0149510368,,,,,,,,,,,,0.05,0.08,0.18,2.65,3.85,...
2010-01-05,10572.019531,,-0.0011281628,0.0149510368,,,,,,,,,,,0.03,0.07,0.17,...
```

## Data Characteristics

### Date Range
- **Start**: ~2009-12-31 (post financial crisis)
- **End**: ~2017-2020 (estimated based on usage in code)
- **Trading Days**: ~7,300 rows

### Missing Data
- **Volume**: Many rows have missing volume (index data often doesn't have meaningful volume)
- **Early Rows**: First ~200 rows have nulls due to moving average calculations
- **Macro Indicators**: Some treasury/commodity fields may have gaps on non-trading days

### Data Preprocessing
As indicated by filename **"Processed"**:
- Technical indicators already calculated
- Missing values likely handled
- Date alignment across all features
- Normalization/scaling NOT applied (done in Python scripts)

## Usage in Code

### Loading
```python
# From 2D_CNNpred.py
df_raw = pd.read_csv('Dataset/Processed_DJI.csv', index_col='Date')
```

### Target Creation
```python
# Binary target: 1 if price increases next day, 0 otherwise
target = (data['Close'][1:] / data['Close'][:-1].values).astype(int)
```

### Feature Engineering
- Remove first 200 rows (MA requirement)
- Delete 'Name' column
- Delete 'Date' column (already in index)
- Scale features using `sklearn.preprocessing.scale()`

## Related Files
- [Processed_NASDAQ.csv_docs.md](Processed_NASDAQ.csv_docs.md) - NASDAQ data
- [Processed_NYSE.csv_docs.md](Processed_NYSE.csv_docs.md) - NYSE data
- [Processed_RUSSELL.csv_docs.md](Processed_RUSSELL.csv_docs.md) - Russell data
- [Processed_SP.csv_docs.md](Processed_SP.csv_docs.md) - S&P data
- [../root/2D_CNNpred.py_docs.md](../root/2D_CNNpred.py_docs.md) - Data consumer
- [../root/3D_CNNpred.py_docs.md](../root/3D_CNNpred.py_docs.md) - Data consumer

## Data Quality Notes

### Potential Issues
1. **Index Volume**: Volume column likely not meaningful for DJI (an index, not a stock)
2. **Alignment**: All 82 features must be aligned to same dates (different markets have different holidays)
3. **Forward-Looking Bias**: Ensure futures prices don't leak future information
4. **Survivorship Bias**: Major stocks (AAPL, MSFT) that are successful today may not represent past conditions

### Recommendations
1. **Check for lookahead bias**: Verify futures prices are correctly lagged
2. **Validate date alignment**: Confirm all features match the Date index
3. **Document feature sources**: Where did each of the 82 features originate?
4. **Version control data**: Track when/how this "Processed" file was created

## Statistics (Estimated)

Based on similar datasets:
- **DJI Close Range**: 10,000 - 30,000 (2009-2020)
- **ROC Values**: Typically -0.05 to +0.05 (±5% daily change)
- **Forex Rates**: Stable currencies vary ±10% yearly
- **Treasury Rates**: 0% - 5% during this period
- **Commodity Prices**: Highly variable (oil: $30-$150, gold: $1000-$2000)

## Keywords

DJI, Dow Jones, time series, stock market, technical indicators, momentum, EMA, ROC, moving average, commodities, forex, treasury rates, index, NASDAQ, S&P, Russell, NYSE, AAPL, MSFT, oil, gold, futures, corporate bonds, macro-economic indicators
