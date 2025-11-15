# Root Directory - Documentation

## Purpose
The root directory contains the core implementation of CNNpred (Convolutional Neural Network-based stock market prediction) using Keras and TensorFlow.

## Key Concepts

### CNNpred Methodology
CNNpred uses deep learning to predict stock market movements by:
1. **Feature Engineering**: Combining 82 diverse variables (technical, fundamental, macro-economic)
2. **Temporal Patterns**: Using 60-day sliding windows to capture time-series patterns
3. **Convolutional Learning**: Applying CNN to extract hierarchical features
4. **Binary Classification**: Predicting up (1) or down (0) price movements

### Two Approaches

#### 2D CNN Approach (2D_CNNpred.py)
- **Architecture**: 3-layer 2D CNN processing each stock independently
- **Data Structure**: (samples, time_steps, features, 1 channel)
- **Training**: 3 iterations per stock with 200 epochs each
- **Output**: Predictions for all 5 indices
- **Advantage**: Faster training, lower memory
- **Use Case**: When stocks operate independently or resources are limited

#### 3D CNN Approach (3D_CNNpred.py)
- **Architecture**: 2D CNN with cross-stock convolutions
- **Data Structure**: (samples, stocks, time_steps, features)
- **Training**: 39 iterations with 100 epochs for single target index
- **Output**: Single index prediction using multi-stock features
- **Advantage**: Learns inter-market correlations, potentially higher accuracy
- **Use Case**: When market correlation matters and GPU memory available

## Workflow

### Data Pipeline
```
CSV Files → Load → Preprocess → Sequence → Train → Evaluate → Save Results
```

1. **Load**: Read processed CSV files from Dataset/
2. **Preprocess**:
   - Remove first 200 rows (MA feature requirement)
   - Create binary targets (price up/down)
   - Normalize features (z-score)
   - Split train/validation/test (before 2016-04-21 / after)
3. **Sequence**: Create 60-day sliding windows
4. **Train**: Fit CNN model with validation checkpointing
5. **Evaluate**: Test on holdout set
6. **Save**: Store best models and results CSV

### Model Architecture Comparison

**2D CNN:**
```
Input (60, 82, 1)
  ↓
Conv2D(8, kernel=(1, 82)) - Learn feature combinations
  ↓
Conv2D(8, kernel=(3, 1))  - Temporal patterns
  ↓ MaxPool2D
Conv2D(8, kernel=(3, 1))  - Deeper temporal patterns
  ↓ MaxPool2D
Flatten → Dropout(0.1) → Dense(1, sigmoid)
```

**3D CNN:**
```
Input (5 stocks, 60, 82)
  ↓
Conv2D(8, kernel=(1, 1)) - Point-wise feature transform
  ↓
Conv2D(8, kernel=(5, 3)) - Cross-stock + temporal (CRITICAL)
  ↓ MaxPool2D
Conv2D(8, kernel=(1, 3)) - More temporal patterns
  ↓ MaxPool2D
Flatten → Dropout(0.1) → Dense(1, sigmoid)
```

The key difference: 3D uses kernel `(5, 3)` where 5 = number of stocks, enabling cross-market learning.

## Configuration Files

### requirement.txt
Specifies exact dependency versions from early 2020. Notable packages:
- TensorFlow 2.3.0
- Keras 2.2.4 (standalone)
- Pandas 1.0.1
- NumPy 1.18.1
- scikit-learn 0.22.1

**Important**: These versions are outdated and may have security vulnerabilities. See [requirement.txt_docs.md](requirement.txt_docs.md) for upgrade recommendations.

### .gitignore
Standard Python .gitignore with one **unresolved merge conflict** (lines 87-91). Ignores:
- Python cache (__pycache__)
- Virtual environments (venv/, env/)
- IDE files (.idea, .vscode)
- Build artifacts (dist/, build/)

**Note**: Does NOT ignore .h5 model files or .DS_Store files, which may bloat repository.

## Best Practices

### Running Experiments
1. **Isolate environment**: Use virtual environment
2. **Version control**: Track hyperparameter changes
3. **Logging**: Enable TensorBoard for monitoring
4. **Checkpointing**: Ensure ModelCheckpoint saves best models
5. **Reproducibility**: Set random seeds

### Choosing Between 2D and 3D
Use **2D** when:
- Limited GPU memory (<8 GB)
- Want to predict all indices
- Need faster iteration
- Markets are weakly correlated

Use **3D** when:
- Have GPU with >16 GB memory
- Predicting single index
- Markets are strongly correlated
- Can afford longer training

### Improving Results
1. **Hyperparameter tuning**: Grid search over epochs, filters, dropout
2. **Feature selection**: Identify most important features
3. **Ensemble methods**: Average predictions across iterations
4. **Data augmentation**: Add noise, time warping
5. **Advanced architectures**: Try LSTM, Attention, Transformer
6. **Longer history**: Experiment with seq_len > 60

## Common Issues

### Memory Errors
**Problem**: OOM when training 3D CNN
**Solution**:
- Reduce batch_size from 128 to 64 or 32
- Use gradient checkpointing
- Reduce seq_len from 60 to 30

### Poor Accuracy
**Problem**: Model accuracy ~50% (random guessing)
**Solutions**:
- Check for data leakage (future information)
- Verify target creation logic
- Increase model complexity
- Add more features or longer history
- Try different train/test split dates

### Training Too Slow
**Problem**: Each epoch takes >5 minutes
**Solutions**:
- Use GPU (install tensorflow-gpu)
- Reduce number of iterations
- Use smaller dataset
- Optimize data loading (generators)

## File Dependencies

### Import Graph
```
2D_CNNpred.py → Dataset/*.csv
             → requirement.txt (packages)
             → 2D-models/ (output)

3D_CNNpred.py → Dataset/*.csv
             → requirement.txt (packages)
             → 3D-models/{index}/model/ (output)

README.md    → (documentation only)
.gitignore   → (configuration only)
```

## Related Sections
- [Dataset Documentation](../Dataset/doc.md)
- [Model Architectures](../comprehensive_book.md#model-architectures)
- [Installation Guide](../README.md)
