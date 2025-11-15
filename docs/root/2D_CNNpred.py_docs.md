# 2D_CNNpred.py - Documentation

## File Metadata
- **File Path**: `/2D_CNNpred.py`
- **File Size**: 11,352 bytes
- **Lines of Code**: 300
- **Language**: Python
- **Type**: Main Implementation Script
- **Purpose**: 2D Convolutional Neural Network for Stock Market Prediction

## Original Source Code

```python
import numpy as np
import pandas as pd
from sklearn.preprocessing import scale
from os.path import join
from sklearn.metrics import accuracy_score as accuracy, f1_score, mean_absolute_error as mae
import os
from tensorflow.keras.models import Sequential, load_model
from tensorflow.keras.layers import Dense, Dropout, Flatten
from tensorflow.keras.layers import Conv2D, MaxPool2D
from pathlib2 import Path
from tensorflow.keras import backend as K, callbacks
import tensorflow as tf
import tensorflow.keras as keras



def f1(y_true, y_pred):
    def recall(y_true, y_pred):
        """Recall metric.

        Only computes a batch-wise average of recall.

        Computes the recall, a metric for multi-label classification of
        how many relevant items are selected.
        """
        true_positives = K.sum(K.round(K.clip(y_true * y_pred, 0, 1)))
        possible_positives = K.sum(K.round(K.clip(y_true, 0, 1)))
        recall = true_positives / (possible_positives + K.epsilon())
        return recall

    def precision(y_true, y_pred):
        """Precision metric.

        Only computes a batch-wise average of precision.

        Computes the precision, a metric for multi-label classification of
        how many selected items are relevant.
        """
        true_positives = K.sum(K.round(K.clip(y_true * y_pred, 0, 1)))
        predicted_positives = K.sum(K.round(K.clip(y_pred, 0, 1)))
        precision = true_positives / (predicted_positives + K.epsilon())
        return precision

    precision_pos = precision(y_true, y_pred)
    recall_pos = recall(y_true, y_pred)
    precision_neg = precision((K.ones_like(y_true) - y_true), (K.ones_like(y_pred) - K.clip(y_pred, 0, 1)))
    recall_neg = recall((K.ones_like(y_true) - y_true), (K.ones_like(y_pred) - K.clip(y_pred, 0, 1)))
    f_posit = 2 * ((precision_pos * recall_pos) / (precision_pos + recall_pos + K.epsilon()))
    f_neg = 2 * ((precision_neg * recall_neg) / (precision_neg + recall_neg + K.epsilon()))

    return (f_posit + f_neg) / 2


def load_data(file_fir):
    try:
        df_raw = pd.read_csv(file_fir, index_col='Date') # parse_dates=['Date'])
    except IOError:
        print("IO ERROR")
    return df_raw


def costruct_data_warehouse(ROOT_PATH, file_names):
    global number_of_stocks
    global samples_in_each_stock
    global number_feature
    global order_stocks
    data_warehouse = {}

    for stock_file_name in file_names:

        file_dir = os.path.join(ROOT_PATH, stock_file_name)
        ## Loading Data
        try:
            df_raw = load_data(file_dir)
        except ValueError:
            print("Couldn't Read {} file".format(file_dir))

        number_of_stocks += 1

        data = df_raw
        df_name = data['Name'][0]
        order_stocks.append(df_name)
        del data['Name']

        target = (data['Close'][predict_day:] / data['Close'][:-predict_day].values).astype(int)
        data = data[:-predict_day]
        target.index = data.index
        # Becasue of using 200 days Moving Average as one of the features
        data = data[200:]
        data = data.fillna(0)
        data['target'] = target
        target = data['target']
        # data['Date'] = data['Date'].apply(lambda x: x.weekday())
        del data['target']

        number_feature = data.shape[1]
        samples_in_each_stock = data.shape[0]

        train_data = data[data.index < '2016-04-21']
        train_data1 = scale(train_data)
        # print train_data.shape
        train_target1 = target[target.index < '2016-04-21']
        train_data = train_data1[:int(0.75 * train_data1.shape[0])]
        train_target = train_target1[:int(0.75 * train_target1.shape[0])]

        valid_data = scale(train_data1[int(0.75 * train_data1.shape[0]) - seq_len:])
        valid_target = train_target1[int(0.75 * train_target1.shape[0]) - seq_len:]

        data = pd.DataFrame(scale(data.values), columns=data.columns)
        data.index = target.index
        test_data = data[data.index >= '2016-04-21']
        test_target = target[target.index >= '2016-04-21']

        data_warehouse[df_name] = [train_data, train_target, np.array(test_data), np.array(test_target), valid_data,
                                   valid_target]

    return data_warehouse


def cnn_data_sequence_separately(tottal_data, tottal_target, data, target, seque_len):
    for index in range(data.shape[0] - seque_len + 1):
        tottal_data.append(data[index: index + seque_len])
        tottal_target.append(target[index + seque_len - 1])

    return tottal_data, tottal_target


def cnn_data_sequence(data_warehouse, seq_len):
    tottal_train_data = []
    tottal_train_target = []
    tottal_valid_data = []
    tottal_valid_target = []
    tottal_test_data = []
    tottal_test_target = []

    for key, value in data_warehouse.items():
        tottal_train_data, tottal_train_target = cnn_data_sequence_separately(tottal_train_data, tottal_train_target,
                                                                              value[0], value[1], seq_len)
        tottal_test_data, tottal_test_target = cnn_data_sequence_separately(tottal_test_data, tottal_test_target,
                                                                            value[2], value[3], seq_len)
        tottal_valid_data, tottal_valid_target = cnn_data_sequence_separately(tottal_valid_data, tottal_valid_target,
                                                                              value[4], value[5], seq_len)

    tottal_train_data = np.array(tottal_train_data)
    tottal_train_target = np.array(tottal_train_target)
    tottal_test_data = np.array(tottal_test_data)
    tottal_test_target = np.array(tottal_test_target)
    tottal_valid_data = np.array(tottal_valid_data)
    tottal_valid_target = np.array(tottal_valid_target)

    tottal_train_data = tottal_train_data.reshape(tottal_train_data.shape[0], tottal_train_data.shape[1],
                                                  tottal_train_data.shape[2], 1)
    tottal_test_data = tottal_test_data.reshape(tottal_test_data.shape[0], tottal_test_data.shape[1],
                                                tottal_test_data.shape[2], 1)
    tottal_valid_data = tottal_valid_data.reshape(tottal_valid_data.shape[0], tottal_valid_data.shape[1],
                                                  tottal_valid_data.shape[2], 1)

    return tottal_train_data, tottal_train_target, tottal_test_data, tottal_test_target, tottal_valid_data, tottal_valid_target


def sklearn_acc(model, test_data, test_target):
    overall_results = model.predict(test_data)
    test_pred = (overall_results > 0.5).astype(int)
    acc_results = [mae(overall_results, test_target), accuracy(test_pred, test_target),
                   f1_score(test_pred, test_target, average='macro')]

    return acc_results


def train(data_warehouse, i):
    seq_len = 60
    epochs = 200
    drop = 0.1

    global cnn_train_data, cnn_train_target, cnn_test_data, cnn_test_target, cnn_valid_data, cnn_valid_target

    if i == 1:
        print('sequencing ...')
        cnn_train_data, cnn_train_target, cnn_test_data, cnn_test_target, cnn_valid_data, cnn_valid_target = cnn_data_sequence(
            data_warehouse, seq_len)

    my_file = Path(join(Base_dir,
        '2D-models/best-{}-{}-{}-{}-{}.h5'.format(epochs, seq_len, number_filter, drop, i)))
    filepath = join(Base_dir, '2D-models/best-{}-{}-{}-{}-{}.h5'.format(epochs, seq_len, number_filter, drop, i))
    if my_file.is_file():
        print('loading model')

    else:

        print(' fitting model to target')
        model = Sequential()
        #
        # layer 1
        model.add(
            Conv2D(number_filter[0], (1, number_feature), activation='relu', input_shape=(seq_len, number_feature, 1)))
        # layer 2
        model.add(Conv2D(number_filter[1], (3, 1), activation='relu'))
        model.add(MaxPool2D(pool_size=(2, 1)))

        # layer 3
        model.add(Conv2D(number_filter[2], (3, 1), activation='relu'))
        model.add(MaxPool2D(pool_size=(2, 1)))

        model.add(Flatten())
        model.add(Dropout(drop))

        model.add(Dense(1, activation='sigmoid'))

        model.compile(optimizer='Adam', loss='mae', metrics=['acc', f1])

        best_model = callbacks.ModelCheckpoint(filepath, monitor='val_f1', verbose=0, save_best_only=True,
                                               save_weights_only=False, mode='max', period=1)


        model.fit(cnn_train_data, cnn_train_target, epochs=epochs, batch_size=128, verbose=1,
                        validation_data=(cnn_valid_data, cnn_valid_target), callbacks=[best_model])
    model = load_model(filepath, custom_objects={'f1': f1})

    return model, seq_len


def cnn_data_sequence_pre_train(data, target, seque_len):
    new_data = []
    new_target = []
    for index in range(data.shape[0] - seque_len + 1):
        new_data.append(data[index: index + seque_len])
        new_target.append(target[index + seque_len - 1])

    new_data = np.array(new_data)
    new_target = np.array(new_target)

    new_data = new_data.reshape(new_data.shape[0], new_data.shape[1], new_data.shape[2], 1)

    return new_data, new_target


def prediction(data_warehouse, model, seque_len, order_stocks, cnn_results):
    for name in order_stocks:
        value = data_warehouse[name]
        # train_data, train_target = cnn_data_sequence_pre_train(value[0], value[1], seque_len)
        test_data, test_target = cnn_data_sequence_pre_train(value[2], value[3], seque_len)
        # valid_data, valid_target = cnn_data_sequence_pre_train(value[4], value[5], seque_len)

        cnn_results.append(sklearn_acc(model, test_data, test_target)[2])

    return cnn_results


def run_cnn_ann(data_warehouse, order_stocks):
    cnn_results = []
    # dnn_results = []
    iterate_no = 4
    for i in range(1, iterate_no):
        K.clear_session()
        print(i)
        model, seq_len = train(data_warehouse, i)
        # cnn_results, dnn_results = prediction(data_warehouse, model, seq_len, order_stocks, cnn_results)
        cnn_results = prediction(data_warehouse, model, seq_len, order_stocks, cnn_results)

    cnn_results = np.array(cnn_results)
    cnn_results = cnn_results.reshape(iterate_no - 1, len(order_stocks))
    cnn_results = pd.DataFrame(cnn_results, columns=order_stocks)
    cnn_results = cnn_results.append([cnn_results.mean(), cnn_results.max(), cnn_results.std()], ignore_index=True)
    cnn_results.to_csv(join(Base_dir, '2D-models/new results.csv'), index=False)


Base_dir = ''
TRAIN_ROOT_PATH = join(Base_dir, 'Dataset')
train_file_names = os.listdir(join(Base_dir, 'Dataset'))

# if moving average = 0 then we have no moving average
seq_len = 60
moving_average_day = 0
number_of_stocks = 0
number_feature = 0
samples_in_each_stock = 0
number_filter = [8, 8, 8]
predict_day = 1

cnn_train_data, cnn_train_target, cnn_test_data, cnn_test_target, cnn_valid_data, cnn_valid_target = ([] for i in
                                                                                                      range(6))

print('Loading train data ...')
order_stocks = []
data_warehouse = costruct_data_warehouse(TRAIN_ROOT_PATH, train_file_names)
# order_stocks = data_warehouse.keys()

print('number of stocks = '), number_of_stocks

run_cnn_ann(data_warehouse, order_stocks)
```

## High-Level Overview

This script implements a 2D Convolutional Neural Network (CNN) for stock market prediction based on the CNNpred approach. The system uses historical stock market data from multiple indices to predict future price movements (binary classification: up or down).

**Key Features:**
- Processes multiple stock indices simultaneously (DJI, NASDAQ, NYSE, RUSSELL, S&P)
- Uses 60-day time windows as input sequences
- Implements a 3-layer 2D CNN architecture
- Includes custom F1-score metric for balanced evaluation
- Saves best models based on validation F1-score
- Generates predictions with multiple training iterations

**Workflow:**
1. Load and preprocess stock market data from CSV files
2. Create time-sequenced data windows (60 days)
3. Split data into train (75%), validation (25%), and test sets
4. Train 2D CNN model for binary classification
5. Evaluate performance using MAE, accuracy, and F1-score
6. Save results to CSV file

## Detailed Walkthrough

### Import Dependencies

```python
import numpy as np                    # Numerical operations
import pandas as pd                   # Data manipulation
from sklearn.preprocessing import scale  # Feature scaling
from sklearn.metrics import accuracy_score, f1_score, mean_absolute_error
from tensorflow.keras.models import Sequential, load_model
from tensorflow.keras.layers import Dense, Dropout, Flatten, Conv2D, MaxPool2D
from tensorflow.keras import backend as K, callbacks
```

### Custom Metrics (Lines 17-51)

**Function: `f1(y_true, y_pred)`**

Implements a custom F1-score metric for Keras that computes both positive and negative F1-scores, then averages them. This is crucial for imbalanced classification tasks.

**Inner Functions:**
- `recall(y_true, y_pred)`: Computes recall (true positives / all actual positives)
- `precision(y_true, y_pred)`: Computes precision (true positives / all predicted positives)

**Formula:**
```
F1 = (F1_positive + F1_negative) / 2
where F1 = 2 * (precision * recall) / (precision + recall)
```

### Data Loading (Lines 54-59)

**Function: `load_data(file_fir)`**

Loads CSV data with date indexing. Simple error handling for IO exceptions.

**Parameters:**
- `file_fir`: File path to CSV file

**Returns:** pandas DataFrame with Date as index

### Data Warehouse Construction (Lines 62-117)

**Function: `costruct_data_warehouse(ROOT_PATH, file_names)`**

This is the core data preprocessing function that:

1. **Loads multiple stock files** and aggregates them
2. **Creates binary targets**: Compares closing price N days ahead vs current (0=down, 1=up)
3. **Feature engineering**: Removes first 200 days (due to 200-day moving average feature)
4. **Data normalization**: Applies sklearn's scale() function
5. **Train/test split**: Uses '2016-04-21' as cutoff date
6. **Validation split**: Takes 25% of training data for validation

**Key Variables:**
- `predict_day`: Days ahead for prediction (default: 1)
- `seq_len`: Sequence length for time windows (default: 60)
- `data_warehouse`: Dictionary storing {stock_name: [train_data, train_target, test_data, test_target, valid_data, valid_target]}

**Data Split Strategy:**
```
All data (pre-2009 to latest)
  └─ Remove first 200 days (MA feature requirement)
     ├─ Before 2016-04-21: Training set
     │  ├─ First 75%: Training
     │  └─ Last 25%: Validation
     └─ After 2016-04-21: Test set
```

### Sequence Creation (Lines 120-158)

**Function: `cnn_data_sequence_separately(tottal_data, tottal_target, data, target, seque_len)`**

Creates sliding windows of length `seque_len` from time series data.

**Example:**
```
Input: [d1, d2, d3, d4, d5], seque_len=3
Output: [[d1,d2,d3], [d2,d3,d4], [d3,d4,d5]]
Targets: [t3, t4, t5]
```

**Function: `cnn_data_sequence(data_warehouse, seq_len)`**

Applies sequence creation to all stocks in the warehouse and reshapes for 2D CNN input.

**Output Shape:** `(samples, seq_len, features, 1)`
- samples: Number of time windows
- seq_len: 60 days
- features: Number of input features (~82 features including technical indicators, commodities, other indices)
- 1: Single channel (for 2D convolution)

### Model Evaluation (Lines 161-167)

**Function: `sklearn_acc(model, test_data, test_target)`**

Evaluates model using three metrics:
1. **MAE (Mean Absolute Error)**: Continuous prediction error
2. **Accuracy**: Binary classification accuracy
3. **F1-score**: Harmonic mean of precision and recall

**Threshold:** Predictions > 0.5 classified as 1 (price increase)

### Model Training (Lines 170-219)

**Function: `train(data_warehouse, i)`**

**Architecture (2D CNN):**

```
Input: (60, num_features, 1)
   ↓
Layer 1: Conv2D(8 filters, kernel=(1, num_features), ReLU)
   ↓ Output: (60, 1, 8)
Layer 2: Conv2D(8 filters, kernel=(3, 1), ReLU)
   ↓ Output: (58, 1, 8)
MaxPool2D(2, 1)
   ↓ Output: (29, 1, 8)
Layer 3: Conv2D(8 filters, kernel=(3, 1), ReLU)
   ↓ Output: (27, 1, 8)
MaxPool2D(2, 1)
   ↓ Output: (13, 1, 8)
Flatten()
   ↓ Output: (104)
Dropout(0.1)
   ↓
Dense(1, sigmoid)
   ↓ Output: (1) - probability
```

**Hyperparameters:**
- `epochs`: 200
- `batch_size`: 128
- `dropout`: 0.1
- `optimizer`: Adam
- `loss`: MAE (Mean Absolute Error)
- `number_filter`: [8, 8, 8] (filters per layer)

**Model Checkpointing:**
- Saves best model based on validation F1-score
- Filename format: `best-{epochs}-{seq_len}-{filters}-{dropout}-{iteration}.h5`
- Only saves if model improves validation F1

### Prediction Pipeline (Lines 222-246)

**Function: `cnn_data_sequence_pre_train(data, target, seque_len)`**

Prepares individual stock data for prediction (similar to sequence creation).

**Function: `prediction(data_warehouse, model, seque_len, order_stocks, cnn_results)`**

Runs predictions on all stocks and collects F1-scores.

### Main Execution Loop (Lines 249-264)

**Function: `run_cnn_ann(data_warehouse, order_stocks)`**

**Process:**
1. Trains model 3 times (iterations 1-3) with different random initializations
2. Each iteration:
   - Clears Keras session (prevents memory leaks)
   - Trains or loads existing model
   - Evaluates on all stocks
   - Collects F1-scores
3. Aggregates results into DataFrame
4. Computes statistics: mean, max, std
5. Saves to `2D-models/new results.csv`

### Global Configuration (Lines 267-290)

**Global Variables:**
```python
Base_dir = ''                      # Root directory
TRAIN_ROOT_PATH = 'Dataset'        # Data directory
seq_len = 60                       # Time window size
number_filter = [8, 8, 8]          # CNN filters per layer
predict_day = 1                    # Days ahead to predict
number_of_stocks = 0               # Counter for loaded stocks
number_feature = 0                 # Feature count
```

**Main Execution:**
```python
data_warehouse = costruct_data_warehouse(TRAIN_ROOT_PATH, train_file_names)
run_cnn_ann(data_warehouse, order_stocks)
```

## Usage Examples

### Running the Script

```bash
# Ensure Dataset/ folder contains CSV files:
# - Processed_DJI.csv
# - Processed_NASDAQ.csv
# - Processed_NYSE.csv
# - Processed_RUSSELL.csv
# - Processed_SP.csv

python 2D_CNNpred.py
```

### Expected Output

```
Loading train data ...
number of stocks =  5
sequencing ...
1
 fitting model to target
Epoch 1/200
...
2
loading model  # (if model exists)
...
3
...
```

### Output Files

- `2D-models/best-200-60-[8, 8, 8]-0.1-1.h5` (iteration 1 model)
- `2D-models/best-200-60-[8, 8, 8]-0.1-2.h5` (iteration 2 model)
- `2D-models/best-200-60-[8, 8, 8]-0.1-3.h5` (iteration 3 model)
- `2D-models/new results.csv` (performance metrics)

### Results CSV Format

```csv
DJI,NASDAQ,NYSE,RUSSELL,S&P
0.52,0.54,0.51,0.53,0.52  # Iteration 1 F1-scores
0.53,0.55,0.52,0.54,0.53  # Iteration 2
0.51,0.53,0.50,0.52,0.51  # Iteration 3
0.52,0.54,0.51,0.53,0.52  # Mean
0.53,0.55,0.52,0.54,0.53  # Max
0.01,0.01,0.01,0.01,0.01  # Std
```

## Performance and Security Notes

### Performance Considerations

1. **Memory Usage**:
   - Loads all stocks into memory simultaneously
   - With 5 stocks × ~7000 days × 82 features = ~2.87M data points
   - Peak memory during training: ~2-4 GB

2. **Training Time**:
   - 200 epochs × 3 iterations = 600 total epochs
   - Estimated time: 2-4 hours on CPU, 20-40 minutes on GPU
   - Bottleneck: Data sequencing (first iteration only)

3. **Optimization Opportunities**:
   - Use data generators instead of loading all into memory
   - Implement early stopping to reduce unnecessary epochs
   - Use mixed precision training for GPU speedup
   - Parallelize multiple iterations

### Security Notes

1. **File Path Injection**:
   - Uses `os.path.join()` and `os.listdir()` without validation
   - Potential risk if `Dataset/` folder contains malicious filenames
   - **Recommendation**: Validate filenames against whitelist

2. **Pickle Vulnerability**:
   - Keras model files (.h5) use HDF5 format (safer than pickle)
   - Still, only load models from trusted sources

3. **Data Validation**:
   - No validation of CSV structure or data types
   - Missing data filled with 0 (may hide data quality issues)
   - **Recommendation**: Add schema validation

4. **Resource Limits**:
   - No limits on file sizes or number of files
   - Could cause OOM if many large files present
   - **Recommendation**: Add file size checks

### Known Issues

1. **Typo in Function Name**: `costruct_data_warehouse` should be `construct_data_warehouse`
2. **Global Variable Usage**: Heavy reliance on global variables makes code less modular
3. **Hard-coded Date Split**: Train/test split date '2016-04-21' is hard-coded
4. **Deprecated pandas method**: `DataFrame.append()` is deprecated in pandas 2.0+

## Related Files

- [../3D_CNNpred.py_docs.md](../root/3D_CNNpred.py_docs.md) - 3D CNN variant implementation
- [../Dataset/Processed_DJI.csv_docs.md](../Dataset/Processed_DJI.csv_docs.md) - DJI dataset
- [../Dataset/Processed_NASDAQ.csv_docs.md](../Dataset/Processed_NASDAQ.csv_docs.md) - NASDAQ dataset
- [../Dataset/Processed_NYSE.csv_docs.md](../Dataset/Processed_NYSE.csv_docs.md) - NYSE dataset
- [../Dataset/Processed_RUSSELL.csv_docs.md](../Dataset/Processed_RUSSELL.csv_docs.md) - RUSSELL dataset
- [../Dataset/Processed_SP.csv_docs.md](../Dataset/Processed_SP.csv_docs.md) - S&P dataset
- [../requirement.txt_docs.md](../root/requirement.txt_docs.md) - Required dependencies
- [../README.md_docs.md](../root/README.md_docs.md) - Project overview

## Tests and How to Run

### Prerequisites

```bash
pip install -r requirement.txt
```

### Verification Steps

1. **Data Check**:
```bash
# Verify all CSV files exist
ls -lh Dataset/*.csv
```

2. **Quick Test Run** (modify script to reduce epochs):
```python
# In train() function, change:
epochs = 10  # Instead of 200
iterate_no = 2  # In run_cnn_ann(), instead of 4
```

3. **Model Loading Test**:
```python
from tensorflow.keras.models import load_model
from tensorflow.keras import backend as K

# Define f1 function (from script)
# ...

model = load_model('2D-models/best-200-60-[8, 8, 8]-0.1-1.h5',
                   custom_objects={'f1': f1})
model.summary()
```

### Unit Test Examples

```python
import numpy as np
import pandas as pd

def test_cnn_data_sequence_separately():
    data = np.random.rand(100, 10)  # 100 samples, 10 features
    target = np.random.randint(0, 2, 100)

    tottal_data, tottal_target = cnn_data_sequence_separately([], [], data, target, 60)

    assert len(tottal_data) == 41  # 100 - 60 + 1
    assert len(tottal_target) == 41
    assert tottal_data[0].shape == (60, 10)

def test_load_data():
    # Create test CSV
    df = pd.DataFrame({
        'Date': pd.date_range('2020-01-01', periods=10),
        'Close': np.random.rand(10),
        'Name': ['TEST'] * 10
    })
    df.to_csv('test.csv', index=False)

    loaded = load_data('test.csv')
    assert loaded.shape[0] == 10
    assert 'Close' in loaded.columns
```

## Additional Notes

### Model Architecture Rationale

The 2D CNN architecture is designed to capture:
1. **Temporal patterns** via convolutions along the time axis
2. **Feature interactions** via convolutions along the feature axis
3. **Hierarchical patterns** via multiple conv layers

The first layer uses kernel size (1, number_feature) to learn cross-feature relationships at each time step, then subsequent layers learn temporal patterns with (3, 1) kernels.

### Data Preprocessing Details

**Target Creation:**
```python
target = (data['Close'][predict_day:] / data['Close'][:-predict_day].values).astype(int)
```
This creates binary labels:
- 1: Price increased (ratio >= 1.0)
- 0: Price decreased (ratio < 1.0)

**Why 200-day cutoff?**
The dataset includes a 200-day moving average feature, which requires 200 historical days to compute, hence the first 200 days are removed.

### Future Improvements

1. Implement k-fold cross-validation instead of single split
2. Add learning rate scheduling
3. Experiment with attention mechanisms
4. Add feature importance analysis
5. Implement SHAP or LIME for explainability
6. Use TimeSeriesGenerator for memory efficiency
7. Add hyperparameter tuning with Optuna/Ray Tune
