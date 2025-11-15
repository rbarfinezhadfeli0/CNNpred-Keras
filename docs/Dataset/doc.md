# Dataset Directory - Documentation

## Purpose
This directory contains preprocessed time-series data for 5 major US stock market indices, ready for machine learning model training. The "Processed" prefix indicates features have been calculated and data has been cleaned.

## Dataset Composition

### Five Major Indices

1. **DJI (Dow Jones Industrial Average)**
   - 30 large-cap blue-chip companies
   - Price-weighted index
   - Most famous US market indicator

2. **NASDAQ Composite**
   - ~3,000 stocks, heavily tech-focused
   - Market-cap weighted
   - Highest volatility among the five

3. **NYSE Composite**
   - All stocks listed on NYSE (~2,800)
   - Broad market coverage
   - Established companies

4. **Russell 2000 (RUT)**
   - 2,000 small-cap stocks
   - Economic sensitivity indicator
   - Higher risk/reward profile

5. **S&P 500**
   - 500 large-cap companies
   - Market-cap weighted
   - Primary institutional benchmark (~80% of US market)

## Feature Engineering

### Feature Calculation Process
The "Processed" files indicate preprocessing has been applied:

1. **Technical Indicators Computed**:
   - Momentum (mom, mom1, mom2, mom3)
   - Rate of Change (ROC_5, ROC_10, ROC_15, ROC_20)
   - Exponential Moving Averages (EMA_10, EMA_20, EMA_50, EMA_200)

2. **Data Alignment**:
   - All 82 features aligned to same dates
   - Different markets (US, Europe, Asia) have different trading days
   - Missing values likely forward/backward filled

3. **Data Cleaning**:
   - Outliers handled
   - Missing values addressed
   - Date continuity ensured

### Why 82 Features?

The diverse feature set captures multiple market dimensions:
- **Technical**: Price patterns and momentum
- **Fundamental**: Interest rates, corporate bonds
- **Macro-Economic**: Commodities, forex, global indices
- **Sentiment**: Implied through futures and cross-market relationships

This diversity aligns with the CNNpred paper's finding that heterogeneous features improve prediction accuracy.

## Data Characteristics

### Temporal Coverage
- **Start Date**: ~2009-12-31 (post-financial crisis recovery)
- **End Date**: ~2017-2020 (varies by usage)
- **Training Cutoff**: 2016-04-21 (hard-coded in scripts)
- **Period**: Includes bull market recovery, normal volatility, pre-COVID

### Data Quality Considerations

**Strengths**:
- Long time period (7,300+ days ≈ 10+ years)
- Rich feature set (82 variables)
- Multiple market conditions captured
- Aligned across all indices

**Potential Issues**:
1. **Data Leakage Risk**: Futures prices must be properly lagged
2. **Survivorship Bias**: Stocks like AAPL, MSFT were successful; may not represent historical conditions
3. **Regime Change**: Post-2020 COVID market very different; models may not generalize
4. **Self-Reference**: When predicting S&P, the GSPC feature creates circular dependency
5. **Missing Documentation**: Unknown how features were calculated or sourced

## Usage in Code

### Loading (from 2D_CNNpred.py)
```python
TRAIN_ROOT_PATH = 'Dataset'
train_file_names = os.listdir('Dataset')  # Gets all CSV files

for stock_file_name in file_names:
    file_dir = os.path.join(ROOT_PATH, stock_file_name)
    df_raw = pd.read_csv(file_dir, index_col='Date')
```

### Preprocessing Pipeline
1. **Extract Target**:
```python
target = (data['Close'][predict_day:] / data['Close'][:-predict_day].values).astype(int)
# Creates binary: 1 if price increases, 0 if decreases
```

2. **Remove MA Dependency**:
```python
data = data[200:]  # First 200 days removed (200-day MA requirement)
```

3. **Clean and Normalize**:
```python
data = data.fillna(0)  # Fill missing values with 0
data = scale(data)     # Z-score normalization
```

4. **Train/Test Split**:
```python
train_data = data[data.index < '2016-04-21']
test_data = data[data.index >= '2016-04-21']
```

## Data Split Rationale

### Why 2016-04-21?
- Provides ~6 years of training data (2010-2016)
- Leaves ~1-4 years for testing (2016-2020)
- Avoids COVID-19 period (post-March 2020)
- Arbitrary but reasonable split point

### Alternative Strategies
1. **Rolling Window**: Retrain model periodically with latest data
2. **Walk-Forward**: Train on expanding window, test on next period
3. **K-Fold Time Series**: Multiple train/test splits respecting temporal order
4. **Regime-Based**: Split by market conditions (bull/bear markets)

## File Format Details

### CSV Structure
```csv
Date,Close,Volume,mom,mom1,mom2,...,Name
2009-12-31,10428.05,,,,,,,,DJI
2010-01-04,10583.96,,0.0149,,,,,DJI
...
```

### Data Types
- **Date**: String in YYYY-MM-DD format (becomes index)
- **Numeric Columns**: Float (Close, Volume, all 82 features)
- **Name**: String (categorical identifier)

### Size Analysis
Each file ~1.4 MB = 7,300 rows × 84 columns × ~2.5 bytes/value (CSV format)

Loaded into memory: ~7,300 × 84 × 8 bytes (float64) = ~4.8 MB per file × 5 files = ~24 MB total

## Data Provenance (Unknown)

**Missing Information**:
- Original data sources (Yahoo Finance? Bloomberg? Quandl?)
- Feature calculation methods (specific formulas used?)
- Preprocessing steps applied
- Data collection date
- License/usage rights

**Recommendation**: Document data provenance for reproducibility and compliance.

## Verification Steps

### Recommended Checks
1. **Date Continuity**: Verify no gaps (accounting for weekends/holidays)
```python
dates = pd.to_datetime(df.index)
date_diff = dates.diff()
assert date_diff.max() <= pd.Timedelta('4 days')  # Weekends + holiday
```

2. **Cross-File Alignment**: Ensure all 5 files have same date ranges
```python
dji_dates = set(df_dji.index)
nasdaq_dates = set(df_nasdaq.index)
assert dji_dates == nasdaq_dates
```

3. **Feature Completeness**: Check for excessive missing values
```python
null_pct = df.isnull().sum() / len(df)
assert null_pct.max() < 0.05  # Less than 5% missing
```

4. **Outlier Detection**: Identify extreme values
```python
z_scores = np.abs((df - df.mean()) / df.std())
outliers = (z_scores > 4).sum()  # Values >4 std devs
```

## Related Files
- [2D_CNNpred.py](../root/2D_CNNpred.py_docs.md) - Data consumer
- [3D_CNNpred.py](../root/3D_CNNpred.py_docs.md) - Data consumer
- [Processed_DJI.csv](Processed_DJI.csv_docs.md) - Complete schema reference

## Future Enhancements

1. **Real-Time Data**: Connect to live data feeds
2. **More Indices**: Add international markets (FTSE, DAX, Nikkei as targets)
3. **Sentiment Data**: Twitter sentiment, news sentiment
4. **Alternative Data**: Satellite imagery, credit card transactions
5. **Higher Frequency**: Intraday data (hourly, minute-level)
6. **Data Versioning**: Track dataset versions with DVC or similar
7. **Automated Updates**: Pipeline to refresh with latest data
