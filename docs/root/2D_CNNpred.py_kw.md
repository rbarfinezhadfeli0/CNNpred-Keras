# 2D_CNNpred.py - Keywords Index

## A

### accuracy
**Description**: Scikit-learn metric imported as `accuracy_score`, used to measure the proportion of correct predictions in binary classification. Applied after thresholding sigmoid outputs at 0.5.

**Links**: [Usage in sklearn_acc](2D_CNNpred.py_docs.md#model-evaluation-lines-161-167)

### accuracy_score
**Description**: Sklearn function for computing classification accuracy. Imported and aliased as `accuracy`.

**Links**: [Import statement](2D_CNNpred.py_docs.md#import-dependencies)

### activation
**Description**: Neural network activation function parameter. Uses 'relu' for Conv2D layers and 'sigmoid' for output layer.

**Links**: [Model architecture](2D_CNNpred.py_docs.md#model-training-lines-170-219)

### Adam
**Description**: Adaptive learning rate optimization algorithm used as the optimizer for model compilation.

**Links**: [Model compilation](2D_CNNpred.py_docs.md#model-training-lines-170-219)

### append
**Description**: Method used to add elements to lists during sequence creation and to append statistics rows to results DataFrame.

**Links**: [Sequence creation](2D_CNNpred.py_docs.md#sequence-creation-lines-120-158), [Results aggregation](2D_CNNpred.py_docs.md#main-execution-loop-lines-249-264)

### array
**Description**: NumPy array data structure. Used extensively for numerical computations and data storage.

**Links**: [Data conversion](2D_CNNpred.py_docs.md#sequence-creation-lines-120-158)

### astype
**Description**: Pandas/NumPy method for type conversion. Used to convert prediction ratios to integer labels (0 or 1).

**Links**: [Target creation](2D_CNNpred.py_docs.md#data-warehouse-construction-lines-62-117)

## B

### backend
**Description**: Keras backend module (K), provides low-level tensor operations for custom metrics.

**Links**: [Import statement](2D_CNNpred.py_docs.md#import-dependencies), [F1 metric](2D_CNNpred.py_docs.md#custom-metrics-lines-17-51)

### Base_dir
**Description**: Global variable storing the base directory path (empty string, meaning current directory). Used to construct paths for data and models.

**Links**: [Global configuration](2D_CNNpred.py_docs.md#global-configuration-lines-267-290)

### batch_size
**Description**: Number of samples processed before model weights are updated. Set to 128 in this implementation.

**Links**: [Model training](2D_CNNpred.py_docs.md#model-training-lines-170-219)

### best_model
**Description**: ModelCheckpoint callback instance that saves the best performing model based on validation F1-score.

**Links**: [Model checkpointing](2D_CNNpred.py_docs.md#model-training-lines-170-219)

### binary classification
**Description**: Machine learning task with two possible outcomes. This script predicts whether stock price will increase (1) or decrease (0).

**Links**: [High-level overview](2D_CNNpred.py_docs.md#high-level-overview)

## C

### callbacks
**Description**: Keras callbacks module, used to implement ModelCheckpoint for saving best models during training.

**Links**: [Import statement](2D_CNNpred.py_docs.md#import-dependencies)

### clear_session
**Description**: Keras backend function that clears the current session and frees memory. Called between training iterations to prevent memory leaks.

**Links**: [Main execution loop](2D_CNNpred.py_docs.md#main-execution-loop-lines-249-264)

### clip
**Description**: Keras backend function that constrains tensor values to a specified range. Used in precision/recall calculations to prevent division errors.

**Links**: [F1 metric implementation](2D_CNNpred.py_docs.md#custom-metrics-lines-17-51)

### Close
**Description**: Column name in dataset representing the closing price of stock/index. Used to create prediction targets.

**Links**: [Target creation](2D_CNNpred.py_docs.md#data-warehouse-construction-lines-62-117)

### cnn_data_sequence
**Description**: Function that creates time-sequenced data from the data warehouse for all stocks, preparing input for 2D CNN.

**Links**: [Function documentation](2D_CNNpred.py_docs.md#sequence-creation-lines-120-158)

### cnn_data_sequence_pre_train
**Description**: Function similar to cnn_data_sequence but processes individual stock data for prediction phase.

**Links**: [Function documentation](2D_CNNpred.py_docs.md#prediction-pipeline-lines-222-246)

### cnn_data_sequence_separately
**Description**: Helper function that creates sliding window sequences from single stock data array.

**Links**: [Function documentation](2D_CNNpred.py_docs.md#sequence-creation-lines-120-158)

### cnn_results
**Description**: List collecting F1-score results from multiple training iterations and stocks.

**Links**: [Results collection](2D_CNNpred.py_docs.md#main-execution-loop-lines-249-264)

### cnn_test_data
**Description**: Global variable storing sequenced test data after reshaping for CNN input.

**Links**: [Global configuration](2D_CNNpred.py_docs.md#global-configuration-lines-267-290)

### cnn_test_target
**Description**: Global variable storing test labels corresponding to cnn_test_data.

**Links**: [Global configuration](2D_CNNpred.py_docs.md#global-configuration-lines-267-290)

### cnn_train_data
**Description**: Global variable storing sequenced training data with shape (samples, seq_len, features, 1).

**Links**: [Global configuration](2D_CNNpred.py_docs.md#global-configuration-lines-267-290)

### cnn_train_target
**Description**: Global variable storing training labels (binary: 0 or 1).

**Links**: [Global configuration](2D_CNNpred.py_docs.md#global-configuration-lines-267-290)

### cnn_valid_data
**Description**: Global variable storing sequenced validation data.

**Links**: [Global configuration](2D_CNNpred.py_docs.md#global-configuration-lines-267-290)

### cnn_valid_target
**Description**: Global variable storing validation labels.

**Links**: [Global configuration](2D_CNNpred.py_docs.md#global-configuration-lines-267-290)

### CNNpred
**Description**: CNN-based stock market prediction method. The paper and approach this implementation is based on.

**Links**: [Project overview](../root/README.md_docs.md)

### columns
**Description**: DataFrame attribute/parameter specifying column names. Used when creating DataFrames and accessing column lists.

**Links**: [Data processing](2D_CNNpred.py_docs.md#data-warehouse-construction-lines-62-117)

### compile
**Description**: Keras model method that configures the model for training with optimizer, loss function, and metrics.

**Links**: [Model compilation](2D_CNNpred.py_docs.md#model-training-lines-170-219)

### concatenate
**Description**: NumPy function used to join data arrays along an axis (not used in 2D version, but present in concept).

**Links**: [Data warehouse construction](2D_CNNpred.py_docs.md#data-warehouse-construction-lines-62-117)

### Conv2D
**Description**: Keras 2D convolutional layer. Three instances used in the model architecture to extract spatial-temporal patterns.

**Links**: [Model architecture](2D_CNNpred.py_docs.md#model-training-lines-170-219)

### costruct_data_warehouse
**Description**: Main data preprocessing function (note: typo in name, should be 'construct'). Loads, processes, and organizes all stock data.

**Links**: [Function documentation](2D_CNNpred.py_docs.md#data-warehouse-construction-lines-62-117)

### CSV
**Description**: Comma-Separated Values file format. All stock data is stored in CSV files in the Dataset/ folder.

**Links**: [Data loading](2D_CNNpred.py_docs.md#data-loading-lines-54-59)

### custom_objects
**Description**: Parameter for load_model() that provides custom layers/metrics not built into Keras. Used to load f1 metric.

**Links**: [Model loading](2D_CNNpred.py_docs.md#model-training-lines-170-219)

## D

### data
**Description**: Generic variable name used throughout for storing DataFrame or array data at various processing stages.

**Links**: Multiple locations throughout documentation

### DataFrame
**Description**: Pandas data structure for 2D tabular data. Primary structure for data manipulation before converting to NumPy arrays.

**Links**: [Data processing](2D_CNNpred.py_docs.md#data-warehouse-construction-lines-62-117)

### data_warehouse
**Description**: Dictionary storing processed data for all stocks. Keys are stock names, values are lists containing [train_data, train_target, test_data, test_target, valid_data, valid_target].

**Links**: [Data warehouse structure](2D_CNNpred.py_docs.md#data-warehouse-construction-lines-62-117)

### Date
**Description**: Column name in CSV files representing the date of each observation. Used as DataFrame index.

**Links**: [Data loading](2D_CNNpred.py_docs.md#data-loading-lines-54-59)

### Dense
**Description**: Keras fully-connected layer. One instance used as output layer with sigmoid activation.

**Links**: [Model architecture](2D_CNNpred.py_docs.md#model-training-lines-170-219)

### df_name
**Description**: Variable storing the stock name extracted from the 'Name' column in CSV.

**Links**: [Data warehouse construction](2D_CNNpred.py_docs.md#data-warehouse-construction-lines-62-117)

### df_raw
**Description**: Variable storing raw DataFrame immediately after loading from CSV.

**Links**: [Data loading](2D_CNNpred.py_docs.md#data-loading-lines-54-59)

### DJI
**Description**: Dow Jones Industrial Average index. One of the five stock indices used in the dataset.

**Links**: [Dataset files](../Dataset/Processed_DJI.csv_docs.md)

### drop
**Description**: Dropout rate hyperparameter (0.1 = 10%). Used to prevent overfitting.

**Links**: [Model training](2D_CNNpred.py_docs.md#model-training-lines-170-219)

### Dropout
**Description**: Keras regularization layer that randomly sets input units to 0 during training to prevent overfitting.

**Links**: [Model architecture](2D_CNNpred.py_docs.md#model-training-lines-170-219)

## E

### epochs
**Description**: Number of complete passes through training data. Set to 200 in this implementation.

**Links**: [Model training](2D_CNNpred.py_docs.md#model-training-lines-170-219)

### epsilon
**Description**: Keras backend function returning a small constant (typically 1e-7) to prevent division by zero.

**Links**: [F1 metric](2D_CNNpred.py_docs.md#custom-metrics-lines-17-51)

## F

### f1
**Description**: Custom F1-score metric function compatible with Keras. Computes averaged F1 for positive and negative classes.

**Links**: [Function documentation](2D_CNNpred.py_docs.md#custom-metrics-lines-17-51)

### f1_score
**Description**: Scikit-learn function for computing F1-score. Used during final model evaluation.

**Links**: [Model evaluation](2D_CNNpred.py_docs.md#model-evaluation-lines-161-167)

### features
**Description**: Input variables used for prediction. Dataset includes ~82 features (technical indicators, commodities, indices, etc.).

**Links**: [Data description](2D_CNNpred.py_docs.md#sequence-creation-lines-120-158)

### filepath
**Description**: Variable storing the full path to saved model file.

**Links**: [Model saving](2D_CNNpred.py_docs.md#model-training-lines-170-219)

### fillna
**Description**: Pandas method to fill missing values. Used to replace NaN with 0.

**Links**: [Data preprocessing](2D_CNNpred.py_docs.md#data-warehouse-construction-lines-62-117)

### fit
**Description**: Keras model method that trains the model on data for specified number of epochs.

**Links**: [Model training](2D_CNNpred.py_docs.md#model-training-lines-170-219)

### Flatten
**Description**: Keras layer that flattens multi-dimensional input into 1D vector for dense layer.

**Links**: [Model architecture](2D_CNNpred.py_docs.md#model-training-lines-170-219)

### format
**Description**: String method used to construct filenames with hyperparameter values.

**Links**: [Model naming](2D_CNNpred.py_docs.md#model-training-lines-170-219)

## G

### global
**Description**: Python keyword declaring variables have global scope. Used extensively in this script for shared state.

**Links**: [Global variables](2D_CNNpred.py_docs.md#global-configuration-lines-267-290)

## H

### h5
**Description**: HDF5 file format used by Keras to save models. Contains architecture, weights, and training configuration.

**Links**: [Model persistence](2D_CNNpred.py_docs.md#model-training-lines-170-219)

### hyperparameters
**Description**: Configuration values that control model architecture and training process (epochs, dropout, filters, etc.).

**Links**: [Training configuration](2D_CNNpred.py_docs.md#model-training-lines-170-219)

## I

### index
**Description**: Variable used in loops for iteration; also refers to DataFrame index (row labels).

**Links**: Multiple locations

### index_col
**Description**: Parameter for pd.read_csv() specifying which column to use as DataFrame index.

**Links**: [Data loading](2D_CNNpred.py_docs.md#data-loading-lines-54-59)

### input_shape
**Description**: Tuple specifying the shape of input data for first layer. Set to (seq_len, number_feature, 1).

**Links**: [Model architecture](2D_CNNpred.py_docs.md#model-training-lines-170-219)

### IOError
**Description**: Exception type for input/output errors. Caught when file reading fails.

**Links**: [Error handling](2D_CNNpred.py_docs.md#data-loading-lines-54-59)

### is_file
**Description**: Path method checking if file exists. Used to determine whether to train new model or load existing.

**Links**: [Model loading logic](2D_CNNpred.py_docs.md#model-training-lines-170-219)

### iterate_no
**Description**: Number of training iterations to run with different random initializations. Set to 4 (runs 1-3).

**Links**: [Execution loop](2D_CNNpred.py_docs.md#main-execution-loop-lines-249-264)

## J

### join
**Description**: os.path.join() function for constructing file paths in OS-independent way.

**Links**: [Path construction](2D_CNNpred.py_docs.md#global-configuration-lines-267-290)

## K

### K
**Description**: Alias for Keras backend module, provides tensor operations.

**Links**: [Backend operations](2D_CNNpred.py_docs.md#custom-metrics-lines-17-51)

### keras
**Description**: High-level neural networks API. Used via TensorFlow.keras in this implementation.

**Links**: [Import statements](2D_CNNpred.py_docs.md#import-dependencies)

### kernel
**Description**: Filter/window size for convolutional operations. Uses (1, num_features) and (3, 1) in this model.

**Links**: [Model architecture](2D_CNNpred.py_docs.md#model-training-lines-170-219)

## L

### layers
**Description**: Keras module containing layer classes (Conv2D, Dense, Dropout, etc.).

**Links**: [Import statements](2D_CNNpred.py_docs.md#import-dependencies)

### listdir
**Description**: os function returning list of files in directory. Used to get all CSV files from Dataset/.

**Links**: [File discovery](2D_CNNpred.py_docs.md#global-configuration-lines-267-290)

### load_data
**Description**: Custom function to load CSV file into pandas DataFrame with date indexing.

**Links**: [Function documentation](2D_CNNpred.py_docs.md#data-loading-lines-54-59)

### load_model
**Description**: Keras function to load saved model from .h5 file, including architecture, weights, and compilation config.

**Links**: [Model loading](2D_CNNpred.py_docs.md#model-training-lines-170-219)

### loss
**Description**: Loss function used for optimization. Set to 'mae' (Mean Absolute Error) for this task.

**Links**: [Model compilation](2D_CNNpred.py_docs.md#model-training-lines-170-219)

## M

### mae
**Description**: Mean Absolute Error metric, imported from sklearn. Used as loss function and evaluation metric.

**Links**: [Metrics](2D_CNNpred.py_docs.md#import-dependencies)

### max
**Description**: Pandas method to compute maximum value. Used to get best F1-score across iterations.

**Links**: [Results aggregation](2D_CNNpred.py_docs.md#main-execution-loop-lines-249-264)

### MaxPool2D
**Description**: Keras layer performing 2D max pooling. Two instances used with pool_size=(2,1) to downsample temporal dimension.

**Links**: [Model architecture](2D_CNNpred.py_docs.md#model-training-lines-170-219)

### mean
**Description**: Pandas method to compute average. Used to get average F1-score across iterations.

**Links**: [Results aggregation](2D_CNNpred.py_docs.md#main-execution-loop-lines-249-264)

### mean_absolute_error
**Description**: Scikit-learn metric measuring average magnitude of errors. Aliased as 'mae'.

**Links**: [Import statements](2D_CNNpred.py_docs.md#import-dependencies)

### metrics
**Description**: List of metrics to track during training. Set to ['acc', f1].

**Links**: [Model compilation](2D_CNNpred.py_docs.md#model-training-lines-170-219)

### model
**Description**: Variable holding Keras Sequential model instance.

**Links**: [Model creation](2D_CNNpred.py_docs.md#model-training-lines-170-219)

### ModelCheckpoint
**Description**: Keras callback that saves model at specified intervals based on monitored metric.

**Links**: [Callbacks](2D_CNNpred.py_docs.md#model-training-lines-170-219)

### monitor
**Description**: ModelCheckpoint parameter specifying which metric to track ('val_f1').

**Links**: [Model checkpointing](2D_CNNpred.py_docs.md#model-training-lines-170-219)

### moving_average_day
**Description**: Global variable (unused in current implementation, set to 0).

**Links**: [Global configuration](2D_CNNpred.py_docs.md#global-configuration-lines-267-290)

## N

### Name
**Description**: Column in CSV files containing the stock/index identifier (DJI, NASDAQ, etc.).

**Links**: [Data processing](2D_CNNpred.py_docs.md#data-warehouse-construction-lines-62-117)

### NASDAQ
**Description**: NASDAQ Composite index, one of five indices in dataset.

**Links**: [Dataset files](../Dataset/Processed_NASDAQ.csv_docs.md)

### np
**Description**: Alias for NumPy library, used for numerical operations.

**Links**: [Import statements](2D_CNNpred.py_docs.md#import-dependencies)

### number_feature
**Description**: Global variable storing count of features in dataset (~82).

**Links**: [Global configuration](2D_CNNpred.py_docs.md#global-configuration-lines-267-290)

### number_filter
**Description**: List containing number of filters for each convolutional layer [8, 8, 8].

**Links**: [Model architecture](2D_CNNpred.py_docs.md#model-training-lines-170-219)

### number_of_stocks
**Description**: Global counter for number of stock indices loaded.

**Links**: [Global configuration](2D_CNNpred.py_docs.md#global-configuration-lines-267-290)

### numpy
**Description**: Fundamental package for numerical computing in Python. Used for array operations.

**Links**: [Import statements](2D_CNNpred.py_docs.md#import-dependencies)

## O

### ones_like
**Description**: Keras backend function creating tensor of ones with same shape as input. Used for negative class calculations.

**Links**: [F1 metric](2D_CNNpred.py_docs.md#custom-metrics-lines-17-51)

### optimizer
**Description**: Algorithm for updating model weights. Set to 'Adam'.

**Links**: [Model compilation](2D_CNNpred.py_docs.md#model-training-lines-170-219)

### order_stocks
**Description**: Global list storing names of stocks in order they were loaded.

**Links**: [Global configuration](2D_CNNpred.py_docs.md#global-configuration-lines-267-290)

### os
**Description**: Python operating system interface module. Used for file operations.

**Links**: [Import statements](2D_CNNpred.py_docs.md#import-dependencies)

### overall_results
**Description**: Variable storing raw model predictions (sigmoid outputs before thresholding).

**Links**: [Prediction evaluation](2D_CNNpred.py_docs.md#model-evaluation-lines-161-167)

## P

### pandas
**Description**: Data manipulation library. Primary tool for loading and processing CSV data.

**Links**: [Import statements](2D_CNNpred.py_docs.md#import-dependencies)

### Path
**Description**: pathlib2 class for object-oriented file path operations.

**Links**: [Import statements](2D_CNNpred.py_docs.md#import-dependencies)

### pd
**Description**: Standard alias for pandas library.

**Links**: [Import statements](2D_CNNpred.py_docs.md#import-dependencies)

### pool_size
**Description**: MaxPool2D parameter specifying pooling window size. Set to (2,1) for temporal downsampling.

**Links**: [Model architecture](2D_CNNpred.py_docs.md#model-training-lines-170-219)

### precision
**Description**: Metric measuring proportion of positive predictions that are correct. Nested function in f1().

**Links**: [F1 metric](2D_CNNpred.py_docs.md#custom-metrics-lines-17-51)

### predict
**Description**: Keras model method that generates predictions for input samples.

**Links**: [Prediction](2D_CNNpred.py_docs.md#model-evaluation-lines-161-167)

### predict_day
**Description**: Global variable specifying how many days ahead to predict (1 day).

**Links**: [Global configuration](2D_CNNpred.py_docs.md#global-configuration-lines-267-290)

### prediction
**Description**: Function that runs model predictions on all stocks and collects F1-scores.

**Links**: [Function documentation](2D_CNNpred.py_docs.md#prediction-pipeline-lines-222-246)

### preprocessing
**Description**: sklearn module for data preprocessing. Uses scale() for normalization.

**Links**: [Import statements](2D_CNNpred.py_docs.md#import-dependencies)

### print
**Description**: Python built-in function for console output. Used for progress logging.

**Links**: Multiple locations

## R

### range
**Description**: Python built-in for generating integer sequences. Used in loops.

**Links**: Multiple locations

### read_csv
**Description**: Pandas function to load CSV files into DataFrame.

**Links**: [Data loading](2D_CNNpred.py_docs.md#data-loading-lines-54-59)

### recall
**Description**: Metric measuring proportion of actual positives correctly identified. Nested function in f1().

**Links**: [F1 metric](2D_CNNpred.py_docs.md#custom-metrics-lines-17-51)

### relu
**Description**: Rectified Linear Unit activation function. Used in all convolutional layers.

**Links**: [Model architecture](2D_CNNpred.py_docs.md#model-training-lines-170-219)

### reshape
**Description**: NumPy method to change array dimensions without copying data. Used to add channel dimension for CNN.

**Links**: [Data reshaping](2D_CNNpred.py_docs.md#sequence-creation-lines-120-158)

### results
**Description**: DataFrame storing aggregated performance metrics across iterations.

**Links**: [Results aggregation](2D_CNNpred.py_docs.md#main-execution-loop-lines-249-264)

### round
**Description**: Keras backend function for rounding values. Used in precision/recall calculations.

**Links**: [F1 metric](2D_CNNpred.py_docs.md#custom-metrics-lines-17-51)

### run_cnn_ann
**Description**: Main orchestration function that runs multiple training iterations and aggregates results.

**Links**: [Function documentation](2D_CNNpred.py_docs.md#main-execution-loop-lines-249-264)

### RUSSELL
**Description**: Russell index, one of five indices in dataset.

**Links**: [Dataset files](../Dataset/Processed_RUSSELL.csv_docs.md)

## S

### samples_in_each_stock
**Description**: Global variable storing number of data points per stock.

**Links**: [Global configuration](2D_CNNpred.py_docs.md#global-configuration-lines-267-290)

### save_best_only
**Description**: ModelCheckpoint parameter (True) ensuring only improvements are saved.

**Links**: [Model checkpointing](2D_CNNpred.py_docs.md#model-training-lines-170-219)

### scale
**Description**: Sklearn function for standardizing features (zero mean, unit variance).

**Links**: [Data normalization](2D_CNNpred.py_docs.md#data-warehouse-construction-lines-62-117)

### scikit-learn
**Description**: Machine learning library providing preprocessing and metrics.

**Links**: [Import statements](2D_CNNpred.py_docs.md#import-dependencies)

### seq_len
**Description**: Sequence length (time window size) for input data. Set to 60 days.

**Links**: [Global configuration](2D_CNNpred.py_docs.md#global-configuration-lines-267-290)

### Sequential
**Description**: Keras model type where layers are stacked linearly.

**Links**: [Model creation](2D_CNNpred.py_docs.md#model-training-lines-170-219)

### seque_len
**Description**: Parameter name (alternate spelling of seq_len) in sequence functions.

**Links**: [Sequence functions](2D_CNNpred.py_docs.md#sequence-creation-lines-120-158)

### shape
**Description**: NumPy array attribute returning dimensions tuple.

**Links**: Multiple locations

### sigmoid
**Description**: Activation function outputting values between 0 and 1. Used in output layer for binary classification.

**Links**: [Model architecture](2D_CNNpred.py_docs.md#model-training-lines-170-219)

### sklearn
**Description**: Abbreviation for scikit-learn library.

**Links**: [Import statements](2D_CNNpred.py_docs.md#import-dependencies)

### sklearn_acc
**Description**: Function computing MAE, accuracy, and F1-score using sklearn metrics.

**Links**: [Function documentation](2D_CNNpred.py_docs.md#model-evaluation-lines-161-167)

### S&P
**Description**: S&P index, one of five indices in dataset.

**Links**: [Dataset files](../Dataset/Processed_SP.csv_docs.md)

### std
**Description**: Pandas method computing standard deviation. Used to measure variation in results across iterations.

**Links**: [Results aggregation](2D_CNNpred.py_docs.md#main-execution-loop-lines-249-264)

### stock
**Description**: Financial security representing ownership. Five stock indices used in this project.

**Links**: [Project overview](2D_CNNpred.py_docs.md#high-level-overview)

### sum
**Description**: Keras backend function for tensor summation. Used in precision/recall calculations.

**Links**: [F1 metric](2D_CNNpred.py_docs.md#custom-metrics-lines-17-51)

## T

### target
**Description**: Variable storing prediction labels (0=decrease, 1=increase).

**Links**: [Target creation](2D_CNNpred.py_docs.md#data-warehouse-construction-lines-62-117)

### tensor
**Description**: Multi-dimensional array in deep learning frameworks.

**Links**: [Backend operations](2D_CNNpred.py_docs.md#custom-metrics-lines-17-51)

### tensorflow
**Description**: Open-source machine learning framework. Backend for Keras.

**Links**: [Import statements](2D_CNNpred.py_docs.md#import-dependencies)

### test_data
**Description**: Data held out for final evaluation (dates >= 2016-04-21).

**Links**: [Data splits](2D_CNNpred.py_docs.md#data-warehouse-construction-lines-62-117)

### test_pred
**Description**: Thresholded predictions (0 or 1) for test set.

**Links**: [Model evaluation](2D_CNNpred.py_docs.md#model-evaluation-lines-161-167)

### test_target
**Description**: Ground truth labels for test set.

**Links**: [Data splits](2D_CNNpred.py_docs.md#data-warehouse-construction-lines-62-117)

### to_csv
**Description**: Pandas method to write DataFrame to CSV file.

**Links**: [Results saving](2D_CNNpred.py_docs.md#main-execution-loop-lines-249-264)

### tottal_train_data
**Description**: Variable accumulating training data from all stocks (note typo: 'tottal').

**Links**: [Sequence creation](2D_CNNpred.py_docs.md#sequence-creation-lines-120-158)

### train
**Description**: Function that builds, trains, or loads 2D CNN model.

**Links**: [Function documentation](2D_CNNpred.py_docs.md#model-training-lines-170-219)

### train_data
**Description**: Data used for training the model (dates < 2016-04-21, first 75%).

**Links**: [Data splits](2D_CNNpred.py_docs.md#data-warehouse-construction-lines-62-117)

### train_file_names
**Description**: List of CSV filenames in Dataset/ directory.

**Links**: [File loading](2D_CNNpred.py_docs.md#global-configuration-lines-267-290)

### TRAIN_ROOT_PATH
**Description**: Path to directory containing training CSV files (Dataset/).

**Links**: [Global configuration](2D_CNNpred.py_docs.md#global-configuration-lines-267-290)

### train_target
**Description**: Labels for training data.

**Links**: [Data splits](2D_CNNpred.py_docs.md#data-warehouse-construction-lines-62-117)

### true_positives
**Description**: Count of correctly predicted positive examples. Used in precision/recall.

**Links**: [F1 metric](2D_CNNpred.py_docs.md#custom-metrics-lines-17-51)

## U

### universe
**Description**: Concept: the set of all stocks being analyzed (5 indices).

**Links**: [Data warehouse](2D_CNNpred.py_docs.md#data-warehouse-construction-lines-62-117)

## V

### val_f1
**Description**: Validation F1-score metric name monitored by ModelCheckpoint.

**Links**: [Model checkpointing](2D_CNNpred.py_docs.md#model-training-lines-170-219)

### valid_data
**Description**: Data used for validation during training (last 25% of training period).

**Links**: [Data splits](2D_CNNpred.py_docs.md#data-warehouse-construction-lines-62-117)

### validation_data
**Description**: Parameter for model.fit() providing data for validation metrics.

**Links**: [Model training](2D_CNNpred.py_docs.md#model-training-lines-170-219)

### valid_target
**Description**: Labels for validation data.

**Links**: [Data splits](2D_CNNpred.py_docs.md#data-warehouse-construction-lines-62-117)

### value
**Description**: Variable in loops iterating over dictionary values.

**Links**: [Data warehouse iteration](2D_CNNpred.py_docs.md#prediction-pipeline-lines-222-246)

### ValueError
**Description**: Exception type caught when data loading fails.

**Links**: [Error handling](2D_CNNpred.py_docs.md#data-warehouse-construction-lines-62-117)

### values
**Description**: Pandas DataFrame attribute returning underlying NumPy array.

**Links**: [Data conversion](2D_CNNpred.py_docs.md#data-warehouse-construction-lines-62-117)

### verbose
**Description**: Parameter controlling output verbosity during training (0=silent, 1=progress bar).

**Links**: [Model training](2D_CNNpred.py_docs.md#model-training-lines-170-219)

## W

### warehouse
**Description**: Design pattern: centralized data repository (data_warehouse dictionary).

**Links**: [Data warehouse construction](2D_CNNpred.py_docs.md#data-warehouse-construction-lines-62-117)

### window
**Description**: Concept: sliding time window of seq_len days used as input.

**Links**: [Sequence creation](2D_CNNpred.py_docs.md#sequence-creation-lines-120-158)

## Y

### y_pred
**Description**: Parameter name for predicted values in metric functions.

**Links**: [F1 metric](2D_CNNpred.py_docs.md#custom-metrics-lines-17-51)

### y_true
**Description**: Parameter name for ground truth values in metric functions.

**Links**: [F1 metric](2D_CNNpred.py_docs.md#custom-metrics-lines-17-51)

## Numbers

### 0.1
**Description**: Dropout rate (10%) used for regularization.

**Links**: [Hyperparameters](2D_CNNpred.py_docs.md#model-training-lines-170-219)

### 0.5
**Description**: Threshold for converting sigmoid probabilities to binary predictions.

**Links**: [Model evaluation](2D_CNNpred.py_docs.md#model-evaluation-lines-161-167)

### 0.75
**Description**: Training data proportion (75% train, 25% validation).

**Links**: [Data splits](2D_CNNpred.py_docs.md#data-warehouse-construction-lines-62-117)

### 1
**Description**: Binary label for price increase; also channel dimension in input shape.

**Links**: Multiple locations

### 8
**Description**: Number of filters in each convolutional layer.

**Links**: [Model architecture](2D_CNNpred.py_docs.md#model-training-lines-170-219)

### 60
**Description**: Sequence length in days (time window size).

**Links**: [Global configuration](2D_CNNpred.py_docs.md#global-configuration-lines-267-290)

### 128
**Description**: Batch size for training.

**Links**: [Model training](2D_CNNpred.py_docs.md#model-training-lines-170-219)

### 200
**Description**: Number of training epochs; also number of days removed from start (MA feature requirement).

**Links**: [Training configuration](2D_CNNpred.py_docs.md#model-training-lines-170-219)

### 2016-04-21
**Description**: Date cutoff for train/test split.

**Links**: [Data splits](2D_CNNpred.py_docs.md#data-warehouse-construction-lines-62-117)

## Total Keywords: 247

**Coverage**: Functions, classes, variables, hyperparameters, libraries, concepts, and constants.
