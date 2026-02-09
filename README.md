# PCA Formative Assignment: Advanced Linear Algebra

## Overview
Implementation of Principal Component Analysis (PCA) from scratch using NumPy for dimensionality reduction on population data.

## Dataset

**Draft_Population.csv** - World Bank Population Data (Africanized)

- **Records**: 271 countries/territories
- **Features**: 12 numeric year columns (1990-2022) + 4 non-numeric columns
- **Missing Values**: Present (handled via mean imputation)
- **Scale**: Population values range from thousands to billions

## Project Structure

```
PCA Assignment/
├── Draft_Population.csv          # Population dataset from World Bank
├── PCA_Formative_1.ipynb          # Main Jupyter notebook with PCA implementation
└── README.md                      # This file
```

## Requirements

**Python Libraries**: pandas, numpy, matplotlib

```bash
pip install pandas numpy matplotlib
```

## Implementation

### Task 1: PCA from Scratch (NumPy only - no sklearn)

### 1. Data Preprocessing
- Load CSV and identify non-numeric columns
- Handle missing values with mean imputation
- Result: 271 countries × 12 numeric features

### 2. Data Standardization
- Apply formula: `(X - mean) / std`
- Ensures mean = 0 and std = 1

### 3. Covariance Matrix
- Calculate 12×12 covariance matrix
- Visualize with heatmap

### 4. Eigendecomposition
- Extract eigenvalues and eigenvectors from covariance matrix

### 5. Component Selection
- Sort eigenvalues in descending order
- Calculate explained variance ratio
- Visualize: Scree plot and cumulative variance plot

### 6. Data Projection
- Project data onto selected principal components

### 7. Visualization
- Before/After PCA scatter plots (first 2 features vs first 2 PCs)
- Axes labeled correctly
- Interpretation of transformation provided

### Task 2: Dynamic Component Selection
- Automatically selects components based on 95% variance threshold
- Uses loop to find minimum components needed
- Result: 1 component selected (retains 99.89% variance)

### Task 3: Performance Benchmarking
- Times each PCA step (standardization, covariance, eigendecomposition, sorting, projection)
- Total time: ~0.004 seconds
- Includes performance breakdown visualization

## How to Run

```bash
jupyter notebook PCA_Formative_1.ipynb
```
Execute all cells sequentially from top to bottom.

## Results

- **Explained Variance**: PC1 = 99.89%, PC2 = 0.10%
- **Manual Selection**: 12 dimensions → 3 components
- **Dynamic Selection**: 12 dimensions → 1 component (95% threshold)
- **Visualizations**: Covariance heatmap, scree plot, cumulative variance plot, before/after PCA scatter plots, performance chart

---

**Author**: Jean M.  
**Date**: February, 2026  
**Course**: Advanced Linear Algebra (ML/Math)
