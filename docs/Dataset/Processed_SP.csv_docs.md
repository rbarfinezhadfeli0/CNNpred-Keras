# Processed_SP.csv - Documentation

## File Metadata
- **File Path**: `/Dataset/Processed_SP.csv`
- **File Size**: 1,460,021 bytes (~1.4 MB)
- **Rows**: ~7,300+ data rows
- **Columns**: 82 features + Date + Name
- **Type**: Time-Series Financial Dataset
- **Purpose**: S&P 500 index data with comprehensive features

## Overview

S&P 500 index dataset representing 500 large-cap US companies. Identical schema to other processed datasets.

**Key Characteristics:**
- **Name** column: "S&P"
- **Close** prices: S&P 500 index values (~1,000-3,500 during 2009-2020)
- **Benchmark**: Most widely followed US stock market index

## Schema

See [Processed_DJI.csv_docs.md](Processed_DJI.csv_docs.md#column-schema).

## Related Files
- [Processed_DJI.csv_docs.md](Processed_DJI.csv_docs.md)
- [Processed_NASDAQ.csv_docs.md](Processed_NASDAQ.csv_docs.md)
- [Processed_NYSE.csv_docs.md](Processed_NYSE.csv_docs.md)
- [Processed_RUSSELL.csv_docs.md](Processed_RUSSELL.csv_docs.md)

## S&P 500-Specific Notes

- **Market Benchmark**: Represents ~80% of US equity market cap
- **Diversified**: Balanced across sectors
- **High Correlation**: Strong correlation with DJI and NYSE
- **Institutional Focus**: Primary benchmark for professional investors
- **GSPC Feature**: Dataset includes S&P as a feature, creating self-reference when predicting S&P

## Usage Note

When predicting S&P using 3D CNN approach, the **GSPC** column (S&P index as a feature) creates a data leakage risk. The model can use concurrent S&P values to predict S&P targets, which may inflate accuracy.

**Mitigation**: Lag the GSPC feature or remove it when predicting S&P.

## Keywords
S&P 500, GSPC, large-cap stocks, market benchmark, diversified index, institutional investing
