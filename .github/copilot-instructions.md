# Copilot Instructions for This Codebase

## Overview
This project is a machine learning pipeline for face recognition using PCA (Principal Component Analysis) and an Artificial Neural Network (ANN). The workspace contains:
- CSV files for training and testing data
- A hierarchical dataset of face images organized by person
- Jupyter notebooks for experimentation and model development

## Directory Structure
- `train_lyst1717074532669.csv`, `test_lyst1717074532669.csv`: Main tabular datasets for model input/output
- `dataset/dataset/faces/`: Contains subfolders for each person, each with multiple face images (JPG/JPEG)
- `dataset/dataset/Iris/`: Contains iris dataset files (not the main focus)
- Notebooks (e.g., `Untitled-1.ipynb`): Used for model prototyping and evaluation

## Key Patterns & Workflows
- **Data Loading**: Use pandas to load CSVs. Align columns between train/test using set intersection and sorting for consistent feature order.
- **Feature Engineering**: Convert all features to numeric, fill missing values with 0.
- **PCA Implementation**: Custom PCA is implemented (see notebook) instead of using scikit-learn's PCA. This includes mean-centering, covariance calculation, eigen decomposition, and projection.
- **Model Training**: Uses `sklearn.neural_network.MLPClassifier` with a single hidden layer (size 32), max 500 iterations, and a fixed random seed for reproducibility.
- **Evaluation**: Accuracy is computed for each value of k (number of principal components/eigenfaces). Results are plotted using matplotlib.
- **Best Model Selection**: The value of k with the highest accuracy is selected and reported.

## Conventions & Practices
- All data paths are absolute (Windows-style). Update paths if running on a different system.
- Feature columns are aligned by intersection and sorted order, not by position.
- PCA is implemented from scratch for educational/experimental purposes.
- Model and evaluation code is contained in Jupyter notebooks for interactive development.
- No explicit build or test scripts; run notebooks cell-by-cell for workflow.

## External Dependencies
- numpy
- pandas
- scikit-learn
- matplotlib

Install dependencies with:
```
pip install numpy pandas scikit-learn matplotlib
```

## Example: PCA + ANN Workflow
See the main notebook for this pattern:
1. Load and align data
2. Apply custom PCA
3. Project data
4. Train MLPClassifier
5. Evaluate and plot accuracy

## Recommendations for AI Agents
- When adding new models or experiments, follow the notebook's structure: data load → feature alignment → PCA → model → evaluation.
- For new datasets, mirror the folder structure under `dataset/dataset/faces/`.
- Keep all code and results in notebooks for reproducibility and clarity.
- Use absolute paths or document any path changes clearly.

---
If any section is unclear or missing important project-specific details, please provide feedback for further refinement.
