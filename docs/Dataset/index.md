# Dataset Directory - Index

## Overview
This directory contains processed CSV files with historical stock market data for 5 major US indices, each with 82 diverse features spanning technical indicators, macro-economic variables, commodities, and forex rates.

## Files in This Directory

### Processed CSV Data Files
1. [Processed_DJI.csv](Processed_DJI.csv_docs.md) - Dow Jones Industrial Average (~1.4 MB)
2. [Processed_NASDAQ.csv](Processed_NASDAQ.csv_docs.md) - NASDAQ Composite (~1.4 MB)
3. [Processed_NYSE.csv](Processed_NYSE.csv_docs.md) - NYSE Composite (~1.4 MB)
4. [Processed_RUSSELL.csv](Processed_RUSSELL.csv_docs.md) - Russell 2000 (~1.4 MB)
5. [Processed_SP.csv](Processed_SP.csv_docs.md) - S&P 500 (~1.4 MB)

## Dataset Statistics

- **Total Size**: ~7.3 MB (5 files)
- **Time Range**: 2009-2020 (approx. 7,300 trading days)
- **Features per File**: 82 + Date + Name columns
- **Total Data Points**: ~7,300 rows × 84 columns × 5 files = ~3 million data points

## Common Structure

All files share identical schema:
- **Date**: Trading date (YYYY-MM-DD)
- **Close**: Index closing price
- **Volume**: Trading volume (often null for indices)
- **Name**: Index identifier (DJI, NASDAQ, NYSE, RUT, S&P)
- **82 Features**: Technical indicators, macro data, commodities, forex, other indices

## Feature Categories

1. **Technical Indicators** (10): mom, ROC, EMA at various windows
2. **Interest Rates** (10): Treasury bills and bonds
3. **Commodities** (13): Oil, gold, copper, wheat, silver, gas
4. **Foreign Exchange** (13): Major currency pairs vs USD
5. **Stock Indices** (18): US and international markets
6. **Major Stocks** (8): AAPL, AMZN, GE, JNJ, JPM, MSFT, WFC, XOM
7. **Corporate Bonds** (5): AAA/BAA yields, treasury bills
8. **Futures** (varied): Index and commodity futures

## Quick Navigation
- [Back to Root](../root/index.md)
- [Documentation Home](../index.md)
- [Global Keywords](../keywords.md)

## Usage

These files are loaded by:
- [2D_CNNpred.py](../root/2D_CNNpred.py_docs.md)
- [3D_CNNpred.py](../root/3D_CNNpred.py_docs.md)

See [Dataset Documentation](doc.md) for details on preprocessing and usage.
