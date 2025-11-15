# 3D_CNNpred.py - Keywords Index

## A-C
Keywords shared with 2D version - see [2D_CNNpred.py_kw.md](2D_CNNpred.py_kw.md) for:
accuracy, Adam, array, backend, batch_size, callbacks, CNN, Conv2D, custom_objects, Dense, Dropout, epochs, f1, Flatten, keras, load_model, mae, MaxPool2D, model, numpy, optimizer, pandas, predict, Sequential, sigmoid, sklearn, tensorflow, etc.

## Cross-Market Keywords

### 3D_tensor
**Description**: Multi-dimensional array with shape (stocks, time, features) used to process all indices simultaneously.

**Links**: [Data structure](3D_CNNpred.py_docs.md#data-warehouse-construction-lines-56-118)

### channels_last
**Description**: Data format parameter for Conv2D specifying that channels dimension is last in input tensor.

**Links**: [Model architecture](3D_CNNpred.py_docs.md#model-architecture-lines-142-198)

### concatenate
**Description**: NumPy function joining arrays along an axis. Used to stack all stocks vertically before reshaping to 3D.

**Links**: [Data concatenation](3D_CNNpred.py_docs.md#data-warehouse-construction-lines-56-118)

### construct_data_warehouse
**Description**: Main preprocessing function (correct spelling, unlike 2D version). Stacks all stock data into 3D tensor.

**Links**: [Function documentation](3D_CNNpred.py_docs.md#data-warehouse-construction-lines-56-118)

### cross-correlation
**Description**: Statistical relationship between different stock indices. This 3D model explicitly learns these patterns.

**Links**: [High-level overview](3D_CNNpred.py_docs.md#high-level-overview)

### cross-stock convolution
**Description**: Convolution operation that spans multiple stocks using kernel size (number_of_stocks, time_width).

**Links**: [Model architecture](3D_CNNpred.py_docs.md#model-architecture-lines-142-198)

## D-E

### data_format
**Description**: Parameter specifying how dimensions are arranged ('channels_last' in this implementation).

**Links**: [Model configuration](3D_CNNpred.py_docs.md#model-architecture-lines-142-198)

### DJI
**Description**: Dow Jones Industrial Average - default prediction target (predict_index = 'DJI').

**Links**: [Configuration](3D_CNNpred.py_docs.md#global-configuration)

### empty
**Description**: NumPy function creating uninitialized array. Used to initialize data accumulators.

**Links**: [Data initialization](3D_CNNpred.py_docs.md#data-warehouse-construction-lines-56-118)

### epoc
**Description**: Number of training epochs (100). Note: typo in variable name (should be 'epoch').

**Links**: [Hyperparameters](3D_CNNpred.py_docs.md#model-architecture-lines-142-198)

## I-M

### inter-market
**Description**: Relationships between different financial markets/indices. Core concept leveraged by 3D approach.

**Links**: [Advantages](3D_CNNpred.py_docs.md#advantages-of-3d-approach)

### iteration
**Description**: Training run with different random initialization. This script runs 39 iterations (range 1-40).

**Links**: [Training loop](3D_CNNpred.py_docs.md#training-loop-lines-154-193)

### kernel
**Description**: Convolutional filter dimensions. Uses (1,1), (5,3), and (1,3) to capture cross-stock and temporal patterns.

**Links**: [Model architecture](3D_CNNpred.py_docs.md#model-architecture-lines-142-198)

### multi-stock
**Description**: Processing multiple stock indices simultaneously to learn shared patterns.

**Links**: [High-level overview](3D_CNNpred.py_docs.md#high-level-overview)

## N-P

### NASDAQ
**Description**: NASDAQ Composite index, one of the configurable prediction targets.

**Links**: [Configuration options](3D_CNNpred.py_docs.md#usage-examples)

### number_of_stocks
**Description**: Global counter tracking number of loaded indices (5 in this dataset).

**Links**: [Global variables](3D_CNNpred.py_docs.md#global-configuration)

### NYA
**Description**: NYSE Composite index, one of the configurable prediction targets.

**Links**: [Configuration options](3D_CNNpred.py_docs.md#usage-examples)

### parse_dates
**Description**: Parameter for pd.read_csv() that parses date columns into datetime objects.

**Links**: [Data loading](3D_CNNpred.py_docs.md#data-loading-lines-48-54)

### predict_index
**Description**: Global variable specifying which index to predict ('DJI', 'NASDAQ', 'NYA', 'RUT', or 'S&P').

**Links**: [Configuration](3D_CNNpred.py_docs.md#predict-index-configuration)

## R-Z

### range
**Description**: Python function for iteration. Used with range(1, 40) for 39 training iterations.

**Links**: [Training loop](3D_CNNpred.py_docs.md#training-loop-lines-154-193)

### reshape
**Description**: NumPy method transforming array dimensions. Critical for converting concatenated data to 3D tensor.

**Links**: [Data reshaping](3D_CNNpred.py_docs.md#data-warehouse-construction-lines-56-118)

### RUT
**Description**: Russell index, one of the configurable prediction targets.

**Links**: [Configuration options](3D_CNNpred.py_docs.md#usage-examples)

### S&P
**Description**: S&P index, one of the configurable prediction targets.

**Links**: [Configuration options](3D_CNNpred.py_docs.md#usage-examples)

### stacking
**Description**: Arranging multiple stock arrays into a single multi-dimensional tensor.

**Links**: [Data structure](3D_CNNpred.py_docs.md#data-warehouse-construction-lines-56-118)

### test_size
**Description**: Number of time steps in test set (calculated as test_data.shape[0] / number_of_stocks).

**Links**: [Data splits](3D_CNNpred.py_docs.md#data-warehouse-construction-lines-56-118)

### tottal_test_data
**Description**: Accumulated test data from all stocks (note typo: 'tottal'). Shape after reshape: (stocks, time, features).

**Links**: [Data accumulation](3D_CNNpred.py_docs.md#data-warehouse-construction-lines-56-118)

### tottal_test_target
**Description**: Test labels for predict_index only.

**Links**: [Target selection](3D_CNNpred.py_docs.md#data-warehouse-construction-lines-56-118)

### tottal_train_data
**Description**: Accumulated training data from all stocks. Shape after reshape: (stocks, time, features).

**Links**: [Data accumulation](3D_CNNpred.py_docs.md#data-warehouse-construction-lines-56-118)

### tottal_train_target
**Description**: Training labels for predict_index only.

**Links**: [Target selection](3D_CNNpred.py_docs.md#data-warehouse-construction-lines-56-118)

### train_size
**Description**: Number of time steps in training set (calculated as train_data.shape[0] / number_of_stocks).

**Links**: [Data splits](3D_CNNpred.py_docs.md#data-warehouse-construction-lines-56-118)

### validation_split
**Description**: Fraction of training data reserved for validation (0.25 = 25%).

**Links**: [Training configuration](3D_CNNpred.py_docs.md#training-loop-lines-154-193)

## Numbers

### 0.25
**Description**: Validation split ratio (25% of training data).

**Links**: [Validation](3D_CNNpred.py_docs.md#training-loop-lines-154-193)

### 39
**Description**: Number of training iterations with different random initializations (range 1-40 exclusive of 40).

**Links**: [Training iterations](3D_CNNpred.py_docs.md#training-loop-lines-154-193)

### 40
**Description**: Upper bound for range(1, 40), resulting in 39 iterations.

**Links**: [Training loop](3D_CNNpred.py_docs.md#training-loop-lines-154-193)

### 82
**Description**: Number of features in dataset (technical indicators, commodities, other indices).

**Links**: [Feature count](3D_CNNpred.py_docs.md#data-warehouse-construction-lines-56-118)

### 100
**Description**: Number of training epochs (fewer than 2D version's 200).

**Links**: [Hyperparameters](3D_CNNpred.py_docs.md#model-architecture-lines-142-198)

### (1, 1)
**Description**: First layer kernel size for point-wise feature transformation.

**Links**: [Layer 1](3D_CNNpred.py_docs.md#model-architecture-lines-142-198)

### (5, 3)
**Description**: Second layer kernel size - (number_of_stocks, 3) to capture cross-stock patterns over 3 time steps.

**Links**: [Layer 2 cross-stock convolution](3D_CNNpred.py_docs.md#model-architecture-lines-142-198)

### (1, 3)
**Description**: Third layer kernel size for temporal pattern extraction.

**Links**: [Layer 3](3D_CNNpred.py_docs.md#model-architecture-lines-142-198)

### (1, 2)
**Description**: MaxPool2D pool_size for temporal downsampling (preserves stock dimension).

**Links**: [Pooling layers](3D_CNNpred.py_docs.md#model-architecture-lines-142-198)

## Total Keywords: 68 (plus ~180 shared with 2D version)

**Coverage**: 3D-specific architecture, cross-market concepts, data structures, and configuration.
