# requirement.txt - Documentation

## File Metadata
- **File Path**: `/requirement.txt`
- **File Size**: 901 bytes
- **Lines of Code**: 51
- **Language**: Plain Text (pip requirements format)
- **Type**: Dependency Specification
- **Purpose**: Python package dependencies for project

## Original Source

```
absl-py==0.9.0
astor==0.8.1
cachetools==4.0.0
certifi==2019.11.28
chardet==3.0.4
configparser==5.0.0
cycler==0.10.0
future==0.18.2
gast==0.3.3
google-auth==1.11.2
google-auth-oauthlib==0.4.1
google-pasta==0.1.8
grpcio==1.27.2
h5py==2.10.0
idna==2.9
joblib==0.14.1
Keras==2.2.4
Keras-Applications==1.0.8
Keras-Preprocessing==1.1.2
kiwisolver==1.1.0
Markdown==3.2.1
matplotlib==3.1.3
numpy==1.18.1
oauthlib==3.1.0
opt-einsum==3.1.0
pandas==1.0.1
pathlib2==2.3.5
pefile==2019.4.18
protobuf==3.11.3
pyasn1==0.4.8
pyasn1-modules==0.2.8
PyMySQL==0.9.3
pyparsing==2.4.6
python-dateutil==2.8.1
pytz==2019.3
PyYAML==5.3
requests==2.23.0
requests-oauthlib==1.3.0
rsa==4.0
scikit-learn==0.22.1
scipy==1.4.1
shutils==0.1.0
six==1.14.0
tensorboard==2.3.0
tensorflow==2.3.0
tensorflow-estimator==2.3.0
termcolor==1.1.0
urllib3==1.25.8
Werkzeug==1.0.0
wrapt==1.12.0
```

## High-Level Overview

This file specifies exact versions of all Python packages required to run the CNNpred implementation. Pinned versions ensure reproducibility and compatibility.

## Detailed Package Breakdown

### Core Deep Learning Framework

#### TensorFlow Ecosystem
- **tensorflow==2.3.0** - Main deep learning framework
- **tensorflow-estimator==2.3.0** - High-level TensorFlow API
- **tensorboard==2.3.0** - Visualization and logging tool
- **Keras==2.2.4** - High-level neural networks API (standalone, before TF integration)
- **Keras-Applications==1.0.8** - Pre-trained models for Keras
- **Keras-Preprocessing==1.1.2** - Data preprocessing utilities

**Note**: This uses standalone Keras 2.2.4 alongside TensorFlow 2.3.0. Modern practice would use `tensorflow.keras` directly.

#### TensorFlow Dependencies
- **absl-py==0.9.0** - Abseil Python library (TensorFlow dependency)
- **astor==0.8.1** - Python AST manipulation (TensorFlow graphs)
- **gast==0.3.3** - Generic AST for Python (TensorFlow AutoGraph)
- **google-pasta==0.1.8** - AST manipulation library
- **grpcio==1.27.2** - RPC framework (TensorFlow distributed)
- **h5py==2.10.0** - HDF5 file format support (model saving)
- **opt-einsum==3.1.0** - Einstein summation optimization
- **protobuf==3.11.3** - Protocol buffers (TensorFlow serialization)
- **termcolor==1.1.0** - Terminal color output
- **wrapt==1.12.0** - Decorator library

### Data Science Libraries

#### NumPy & Scientific Computing
- **numpy==1.18.1** - Numerical computing foundation
- **scipy==1.4.1** - Scientific computing algorithms
- **pandas==1.0.1** - Data manipulation and analysis
- **scikit-learn==0.22.1** - Machine learning utilities (preprocessing, metrics)

#### Visualization
- **matplotlib==3.1.3** - Plotting library
- **cycler==0.10.0** - Matplotlib color cycling
- **kiwisolver==1.1.0** - Layout constraint solver (matplotlib)
- **pyparsing==2.4.6** - Parser generator (matplotlib)

### Utility Libraries

#### File System & Path
- **pathlib2==2.3.5** - Object-oriented filesystem paths (Python 2/3 compatibility)

#### Date/Time
- **python-dateutil==2.8.1** - Date parsing and manipulation
- **pytz==2019.3** - Timezone definitions

#### Networking & HTTP
- **requests==2.23.0** - HTTP library
- **urllib3==1.25.8** - HTTP client
- **certifi==2019.11.28** - Root certificate bundle
- **chardet==3.0.4** - Character encoding detection
- **idna==2.9** - Internationalized domain names

#### Authentication
- **google-auth==1.11.2** - Google authentication library
- **google-auth-oauthlib==0.4.1** - OAuth 2.0 integration
- **oauthlib==3.1.0** - OAuth implementation
- **requests-oauthlib==1.3.0** - OAuth for requests library
- **cachetools==4.0.0** - Caching utilities
- **pyasn1==0.4.8** - ASN.1 types and codecs
- **pyasn1-modules==0.2.8** - ASN.1 protocol modules
- **rsa==4.0** - RSA cryptography

#### Configuration & Parsing
- **configparser==5.0.0** - Configuration file parser
- **PyYAML==5.3** - YAML parser

#### Data Persistence
- **joblib==0.14.1** - Lightweight pipelining and caching

#### Markdown & Documentation
- **Markdown==3.2.1** - Markdown parser (TensorBoard)
- **Werkzeug==1.0.0** - WSGI utilities (TensorBoard server)

#### Other
- **future==0.18.2** - Python 2/3 compatibility
- **six==1.14.0** - Python 2/3 compatibility utilities
- **PyMySQL==0.9.3** - MySQL database connector (unused in current code)
- **pefile==2019.4.18** - PE (Windows executable) file parser (unusual inclusion)
- **shutils==0.1.0** - Shell utilities (note: likely meant 'shutil' which is built-in)

## Installation

### Standard Installation
```bash
pip install -r requirement.txt
```

### Virtual Environment (Recommended)
```bash
# Create virtual environment
python -m venv cnnpred_env

# Activate
source cnnpred_env/bin/activate  # Linux/Mac
cnnpred_env\Scripts\activate     # Windows

# Install
pip install -r requirement.txt
```

### Conda Environment
```bash
conda create -n cnnpred python=3.7
conda activate cnnpred
pip install -r requirement.txt
```

## Compatibility Notes

### Python Version
These packages suggest **Python 3.6-3.8** compatibility:
- TensorFlow 2.3.0 supports Python 3.5-3.8
- Pandas 1.0.1 requires Python >= 3.6

### Operating System
- **Linux**: Full support
- **macOS**: Full support
- **Windows**: Support with caveats (pefile suggests Windows-specific code)

### Hardware
- **CPU**: All packages support CPU-only execution
- **GPU**: TensorFlow 2.3.0 supports CUDA 10.1 and cuDNN 7.6

## Version Analysis

### Age of Dependencies (as of 2025)
These packages are from **early 2020**:
- TensorFlow 2.3.0: Released June 2020 (current: 2.15+)
- Pandas 1.0.1: Released February 2020 (current: 2.2+)
- NumPy 1.18.1: Released January 2020 (current: 1.26+)
- Keras 2.2.4: Released 2018 (deprecated, use tensorflow.keras)

### Known Issues

1. **Deprecated Keras**: Standalone Keras is no longer maintained. Use `tensorflow.keras`
2. **Security Vulnerabilities**: Old versions may have known CVEs
3. **pandas.append()**: Deprecated in pandas 2.0 (used in code)
4. **Python 3.9+ Compatibility**: These versions may have issues with Python 3.9+

### Upgrade Recommendations

**Modern requirements.txt:**
```
tensorflow>=2.13.0
numpy>=1.24.0
pandas>=2.1.0
scikit-learn>=1.3.0
matplotlib>=3.7.0
h5py>=3.9.0
```

## Security Considerations

### Known Vulnerabilities (as of 2025)
- **TensorFlow 2.3.0**: Multiple CVEs patched in later versions
- **Pillow** (matplotlib dependency): Potential image processing vulnerabilities
- **PyYAML 5.3**: Unsafe YAML loading (CVE-2020-14343)
- **urllib3 1.25.8**: Various security fixes in later versions

### Recommendations
1. Audit packages with `pip-audit` or `safety`
2. Update to latest stable versions
3. Use Dependabot or Renovate for automated updates
4. Pin versions in production but test updates regularly

## Unused Dependencies

Based on code analysis, these packages appear **unused**:
- **PyMySQL** - No database connections in code
- **pefile** - No Windows executable parsing
- **shutils** - Likely typo, should be built-in 'shutil'

## Performance Impact

### Installation Size
Total download: ~500-800 MB
Installed size: ~2-3 GB (including TensorFlow)

### Disk Usage by Package
- TensorFlow: ~1.5 GB
- NumPy + SciPy: ~200 MB
- Pandas: ~150 MB
- Other packages: ~200 MB

## Related Files
- [2D_CNNpred.py_docs.md](2D_CNNpred.py_docs.md) - Uses these dependencies
- [3D_CNNpred.py_docs.md](3D_CNNpred.py_docs.md) - Uses these dependencies
- [README.md_docs.md](README.md_docs.md) - Project overview

## Testing Dependencies

To verify installation:
```bash
python -c "import tensorflow; print(tensorflow.__version__)"
python -c "import keras; print(keras.__version__)"
python -c "import pandas; print(pandas.__version__)"
python -c "import numpy; print(numpy.__version__)"
python -c "import sklearn; print(sklearn.__version__)"
```

Expected output:
```
2.3.0
2.2.4
1.0.1
1.18.1
0.22.1
```

## Additional Notes

### GPU Setup (Optional)
For GPU acceleration, additionally install:
```bash
# CUDA 10.1 and cuDNN 7.6 required for TensorFlow 2.3.0
# Download from NVIDIA developer portal
```

### Development Dependencies (Not Included)
For development, consider adding:
```
pytest>=6.0.0
black>=21.0
flake8>=3.9.0
jupyter>=1.0.0
```
