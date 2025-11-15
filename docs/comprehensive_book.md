# CNNpred-Keras: Comprehensive Documentation Book

## Table of Contents

1. [Introduction](#1-introduction)
2. [Project Overview](#2-project-overview)
3. [Repository Structure](#3-repository-structure)
4. [Core Implementation: 2D CNN](#4-core-implementation-2d-cnn)
5. [Core Implementation: 3D CNN](#5-core-implementation-3d-cnn)
6. [Dataset Documentation](#6-dataset-documentation)
7. [Configuration and Dependencies](#7-configuration-and-dependencies)
8. [Model Architectures](#8-model-architectures)
9. [Usage Guide](#9-usage-guide)
10. [Performance and Optimization](#10-performance-and-optimization)
11. [Troubleshooting](#11-troubleshooting)
12. [Future Improvements](#12-future-improvements)

---

## 1. Introduction

### 1.1 About CNNpred

CNNpred (Convolutional Neural Network Prediction) is a research methodology for stock market prediction using deep learning. Published in Expert Systems with Applications (2019) by Hoseinzade and Haratizadeh, the approach demonstrates that:

1. **Diverse features improve accuracy**: Using 82 heterogeneous variables (technical, fundamental, macro-economic) outperforms using only price/volume data
2. **CNNs extract temporal patterns**: Convolutional layers can learn hierarchical time-series patterns
3. **Cross-market information helps**: Learning from multiple correlated markets improves single-market prediction

### 1.2 This Implementation

This repository provides a Keras/TensorFlow 2.x implementation of both approaches described in the paper:
- **2D CNN**: Independent prediction for each index
- **3D CNN**: Multi-stock prediction leveraging cross-correlation

### 1.3 Academic Citation

```bibtex
@article{hoseinzade2019cnnpred,
  title={CNNpred: CNN-based stock market prediction using a diverse set of variables},
  author={Hoseinzade, Ehsan and Haratizadeh, Saman},
  journal={Expert Systems with Applications},
  volume={129},
  pages={273--285},
  year={2019},
  publisher={Elsevier}
}
```

**Paper DOI**: https://www.sciencedirect.com/science/article/abs/pii/S0957417419301915

---

## 2. Project Overview

### 2.1 Problem Statement

**Task**: Predict whether a stock index will increase or decrease tomorrow (binary classification)

**Input**: 60-day historical windows with 82 features per day

**Output**: Probability of price increase (sigmoid output)

**Evaluation**: MAE, Accuracy, F1-score

### 2.2 Approach Comparison

| Aspect | 2D CNN | 3D CNN |
|--------|--------|--------|
| **Architecture** | 3-layer 2D CNN | 2D CNN with cross-stock convolutions |
| **Data Structure** | (samples, time, features, 1) | (samples, stocks, time, features) |
| **Training Iterations** | 3 × 200 epochs | 39 × 100 epochs |
| **Memory** | Low (~500 MB) | High (~2 GB) |
| **Training Time** | 1-2 hours | 4-6 hours |
| **Predictions** | All 5 indices | Single target index |
| **Advantage** | Fast, independent | Cross-market learning |
| **Use Case** | Resource-limited | Accuracy-focused |

### 2.3 Key Features

- **Binary Classification**: Simplifies prediction to up/down
- **Multiple Iterations**: Averages results across different initializations for robustness
- **Model Checkpointing**: Saves best models based on validation F1-score
- **Diverse Features**: 82 variables spanning multiple domains

---

## 3. Repository Structure

### 3.1 File Organization

```
CNNpred-Keras/
├── 2D_CNNpred.py          # 11 KB - 2D CNN implementation
├── 3D_CNNpred.py          # 8.4 KB - 3D CNN implementation
├── requirement.txt        # 901 bytes - Python dependencies
├── .gitignore            # 1.9 KB - Git ignore patterns
├── README.md             # 578 bytes - Project overview
├── Dataset/              # 7.3 MB total
│   ├── Processed_DJI.csv       # 1.46 MB
│   ├── Processed_NASDAQ.csv    # 1.47 MB
│   ├── Processed_NYSE.csv      # 1.46 MB
│   ├── Processed_RUSSELL.csv   # 1.46 MB
│   └── Processed_SP.csv        # 1.46 MB
├── 2D-models/            # Output directory for 2D CNN
│   └── *.h5              # Saved models (generated)
└── 3D-models/            # Output directory for 3D CNN
    ├── DJI/model/
    ├── NASDAQ/model/
    ├── NYA/model/
    ├── RUT/model/
    └── S&P/model/
```

### 3.2 Documentation Structure

All documentation lives in `/docs/`:
- **Per-file docs**: `{filename}_docs.md`
- **Per-file keywords**: `{filename}_kw.md`
- **Folder indices**: `index.md`, `doc.md`, `sub.md`
- **Global docs**: `index.md`, `keywords.md`, `comprehensive_book.md`

---

## 4. Core Implementation: 2D CNN

### 4.1 Overview

**File**: `2D_CNNpred.py` (300 lines)

**Purpose**: Train separate 2D CNN models for each stock index

**Key Functions**:
1. `load_data()` - Load CSV files
2. `costruct_data_warehouse()` - Preprocess all stocks
3. `cnn_data_sequence()` - Create 60-day windows
4. `train()` - Build and train model
5. `prediction()` - Evaluate on test set
6. `run_cnn_ann()` - Orchestrate training iterations

### 4.2 Data Processing Pipeline

```
CSV Files (5 files)
  ↓ load_data()
Raw DataFrames
  ↓ costruct_data_warehouse()
    • Remove first 200 rows (MA requirement)
    • Create binary targets: Close[t+1] / Close[t] >= 1.0
    • Split: Train (<2016-04-21) / Test (>=2016-04-21)
    • Normalize: Z-score scaling
    • Validation split: 75% train / 25% validation
  ↓
Data Warehouse (dict)
  ↓ cnn_data_sequence()
    • Create sliding windows (60 days)
    • Reshape for CNN: (samples, 60, 82, 1)
  ↓
Sequenced Data (arrays)
  ↓ train()
Trained Models (.h5)
  ↓ prediction()
Results (CSV)
```

### 4.3 Model Architecture

```python
Input: (60 days, 82 features, 1 channel)
  ↓
Conv2D(8 filters, kernel=(1, 82), ReLU)
  Purpose: Learn feature combinations
  Output: (60, 1, 8)
  ↓
Conv2D(8 filters, kernel=(3, 1), ReLU)
  Purpose: 3-day temporal patterns
  Output: (58, 1, 8)
  ↓
MaxPool2D(pool_size=(2, 1))
  Purpose: Temporal downsampling
  Output: (29, 1, 8)
  ↓
Conv2D(8 filters, kernel=(3, 1), ReLU)
  Purpose: Deeper temporal patterns
  Output: (27, 1, 8)
  ↓
MaxPool2D(pool_size=(2, 1))
  Output: (13, 1, 8)
  ↓
Flatten()
  Output: 104 neurons
  ↓
Dropout(0.1)
  Purpose: Regularization
  ↓
Dense(1, sigmoid)
  Output: Probability [0, 1]
```

**Total Parameters**: ~900 trainable parameters

### 4.4 Hyperparameters

- **Sequence Length**: 60 days
- **Epochs**: 200
- **Batch Size**: 128
- **Dropout**: 0.1 (10%)
- **Filters**: [8, 8, 8]
- **Optimizer**: Adam
- **Loss**: MAE (Mean Absolute Error)
- **Metrics**: Accuracy, F1-score
- **Iterations**: 3 (with different random seeds)

### 4.5 Training Process

For each iteration i=1,2,3:
1. Clear Keras session (prevent memory leaks)
2. Check if model exists: `2D-models/best-200-60-[8,8,8]-0.1-{i}.h5`
3. If not exists:
   - Build Sequential model
   - Compile with Adam optimizer
   - Fit for 200 epochs
   - Save best model based on val_f1
4. Load best model
5. Evaluate on test set
6. Store F1-score

After all iterations:
- Aggregate results into DataFrame
- Compute mean, max, std across iterations
- Save to `2D-models/new results.csv`

### 4.6 Output Format

**new results.csv**:
```csv
DJI,NASDAQ,NYSE,RUSSELL,S&P
0.52,0.54,0.51,0.53,0.52  # Iteration 1
0.53,0.55,0.52,0.54,0.53  # Iteration 2
0.51,0.53,0.50,0.52,0.51  # Iteration 3
0.52,0.54,0.51,0.53,0.52  # Mean
0.53,0.55,0.52,0.54,0.53  # Max
0.01,0.01,0.01,0.01,0.01  # Std
```

---

## 5. Core Implementation: 3D CNN

### 5.1 Overview

**File**: `3D_CNNpred.py` (232 lines)

**Purpose**: Train single model using all stocks simultaneously to predict one target index

**Key Differences from 2D**:
- Data stacked into 3D tensor: (stocks, time, features)
- Cross-stock convolutions in layer 2
- Single target prediction
- 39 iterations (more variance due to complexity)
- 100 epochs (fewer than 2D)

### 5.2 Data Processing Pipeline

```
CSV Files (5 files)
  ↓ load_data()
Raw DataFrames
  ↓ construct_data_warehouse()
    • Create binary targets (only for predict_index)
    • Concatenate all stocks vertically
    • Reshape to 3D: (5 stocks, time_steps, 82 features)
  ↓
Stacked Data (3D array)
  ↓ cnn_data_sequence()
    • Create sliding windows preserving stock dimension
    • Output: (samples, 5 stocks, 60 days, 82 features)
  ↓
Sequenced Data (4D array)
  ↓ CNN()
Trained Model (.h5)
  ↓
Results (CSV)
```

### 5.3 Model Architecture

```python
Input: (5 stocks, 60 days, 82 features)
  ↓
Conv2D(8 filters, kernel=(1, 1), ReLU)
  Purpose: Point-wise feature transformation
  Output: (5, 60, 82, 8)
  ↓
Conv2D(8 filters, kernel=(5, 3), ReLU)
  *** CRITICAL: Kernel height = 5 = number of stocks ***
  Purpose: Cross-stock + 3-day temporal convolution
  Output: (1, 58, 82, 8)
  ↓
MaxPool2D(pool_size=(1, 2))
  Purpose: Temporal downsampling only
  Output: (1, 29, 82, 8)
  ↓
Conv2D(8 filters, kernel=(1, 3), ReLU)
  Purpose: Further temporal patterns
  Output: (1, 27, 82, 8)
  ↓
MaxPool2D(pool_size=(1, 2))
  Output: (1, 13, 82, 8)
  ↓
Flatten()
  Output: 8,528 neurons
  ↓
Dropout(0.1)
  ↓
Dense(1, sigmoid)
  Output: Probability for predict_index
```

**Total Parameters**: ~68,000 trainable parameters (much larger than 2D)

### 5.4 Cross-Stock Learning Mechanism

The magic happens in layer 2:

```python
model.add(Conv2D(8, (number_of_stocks, 3), activation='relu'))
```

This kernel size `(5, 3)` means:
- **Height 5**: Convolve across all 5 stocks simultaneously
- **Width 3**: Capture 3-day temporal patterns

Effect:
- Each filter learns a pattern like "when DJI rises, NASDAQ lags by 1 day, S&P follows same day"
- Captures inter-market relationships
- Collapses stock dimension to 1 after this layer

---

## 6. Dataset Documentation

### 6.1 Overview

**5 CSV Files**, each ~1.4 MB:
- Processed_DJI.csv - Dow Jones Industrial Average
- Processed_NASDAQ.csv - NASDAQ Composite
- Processed_NYSE.csv - NYSE Composite
- Processed_RUSSELL.csv - Russell 2000
- Processed_SP.csv - S&P 500

**Common Schema**: 84 columns (Date, Close, Volume, 82 features, Name)

**Rows**: ~7,300 trading days (2009-2020)

### 6.2 Feature Categories (82 features)

1. **Technical Indicators** (10)
   - mom, mom1, mom2, mom3 - Momentum
   - ROC_5, ROC_10, ROC_15, ROC_20 - Rate of Change
   - EMA_10, EMA_20, EMA_50, EMA_200 - Moving Averages

2. **Interest Rates / Treasury** (10)
   - DTB4WK, DTB3, DTB6 - Treasury bills
   - DGS5, DGS10 - Treasury bonds
   - TE1, TE2, TE3, TE5, TE6 - Yields
   - DE1, DE2, DE4, DE5, DE6 - Debt instruments

3. **Commodities** (13)
   - Oil, WIT-oil, Brent - Crude oil
   - Gold, gold-F, XAU - Gold
   - silver-F, XAG - Silver
   - copper-F - Copper
   - wheat-F - Wheat
   - GAS-F - Natural gas

4. **Foreign Exchange** (13)
   - GBP, JPY, CAD, CNY - Major pairs
   - EUR, AUD, NZD, CHF - More pairs
   - Dollar index-F, Dollar index - USD strength

5. **Stock Indices** (18)
   - US: IXIC, GSPC, RUT, NYSE
   - International: FCHI, FTSE, GDAXI, HSI, SSEC
   - Futures: CAC-F, DAX-F, DJI-F, FTSE-F, etc.

6. **Major Stocks** (8)
   - AAPL, AMZN, GE, JNJ, JPM, MSFT, WFC, XOM

7. **Corporate Bonds** (5)
   - DAAA, DBAA - Bond yields
   - CTB3M, CTB6M, CTB1Y - Treasury bills

8. **Futures** (Various)
   - KOSPI-F, Nikkei-F - Asian futures

### 6.3 Data Preprocessing (Already Applied)

The "Processed" prefix indicates:
- ✅ Features calculated (ROC, EMA, etc.)
- ✅ Data aligned across different markets
- ✅ Cleaned (missing value handling)
- ❌ NOT normalized (done in Python scripts)

### 6.4 Usage Notes

**Train/Test Split**: Hard-coded at 2016-04-21
- Training: ~6 years (2010-2016)
- Testing: ~1-4 years (2016-2020)

**First 200 Rows Removed**: Due to 200-day EMA requirement

**Target Creation**:
```python
target = (Close[t+1] / Close[t]).astype(int)
# 1 if price increased, 0 if decreased
```

---

## 7. Configuration and Dependencies

### 7.1 requirement.txt

**51 packages** pinned to early 2020 versions:

**Core ML**:
- tensorflow==2.3.0
- Keras==2.2.4 (standalone)
- numpy==1.18.1
- pandas==1.0.1
- scikit-learn==0.22.1

**Visualization**:
- matplotlib==3.1.3
- tensorboard==2.3.0

**Other**:
- h5py==2.10.0 (model saving)
- pathlib2==2.3.5 (path operations)

### 7.2 Version Compatibility

**Python**: 3.6-3.8 (TensorFlow 2.3.0 requirement)

**GPU**: CUDA 10.1 + cuDNN 7.6

**OS**: Linux, macOS, Windows

### 7.3 .gitignore

Standard Python .gitignore with:
- ✅ __pycache__, *.pyc
- ✅ venv/, env/
- ✅ .idea (PyCharm)
- ⚠️ Unresolved merge conflict (lines 87-91)
- ❌ Doesn't ignore .h5 model files (should consider Git LFS)
- ❌ Doesn't ignore .DS_Store files

---

## 8. Model Architectures

### 8.1 Architecture Comparison

| Layer | 2D CNN | 3D CNN |
|-------|--------|--------|
| Input | (60, 82, 1) | (5, 60, 82) |
| Conv1 | 8×(1,82) | 8×(1,1) |
| Conv2 | 8×(3,1) | 8×(5,3) ← cross-stock |
| Pool1 | (2,1) | (1,2) |
| Conv3 | 8×(3,1) | 8×(1,3) |
| Pool2 | (2,1) | (1,2) |
| Flatten | 104 | 8,528 |
| Dense | 1 | 1 |

### 8.2 Parameter Count

**2D CNN**: ~900 parameters
- Conv1: 8×(1×82×1+1) = 664
- Conv2: 8×(3×1×8+1) = 200
- Conv3: 8×(3×1×8+1) = 200
- Dense: 104×1+1 = 105

**3D CNN**: ~68,000 parameters
- Conv1: 8×(1×1×1+1) = 16
- Conv2: 8×(5×3×8+1) = 968
- Conv3: 8×(1×3×8+1) = 200
- Flatten: 8,528
- Dense: 8,528×1+1 = 8,529

### 8.3 Receptive Field

**2D CNN**:
- After Conv1: 1 day × all features
- After Conv2: 3 days × all features
- After Pool1: 6 days
- After Conv3: 12 days
- After Pool2: 24 days
- Effective receptive field: ~24 days of the 60-day input

**3D CNN**:
- After Conv1: 1 day × all stocks
- After Conv2: 3 days × all stocks (combined)
- After Pool1: 6 days
- After Conv3: 12 days
- After Pool2: 24 days
- Effective receptive field: ~24 days across all 5 stocks

---

## 9. Usage Guide

### 9.1 Installation

```bash
# Clone repository
git clone <repo-url>
cd CNNpred-Keras

# Create virtual environment
python -m venv cnnpred_env
source cnnpred_env/bin/activate  # Linux/Mac
# or
cnnpred_env\Scripts\activate     # Windows

# Install dependencies
pip install -r requirement.txt
```

### 9.2 Run 2D CNN

```bash
python 2D_CNNpred.py
```

**Expected Output**:
```
Loading train data ...
number of stocks =  5
sequencing ...
1
 fitting model to target
Epoch 1/200
...
2
loading model
...
3
...
```

**Output Files**:
- `2D-models/best-200-60-[8,8,8]-0.1-1.h5`
- `2D-models/best-200-60-[8,8,8]-0.1-2.h5`
- `2D-models/best-200-60-[8,8,8]-0.1-3.h5`
- `2D-models/new results.csv`

### 9.3 Run 3D CNN

**Step 1**: Edit `3D_CNNpred.py` line 213:
```python
predict_index = 'DJI'  # Options: DJI, NASDAQ, NYA, RUT, S&P
```

**Step 2**: Run:
```bash
python 3D_CNNpred.py
```

**Output Files**:
- `3D-models/DJI/model/*.h5` (39 models)
- `3D-models/DJI/new results.csv`

### 9.4 Interpreting Results

**new results.csv Structure**:
```
Rows 1-N:   Individual iteration results
Row N+1:    Mean across iterations
Row N+2:    Max across iterations
Row N+3:    Std across iterations
```

**Metrics**:
- **MAE**: Mean Absolute Error (lower is better, ~0.45 typical)
- **Accuracy**: Binary classification accuracy (~0.50-0.60)
- **F-score**: F1-score (~0.50-0.60)

**Baseline**: Random guessing = 50% accuracy

**Good Performance**: 55-60% accuracy sustained over multiple iterations

---

## 10. Performance and Optimization

### 10.1 Training Time

**2D CNN**:
- CPU: ~2 hours (3 iterations × 200 epochs)
- GPU: ~20-30 minutes

**3D CNN**:
- CPU: ~6 hours (39 iterations × 100 epochs)
- GPU: ~45-60 minutes

### 10.2 Memory Requirements

**2D CNN**:
- Peak RAM: ~2 GB
- GPU VRAM: ~500 MB

**3D CNN**:
- Peak RAM: ~4 GB
- GPU VRAM: ~2 GB

### 10.3 Optimization Strategies

1. **Use GPU**: Install tensorflow-gpu
2. **Reduce batch size**: If OOM errors occur
3. **Data generators**: For larger datasets
4. **Mixed precision**: For faster GPU training
5. **Early stopping**: Instead of fixed 200 epochs
6. **Reduce iterations**: Test with fewer runs first

### 10.4 Hyperparameter Tuning

**Key hyperparameters to tune**:
1. **seq_len**: Try 30, 60, 90, 120
2. **number_filter**: Try [4,4,4], [16,16,16], [8,16,32]
3. **dropout**: Try 0.0, 0.1, 0.2, 0.3
4. **epochs**: Try 50, 100, 200, 300
5. **learning_rate**: Adam default (0.001) or custom

**Grid search approach**:
```python
for seq in [30, 60, 90]:
    for filters in [[8,8,8], [16,16,16]]:
        for dropout in [0.1, 0.2]:
            # Train model
            # Evaluate
            # Log results
```

---

## 11. Troubleshooting

### 11.1 Common Errors

**Error**: `ImportError: No module named 'pathlib2'`
**Solution**: `pip install pathlib2`

**Error**: `CUDA_ERROR_OUT_OF_MEMORY`
**Solution**: Reduce batch_size to 64 or 32

**Error**: `ValueError: could not broadcast input array`
**Solution**: Check CSV files have same date ranges

**Error**: Accuracy stuck at ~50%
**Solution**:
- Verify target creation logic
- Check for data leakage
- Increase model complexity
- Try longer training (more epochs)

### 11.2 Debugging Tips

1. **Check data shapes**: Print tensor shapes at each step
2. **Visualize predictions**: Plot predicted vs actual
3. **Monitor training**: Use TensorBoard
4. **Validate data**: Check for NaN, inf values
5. **Test small**: Run 1 iteration with 10 epochs first

### 11.3 Performance Issues

**Problem**: Training too slow
**Solutions**:
- Use GPU
- Reduce iterations
- Reduce epochs
- Use smaller seq_len

**Problem**: Poor accuracy
**Solutions**:
- Check data quality
- Try feature selection
- Increase model capacity
- Use ensemble methods

---

## 12. Future Improvements

### 12.1 Architecture Enhancements

1. **LSTM/GRU layers**: Better temporal modeling
2. **Attention mechanisms**: Focus on important time steps
3. **Residual connections**: Deeper networks
4. **Multi-task learning**: Predict multiple indices simultaneously
5. **Transformer architecture**: State-of-the-art sequence modeling

### 12.2 Data Improvements

1. **Real-time data**: Live market feeds
2. **Sentiment analysis**: News, Twitter, Reddit
3. **Alternative data**: Satellite, credit cards, web traffic
4. **Higher frequency**: Intraday (hourly, minute-level)
5. **More indices**: International markets
6. **Data augmentation**: Noise injection, time warping

### 12.3 Training Improvements

1. **Hyperparameter optimization**: Optuna, Ray Tune
2. **Early stopping**: Prevent overfitting
3. **Learning rate scheduling**: Adaptive rates
4. **Batch normalization**: Faster convergence
5. **Regularization**: L1/L2, elastic net
6. **K-fold cross-validation**: Better evaluation

### 12.4 Production Readiness

1. **Model versioning**: MLflow, DVC
2. **API endpoint**: Flask/FastAPI for predictions
3. **Monitoring**: Track model drift
4. **A/B testing**: Compare model versions
5. **Backtesting**: Simulate trading strategies
6. **Risk management**: Position sizing, stop-loss

---

## Appendices

### A. Complete File List

1. `2D_CNNpred.py` - 300 lines
2. `3D_CNNpred.py` - 232 lines
3. `requirement.txt` - 51 packages
4. `.gitignore` - 135 lines
5. `README.md` - 15 lines
6. `Dataset/Processed_DJI.csv` - 7,300 rows × 84 cols
7. `Dataset/Processed_NASDAQ.csv` - 7,300 rows × 84 cols
8. `Dataset/Processed_NYSE.csv` - 7,300 rows × 84 cols
9. `Dataset/Processed_RUSSELL.csv` - 7,300 rows × 84 cols
10. `Dataset/Processed_SP.csv` - 7,300 rows × 84 cols

### B. Keywords Quick Reference

**Machine Learning**: CNN, 2D, 3D, deep learning, neural networks, convolutional, max pooling, dropout, sigmoid, Adam optimizer, validation, overfitting, regularization

**Data Science**: pandas, numpy, scikit-learn, preprocessing, normalization, scaling, train-test split, cross-validation, time series, sliding window

**Finance**: stock market, indices, DJI, NASDAQ, S&P, Russell, NYSE, technical indicators, momentum, ROC, EMA, commodities, forex, treasury, bonds

**Metrics**: accuracy, F1-score, precision, recall, MAE, confusion matrix, AUC-ROC

**Tools**: TensorFlow, Keras, Jupyter, TensorBoard, Git, virtual environment

### C. References

1. Hoseinzade & Haratizadeh (2019). CNNpred paper.
2. TensorFlow documentation: https://www.tensorflow.org/
3. Keras documentation: https://keras.io/
4. Scikit-learn: https://scikit-learn.org/

---

**End of Comprehensive Documentation**

For specific details, see individual file documentation in `/docs/` directory.
