# Processed_NASDAQ.csv - Documentation

## File Metadata
- **File Path**: `/Dataset/Processed_NASDAQ.csv`
- **File Size**: 1,465,716 bytes (~1.4 MB)
- **Rows**: ~7,300+ data rows
- **Columns**: 82 features + Date + Name
- **Type**: Time-Series Financial Dataset
- **Purpose**: NASDAQ Composite index data with technical and macro-economic features

## Overview

NASDAQ Composite index dataset with identical structure to Processed_DJI.csv. Contains daily trading data from ~2009-2020 with 82 diverse features.

**Key Difference from DJI**: 
- **Name** column value: "NASDAQ" instead of "DJI"
- **Close** prices reflect NASDAQ Composite values (~2,000-10,000 range)
- **Target prediction**: NASDAQ price movements instead of DJI

## Schema

Identical 82-feature schema as DJI dataset. See [Processed_DJI.csv_docs.md](Processed_DJI.csv_docs.md#column-schema) for complete column documentation.

**Feature Categories:**
1. Price/Volume data (2 columns)
2. Technical indicators (10 columns)
3. Interest rates/Treasury (10 columns)
4. Commodities (13 columns)
5. Foreign exchange (13 columns)
6. Stock indices (18 columns)
7. Major US stocks (8 columns)
8. Corporate bonds (5 columns)
9. Futures (various)

## Usage

### In 2D CNN Approach
Treated independently - model trained specifically for NASDAQ prediction.

### In 3D CNN Approach
Stacked with other indices. When `predict_index='NASDAQ'`, this dataset's targets are used while all 5 indices' features contribute to prediction.

```python
# From 3D_CNNpred.py
predict_index = 'NASDAQ'  # Use NASDAQ as prediction target
```

## Related Files
- [Processed_DJI.csv_docs.md](Processed_DJI.csv_docs.md) - Complete schema reference
- [Processed_NYSE.csv_docs.md](Processed_NYSE.csv_docs.md)
- [Processed_RUSSELL.csv_docs.md](Processed_RUSSELL.csv_docs.md)
- [Processed_SP.csv_docs.md](Processed_SP.csv_docs.md)
- [../root/3D_CNNpred.py_docs.md](../root/3D_CNNpred.py_docs.md)

## NASDAQ-Specific Notes

- **Tech-Heavy**: NASDAQ is technology-focused, may correlate strongly with AAPL, AMZN, MSFT features
- **Volatility**: Generally more volatile than DJI/S&P
- **Growth Stocks**: Reflects growth/tech sector trends

## Keywords
NASDAQ, tech stocks, composite index, IXIC, technology sector, growth stocks, time series, stock prediction
