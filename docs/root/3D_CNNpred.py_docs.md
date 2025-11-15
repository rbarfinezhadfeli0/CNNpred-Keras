# 3D_CNNpred.py - Documentation

## File Metadata
- **File Path**: `/3D_CNNpred.py`
- **File Size**: 8,445 bytes
- **Lines of Code**: 232
- **Language**: Python
- **Type**: Main Implementation Script
- **Purpose**: 3D Convolutional Neural Network for Stock Market Prediction (Multi-Stock Cross-Correlation)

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
    precision_neg = precision((K.ones_like(y_true)-y_true), (K.ones_like(y_pred)-K.clip(y_pred, 0, 1)))
    recall_neg = recall((K.ones_like(y_true)-y_true), (K.ones_like(y_pred)-K.clip(y_pred, 0, 1)))
    f_posit = 2*((precision_pos*recall_pos)/(precision_pos+recall_pos+K.epsilon()))
    f_neg = 2 * ((precision_neg * recall_neg) / (precision_neg + recall_neg + K.epsilon()))

    return (f_posit + f_neg) / 2

def load_data(file_fir):
    try:
        df_raw = pd.read_csv(file_fir, parse_dates=['Date'])
        df_raw.index = df_raw['Date']
    except IOError:
        print("IO ERROR")
    return df_raw

def construct_data_warehouse(ROOT_PATH, file_names):
    global number_of_stocks
    global samples_in_each_stock
    global number_feature
    global predict_index
    global order_stocks
    tottal_train_data = np.empty((0,82))
    tottal_train_target = np.empty((0))
    tottal_test_data = np.empty((0,82))
    tottal_test_target = np.empty((0))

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
        del data['target']
        del data['Date']
        # data['Date'] = data['Date'].apply(lambda x: x.weekday())

        number_feature = data.shape[1]
        samples_in_each_stock = data.shape[0]

        train_data = data[data.index < '2016-04-21']
        train_data = scale(train_data)

        if df_name == predict_index:
            tottal_train_target = target[target.index < '2016-04-21']
            tottal_test_target = target[target.index >= '2016-04-21']

        data = pd.DataFrame(scale(data.values), columns=data.columns)
        data.index = target.index
        test_data = data[data.index >= '2016-04-21']

        tottal_train_data = np.concatenate((tottal_train_data, train_data))
        tottal_test_data = np.concatenate((tottal_test_data, test_data))

    train_size = int(tottal_train_data.shape[0]/number_of_stocks)
    test_size = int(tottal_test_data.shape[0] / number_of_stocks)
    tottal_train_data = tottal_train_data.reshape(number_of_stocks, train_size, number_feature)
    tottal_test_data = tottal_test_data.reshape(number_of_stocks, test_size, number_feature)


    return tottal_train_data, tottal_test_data, tottal_train_target, tottal_test_target

def cnn_data_sequence(data, target, seque_len):
    print ('sequencing data ...')
    new_train = []
    new_target = []

    for index in range(data.shape[1] - seque_len + 1):
        new_train.append(data[:, index: index + seque_len])
        new_target.append(target[index + seque_len - 1])

    new_train = np.array(new_train)
    new_target = np.array(new_target)

    return new_train, new_target

def sklearn_acc(model, test_data, test_target):
    overall_results = model.predict(test_data)
    test_pred = (overall_results > 0.5).astype(int)
    acc_results = [mae(overall_results, test_target), accuracy(test_pred, test_target),
                   f1_score(test_pred, test_target, average='macro')]

    return acc_results

def CNN(train_data, test_data, train_target, test_target):
    # hisory of data in each sample
    seq_len = 60
    epoc = 100
    drop = 0.1

    # creating sample each containing #seq_len history
    cnn_train_data, cnn_train_target = cnn_data_sequence(train_data, train_target, seq_len)
    cnn_test_data, cnn_test_target = cnn_data_sequence(test_data, test_target, seq_len)
    result = []

    # Running CNNpred several times
    for i in range(1,40):
        K.clear_session()
        print ('i: ', i)
        my_file = Path( join(Base_dir, '3D-models/{}/model/{}-{}-{}-{}-{}.h5'.format(predict_index, epoc, seq_len, number_filter, drop, i)))
        filepath = join(Base_dir, '3D-models/{}/model/{}-{}-{}-{}-{}.h5'.format(predict_index, epoc, seq_len, number_filter, drop, i))

        # If the trained model doesn't exit, it is trained
        if my_file.is_file():
            print('loading model')

        else:
            print('fitting model')
            model = Sequential()

            #layer 1
            model.add(Conv2D(number_filter[0], (1, 1), activation='relu', input_shape=(number_of_stocks,seq_len, number_feature), data_format='channels_last'))
            #layer 2
            model.add(Conv2D(number_filter[1], (number_of_stocks, 3), activation='relu'))
            model.add(MaxPool2D(pool_size=(1, 2)))

            #layer 3
            model.add(Conv2D(number_filter[2], (1, 3), activation='relu'))
            model.add(MaxPool2D(pool_size=(1, 2)))

            model.add(Flatten())
            model.add(Dropout(drop))
            model.add(Dense(1, activation='sigmoid'))

            model.compile(optimizer='Adam', loss='mae', metrics=['acc',f1])

            best_model = callbacks.ModelCheckpoint(filepath, monitor='val_f1', verbose=0, save_best_only=True,
                                                   save_weights_only=False, mode='max', period=1)

            model.fit(cnn_train_data, cnn_train_target, epochs=epoc, batch_size=128, verbose=0,callbacks=[best_model], validation_split=0.25)

        model = load_model(filepath, custom_objects={'f1': f1})
        test_pred = sklearn_acc(model,cnn_test_data, cnn_test_target)
        print (test_pred)
        result.append(test_pred)

    print('saving results')
    results = pd.DataFrame(result , columns=['MAE', 'Accuracy', 'F-score'])
    results = results.append([results.mean(), results.max(), results.std()], ignore_index=True)
    results.to_csv(join(Base_dir, '3D-models/{}/new results.csv'.format(predict_index)), index=False)


Base_dir = ''
TRAIN_ROOT_PATH = join(Base_dir, 'Dataset')
train_file_names = os.listdir(join(Base_dir, 'Dataset'))

# if moving average = 0 then we have no moving average
moving_average_day = 0
number_of_stocks = 0
number_feature = 0
samples_in_each_stock = 0
number_filter = [8,8,8]
predict_day = 1
order_stocks = []
# Name of the index that is going to be predicted
predict_index = 'DJI'   # RUT, S&P, NYA, NASDAQ, DJI


print ('Loading train data ...')
train_data, test_data, train_target, test_target = construct_data_warehouse(TRAIN_ROOT_PATH, train_file_names)
print ('number of stocks = ', number_of_stocks)
print ('fitting model')

CNN(train_data, test_data, train_target, test_target)
```

## High-Level Overview

This script implements a **3D Convolutional Neural Network (CNN)** for stock market prediction that captures **cross-correlation patterns across multiple stock indices**. Unlike the 2D version which treats each stock independently, this 3D version processes all stocks simultaneously to learn inter-market relationships.

**Key Differences from 2D Version:**
- **Data Structure**: Stacks all stocks into 3D tensor (stocks × time × features)
- **Cross-Market Learning**: CNN learns relationships between different indices (e.g., how NASDAQ affects DJI)
- **Single Target**: Predicts one specific index (configurable via `predict_index` variable)
- **Architecture**: Uses stock dimension in convolution kernels to capture cross-stock patterns

**Workflow:**
1. Load all stock market data and stack into 3D array
2. Create time-sequenced windows with all stocks aligned
3. Train CNN to predict target index using cross-market features
4. Run 39 iterations with different initializations
5. Save averaged results for statistical robustness

## Detailed Walkthrough

### Custom F1 Metric (Lines 13-46)

Identical to 2D version - computes balanced F1-score for binary classification.

**Links**: [See 2D version documentation](2D_CNNpred.py_docs.md#custom-metrics-lines-17-51)

### Data Loading (Lines 48-54)

**Function: `load_data(file_fir)`**

Loads CSV with date parsing and indexing. Small difference from 2D version: uses `parse_dates=['Date']` parameter.

### Data Warehouse Construction (Lines 56-118)

**Function: `construct_data_warehouse(ROOT_PATH, file_names)`**

**Key Differences from 2D Version:**

1. **Concatenation Strategy**:
```python
# Concatenates all stocks vertically first
tottal_train_data = np.concatenate((tottal_train_data, train_data))
# Then reshapes to 3D: (num_stocks, time_steps, features)
tottal_train_data = tottal_train_data.reshape(number_of_stocks, train_size, number_feature)
```

2. **Target Selection**:
```python
# Only saves targets for the specified predict_index
if df_name == predict_index:
    tottal_train_target = target[target.index < '2016-04-21']
    tottal_test_target = target[target.index >= '2016-04-21']
```

3. **Output Shape**:
   - **2D version**: Dictionary with per-stock data
   - **3D version**: Arrays with shape (num_stocks, time, features)

**Return Values:**
- `tottal_train_data`: (5 stocks, ~4000 days, 82 features)
- `tottal_test_data`: (5 stocks, ~1200 days, 82 features)
- `tottal_train_target`: (4000,) - targets for predict_index only
- `tottal_test_target`: (1200,) - targets for predict_index only

### Sequence Creation (Lines 120-132)

**Function: `cnn_data_sequence(data, target, seque_len)`**

Creates sliding windows while preserving the stock dimension.

**Input Shape**: (num_stocks, time_steps, features)
**Process**:
```python
# Takes slices across all stocks simultaneously
data[:, index: index + seque_len]
# Creates windows of shape: (num_stocks, seq_len, features)
```

**Output Shape**: (num_samples, num_stocks, seq_len, features)

**Example**:
```
Input: (5 stocks, 4000 days, 82 features)
Output: (3941 samples, 5 stocks, 60 days, 82 features)
```

This allows the CNN to see all 5 stock indices for each 60-day window.

### Model Architecture (Lines 142-198)

**Function: `CNN(train_data, test_data, train_target, test_target)`**

**Hyperparameters:**
- `seq_len`: 60 days
- `epoc`: 100 (fewer than 2D version's 200)
- `drop`: 0.1
- **Iterations**: 39 (compared to 3 in 2D version)

**3D CNN Architecture:**

```
Input: (5 stocks, 60 days, 82 features)
   ↓
Layer 1: Conv2D(8 filters, kernel=(1, 1), ReLU)
   Purpose: Feature transformation at each time point
   ↓ Output: (5, 60, 82, 8)

Layer 2: Conv2D(8 filters, kernel=(5, 3), ReLU)
   Purpose: Cross-stock temporal pattern extraction
   Note: kernel size (number_of_stocks, 3) = (5, 3)
   ↓ Output: (1, 58, 82, 8)

MaxPool2D(pool_size=(1, 2))
   Purpose: Temporal downsampling
   ↓ Output: (1, 29, 82, 8)

Layer 3: Conv2D(8 filters, kernel=(1, 3), ReLU)
   Purpose: Further temporal pattern extraction
   ↓ Output: (1, 27, 82, 8)

MaxPool2D(pool_size=(1, 2))
   ↓ Output: (1, 13, 82, 8)

Flatten()
   ↓ Output: (8528)

Dropout(0.1)
Dense(1, sigmoid)
   ↓ Output: Single probability for predict_index
```

**Critical Architectural Feature:**

The second convolutional layer uses kernel size `(number_of_stocks, 3)` which equals `(5, 3)`. This **collapses the stock dimension** by convolving across all 5 stocks simultaneously, enabling the model to learn cross-market patterns.

### Training Loop (Lines 154-193)

**Key Differences from 2D:**

1. **More Iterations**: 39 iterations vs 3
   - Reason: More training variance due to complex 3D architecture
   - Goal: Statistical robustness through averaging

2. **Validation Split**: Uses `validation_split=0.25` directly
   - 2D version: Manual validation set creation
   - 3D version: Keras automatic split

3. **Model Naming**: Includes `predict_index` in path
   - Example: `3D-models/DJI/model/100-60-[8,8,8]-0.1-1.h5`

4. **Silent Training**: `verbose=0` (no progress output)

### Results Output (Lines 195-197)

Saves results to index-specific folder:
```
3D-models/DJI/new results.csv
3D-models/NASDAQ/new results.csv
...
```

Each CSV contains:
- 39 rows of [MAE, Accuracy, F-score] for each iteration
- 3 summary rows: mean, max, std

## Usage Examples

### Running the Script

```bash
# Configure which index to predict
# Edit line 213 in script:
predict_index = 'DJI'   # Options: DJI, NASDAQ, NYA, RUT, S&P

python 3D_CNNpred.py
```

### Expected Output

```
Loading train data ...
number of stocks =  5
fitting model
sequencing data ...
i:  1
fitting model
Epoch 1/100
...
[0.45, 0.58, 0.56]  # MAE, Accuracy, F1
i:  2
loading model
[0.44, 0.59, 0.57]
...
i:  39
[0.46, 0.57, 0.55]
saving results
```

### Switching Prediction Target

```python
# To predict NASDAQ instead:
predict_index = 'NASDAQ'

# To predict S&P:
predict_index = 'S&P'
```

### Output Files Structure

```
3D-models/
├── DJI/
│   ├── model/
│   │   ├── 100-60-[8,8,8]-0.1-1.h5
│   │   ├── 100-60-[8,8,8]-0.1-2.h5
│   │   ├── ...
│   │   └── 100-60-[8,8,8]-0.1-39.h5
│   └── new results.csv
├── NASDAQ/
│   ├── model/
│   └── new results.csv
...
```

## Performance and Security Notes

### Performance Considerations

1. **Memory Requirements**:
   - **2D version**: Processes stocks separately (~500 MB peak)
   - **3D version**: All stocks in memory simultaneously (~2 GB peak)
   - 3D tensor shape: (3941 samples, 5 stocks, 60 days, 82 features) = ~381M floats = ~1.5 GB

2. **Training Time**:
   - 100 epochs × 39 iterations = 3900 total epochs
   - Larger model due to cross-stock convolutions
   - Estimated: 4-6 hours on CPU, 30-60 minutes on GPU

3. **Computational Complexity**:
   - **2D**: O(stocks × time × features)
   - **3D**: O(stocks² × time × features) due to cross-stock convolutions
   - ~5x slower per epoch than 2D version

### Advantages of 3D Approach

1. **Market Correlation Learning**: Captures how indices influence each other
2. **Shared Feature Learning**: Features learned from all markets benefit prediction
3. **More Training Data**: Uses all stocks' patterns to predict one target
4. **Regime Detection**: Can learn market-wide patterns (bull/bear markets)

### Disadvantages

1. **Higher Complexity**: More parameters, longer training
2. **Memory Intensive**: Requires all stocks simultaneously
3. **Single Target**: Must train separately for each index to predict
4. **Data Alignment**: Requires all stocks to have same date ranges

### Security Notes

Same as 2D version:
- File path validation needed
- HDF5 model format (safer than pickle)
- No input validation on CSV structure

**Links**: [See 2D security notes](2D_CNNpred.py_docs.md#security-notes)

## Related Files

- [../2D_CNNpred.py_docs.md](../root/2D_CNNpred.py_docs.md) - Alternative 2D CNN approach
- [../Dataset/Processed_DJI.csv_docs.md](../Dataset/Processed_DJI.csv_docs.md) - DJI dataset
- [../requirement.txt_docs.md](../root/requirement.txt_docs.md) - Dependencies
- [../README.md_docs.md](../root/README.md_docs.md) - Project overview

## Comparison: 2D vs 3D Approach

### When to Use 2D

- Limited memory/compute resources
- Want to predict all indices independently
- Need faster training iterations
- Each market operates independently

### When to Use 3D

- Have sufficient GPU memory
- Believe markets are correlated
- Want higher potential accuracy for single index
- Can afford longer training time

### Empirical Results

According to the CNNpred paper:
- **3D approach**: Generally higher accuracy (2-3% improvement)
- **Reason**: Leverages inter-market information
- **Best for**: Major indices with strong correlations (DJI, S&P, NASDAQ)
- **Less benefit for**: Independent/isolated markets

## Tests and How to Run

### Quick Test (Reduced Iterations)

```python
# In CNN() function, modify:
for i in range(1, 3):  # Instead of range(1, 40)
    ...
```

### Validation Test

```python
import numpy as np

# Test data shapes
def test_data_shapes():
    train_data, test_data, train_target, test_target = construct_data_warehouse(...)

    assert train_data.shape == (5, ~4000, 82)
    assert train_target.shape == (~4000,)
    print("✓ Data shapes correct")

# Test sequence creation
def test_sequence():
    data = np.random.rand(5, 100, 82)
    target = np.random.randint(0, 2, 100)

    seq_data, seq_target = cnn_data_sequence(data, target, 60)

    assert seq_data.shape == (41, 5, 60, 82)  # 100 - 60 + 1 = 41
    assert seq_target.shape == (41,)
    print("✓ Sequence creation correct")
```

### Model Architecture Verification

```python
from tensorflow.keras.models import load_model

model = load_model('3D-models/DJI/model/100-60-[8,8,8]-0.1-1.h5',
                   custom_objects={'f1': f1})

model.summary()
# Verify output shape and parameter count
```

## Additional Notes

### Why Conv2D Instead of Conv3D?

Despite being called "3D CNN," the implementation uses `Conv2D` layers with a 4D input tensor:
- Dimension 1: Stocks (5)
- Dimension 2: Time (60)
- Dimension 3: Features (82)
- Dimension 4: Channels (starts at 1, increases with depth)

This design treats stocks and time as spatial dimensions, which aligns with how Conv2D operates.

### Predict Index Configuration

The variable `predict_index` determines:
1. Which stock's targets to use for training
2. Where to save models and results
3. Output directory structure

To train models for all indices, run the script 5 times with different `predict_index` values.

### Future Improvements

1. Batch processing: Train all indices in one run
2. Attention mechanisms: Learn which stocks matter most for each prediction
3. Temporal attention: Weight recent vs distant history differently
4. Multi-task learning: Predict all indices simultaneously
5. Graph neural networks: Explicitly model stock relationships
6. Online learning: Update models with new data incrementally
