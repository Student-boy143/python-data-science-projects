# Project 1: Iris Flower Classification

Part of my Data Science & Machine Learning learning journey and **Oasis Infobyte Internship (OIBSIP) — Data Science** track.

## Problem Statement
Predict the species of an iris flower (*setosa*, *versicolor*, or *virginica*) using four numeric measurements:
- `sepal length (cm)`
- `sepal width (cm)`
- `petal length (cm)`
- `petal width (cm)`

## Dataset Overview
- **Source:** `sklearn.datasets.load_iris()` (150 observations, 4 numeric features, 3 balanced classes of 50 samples each)[cite: 1].
- **Missing Values:** None[cite: 1].

## Workflow & Key Steps
1. **Exploratory Data Analysis (`01_iris_exploration.ipynb`):** Inspected dataset structure, summary statistics, class balance, feature histograms, and species-wise scatter plots[cite: 1, 2, 3].
2. **Data Split & Preprocessing:** Separated features (`X`) and target (`y`), created an 80/20 stratified train-test split (`120` train, `30` test), and applied `StandardScaler` (fit on `X_train` only, then transformed `X_test`) for KNN[cite: 5].
3. **Model Building & Evaluation:** Trained and evaluated **Logistic Regression**, **K-Nearest Neighbors (KNN)**, and **Decision Tree** using accuracy, confusion matrices, and classification reports (precision, recall, F1-score).

## Results (Test Set: 30 Samples)

| Model | Test Accuracy | Correct / Total | Misclassifications |
| :--- | :---: | :---: | :--- |
| Logistic Regression | `96.67%` | `29 / 30` | 1 *versicolor* predicted as *virginica* |
| KNN (`k=5`, scaled) | `93.33%` | `28 / 30` | 2 *virginica* predicted as *versicolor* |
| Decision Tree | `93.33%` | `28 / 30` | 1 *versicolor* as *virginica*, 1 *virginica* as *versicolor* |

## Key Learnings
- *Setosa* is clearly separated by petal dimensions, whereas *versicolor* and *virginica* overlap slightly, explaining why boundary errors occur between those two classes[cite: 2].
- Fitting preprocessors like `StandardScaler` strictly on training data prevents test-set data leakage.
- Confusion matrices and precision/recall/F1 metrics reveal *which* classes are confused rather than relying on a single accuracy number alone.