# README.md - Documentation

## File Metadata
- **File Path**: `/README.md`
- **File Size**: 578 bytes
- **Lines of Code**: 15
- **Language**: Markdown
- **Type**: Project Documentation
- **Purpose**: Project overview and citation information

## Original Source

```markdown
# CNNpred-Keras
Implementation of the paper "CNNpred: CNN-based stock market prediction using a diverse set of variables" using Keras and Tensorflow
https://www.sciencedirect.com/science/article/abs/pii/S0957417419301915

Please cite this paper using: <br/>
@article{hoseinzade2019cnnpred,<br/>
title={CNNpred: CNN-based stock market prediction using a diverse set of variables},<br/>
author={Hoseinzade, Ehsan and Haratizadeh, Saman},<br/>
journal={Expert Systems with Applications},<br/>
volume={129},<br/>
pages={273--285},<br/>
year={2019},<br/>
publisher={Elsevier}<br/>
}
```

## High-Level Overview

This README provides essential project information:
1. **Project Name**: CNNpred-Keras
2. **Description**: Keras/TensorFlow implementation of CNNpred research paper
3. **Paper Link**: ScienceDirect article URL
4. **Citation**: BibTeX format for academic referencing

## Detailed Content Analysis

### Project Title
**CNNpred-Keras** - Indicates this is a Keras implementation of the CNNpred methodology.

### Description
The implementation uses **Convolutional Neural Networks (CNN)** for stock market prediction incorporating diverse variables including:
- Technical indicators
- Commodities (oil, gold)
- Foreign exchange rates
- Other market indices

### Research Paper
- **Title**: "CNNpred: CNN-based stock market prediction using a diverse set of variables"
- **Authors**: Ehsan Hoseinzade, Saman Haratizadeh
- **Journal**: Expert Systems with Applications (Impact Factor: ~8.0)
- **Volume**: 129
- **Pages**: 273-285
- **Year**: 2019
- **Publisher**: Elsevier
- **DOI Link**: https://www.sciencedirect.com/science/article/abs/pii/S0957417419301915

### BibTeX Citation
Provided in standard format for LaTeX document references. Key identifier: `hoseinzade2019cnnpred`

## Usage

### Citing This Work
Copy the BibTeX entry into your `.bib` file:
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

Then reference in your paper:
```latex
\cite{hoseinzade2019cnnpred}
```

## Related Files
- [2D_CNNpred.py_docs.md](2D_CNNpred.py_docs.md) - 2D CNN implementation
- [3D_CNNpred.py_docs.md](3D_CNNpred.py_docs.md) - 3D CNN implementation
- [requirement.txt_docs.md](requirement.txt_docs.md) - Required dependencies

## Additional Notes

### Paper Abstract Summary
The original paper proposes a CNN-based approach for predicting stock market movements using:
1. **2D CNN**: Individual stock prediction
2. **3D CNN**: Multi-stock cross-correlation learning

The diverse variable set includes 82 features across technical, fundamental, and macro-economic domains.

### Implementation Notes
This repository implements both approaches described in the paper using modern Keras/TensorFlow 2.x API.

**Missing from README:**
- Installation instructions
- Usage examples
- Dataset description
- Results/performance metrics
- License information
- Contact/contribution guidelines

**Recommendation**: Expand README to include quick start guide and usage examples.
