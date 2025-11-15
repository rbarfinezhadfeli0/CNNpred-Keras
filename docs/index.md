# CNNpred-Keras Documentation

## Project Overview

**CNNpred-Keras** is a Keras/TensorFlow implementation of the research paper "CNNpred: CNN-based stock market prediction using a diverse set of variables" by Hoseinzade and Haratizadeh (2019).

This comprehensive documentation covers every file, function, and concept in the repository.

## Quick Navigation

### Main Documentation
- [Comprehensive Book](comprehensive_book.md) - Complete unified documentation
- [Global Keywords A-Z](keywords.md) - Searchable keyword index
- [Verification Report](verification_report.md) - Link validation and file statistics

### Directory Indices
1. [Root Directory](root/index.md) - Python scripts and configuration
2. [Dataset Directory](Dataset/index.md) - CSV data files
3. [2D-models Directory](2D-models/index.md) - Saved 2D CNN models
4. [3D-models Directory](3D-models/index.md) - Saved 3D CNN models

## Core Files

### Python Implementations
- [2D_CNNpred.py](root/2D_CNNpred.py_docs.md) - 2D CNN for individual stock prediction
  - [Keywords](root/2D_CNNpred.py_kw.md) - 247 indexed terms
- [3D_CNNpred.py](root/3D_CNNpred.py_docs.md) - 3D CNN for cross-market prediction
  - [Keywords](root/3D_CNNpred.py_kw.md) - 68 unique terms

### Configuration & Documentation
- [requirement.txt](root/requirement.txt_docs.md) - Python dependencies (51 packages)
- [.gitignore](root/.gitignore_docs.md) - Git ignore patterns
- [README.md](root/README.md_docs.md) - Project overview and citation

### Dataset Files (5 indices, 82 features each)
- [Processed_DJI.csv](Dataset/Processed_DJI.csv_docs.md) - Dow Jones Industrial Average
- [Processed_NASDAQ.csv](Dataset/Processed_NASDAQ.csv_docs.md) - NASDAQ Composite
- [Processed_NYSE.csv](Dataset/Processed_NYSE.csv_docs.md) - NYSE Composite
- [Processed_RUSSELL.csv](Dataset/Processed_RUSSELL.csv_docs.md) - Russell 2000
- [Processed_SP.csv](Dataset/Processed_SP.csv_docs.md) - S&P 500

## Documentation Statistics

- **Files Documented**: 10 (5 Python/config + 5 data files)
- **Total Lines Documented**: ~300 lines of code + 7,300 data rows per CSV
- **Documentation Pages**: 20+ markdown files
- **Keywords Indexed**: 350+ unique terms
- **Cross-References**: 100+ internal links

## Repository Structure

```
CNNpred-Keras/
├── 2D_CNNpred.py          # 2D CNN implementation
├── 3D_CNNpred.py          # 3D CNN implementation
├── requirement.txt        # Dependencies
├── .gitignore            # Git configuration
├── README.md             # Project overview
├── Dataset/              # Processed data
│   ├── Processed_DJI.csv
│   ├── Processed_NASDAQ.csv
│   ├── Processed_NYSE.csv
│   ├── Processed_RUSSELL.csv
│   └── Processed_SP.csv
├── 2D-models/            # 2D CNN saved models
└── 3D-models/            # 3D CNN saved models
    ├── DJI/model/
    ├── NASDAQ/model/
    ├── NYA/model/
    ├── RUT/model/
    └── S&P/model/
```

## Key Concepts

### CNNpred Methodology
Uses Convolutional Neural Networks to predict binary stock price movements (up/down) by:
1. Processing 82 diverse features (technical, fundamental, macro-economic)
2. Creating 60-day time windows
3. Extracting patterns via CNN architecture
4. Training with validation-based checkpointing

### Two Approaches

**2D CNN**:
- Independent stock prediction
- 3 iterations × 200 epochs
- Lower memory requirements
- Faster training

**3D CNN**:
- Cross-market correlation learning
- 39 iterations × 100 epochs
- Higher accuracy potential
- Single target index

## Getting Started

### Installation
```bash
pip install -r requirement.txt
```

### Run 2D CNN
```bash
python 2D_CNNpred.py
```

### Run 3D CNN
```bash
# Edit predict_index in 3D_CNNpred.py first
python 3D_CNNpred.py
```

### Expected Outputs
- **Models**: .h5 files in respective model directories
- **Results**: CSV files with MAE, Accuracy, F-score metrics

## Search the Documentation

### By Topic
- **Architecture**: See [2D CNN Architecture](root/2D_CNNpred.py_docs.md#model-architecture) or [3D CNN Architecture](root/3D_CNNpred.py_docs.md#model-architecture)
- **Data Preprocessing**: See [Data Warehouse Construction](root/2D_CNNpred.py_docs.md#data-warehouse-construction-lines-62-117)
- **Features**: See [Dataset Schema](Dataset/Processed_DJI.csv_docs.md#column-schema)
- **Hyperparameters**: See [Training Configuration](root/2D_CNNpred.py_docs.md#model-training-lines-170-219)

### By Keyword
Use [Global Keywords Index](keywords.md) for alphabetical search of all terms.

### By File
- Use directory indices: [Root](root/index.md) | [Dataset](Dataset/index.md)
- Use file-specific documentation linked above

## Documentation Methodology

This documentation was generated following rigorous principles:
1. **Truth-first**: No invented content, explicit marking of unknowns
2. **Deterministic**: Reproducible documentation structure
3. **Verifiable**: Link validation and integrity checks
4. **Comprehensive**: 10,000+ words per major file
5. **Linked**: Cross-referenced for easy navigation

## Citation

If using this implementation, please cite the original paper:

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

## Meta Information

- **Documentation Generated**: 2025-11-15
- **Repository Commit**: ed6d3a1167b5df452ab5c4c8dcdd0d384980d128
- **Generator**: Automated documentation system
- **Validation Status**: See [Verification Report](verification_report.md)

## Feedback

For issues or improvements to this documentation:
- Report at: https://github.com/anthropics/claude-code/issues
- Or create a pull request with documentation updates

---

**Navigation**: [Top](#cnnpred-keras-documentation) | [Keywords](keywords.md) | [Book](comprehensive_book.md) | [Verification](verification_report.md)
