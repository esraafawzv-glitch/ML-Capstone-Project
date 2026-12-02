# Machine Learning Capstone Project — Heart Disease Dataset

## Overview
This project demonstrates three machine-learning tasks using a heart disease dataset:
- **Regression:** Linear Regression to estimate `age`.
- **Classification:** Logistic Regression to predict the `heart disease` target.
- **Clustering:** K-Means using the input features without the heart-disease label.

## Dataset
The processed dataset contains 270 records and 14 original columns. The uploaded notebook does not specify the original dataset source; add the source URL here if required by the course.

Target mapping used in classification:
- `1` = No Disease
- `2` = Disease

## Workflow
1. Load and inspect the CSV dataset.
2. Explore the target distribution and feature correlations.
3. Remove duplicate rows and fill missing numerical values with column medians.
4. Split regression and classification data into training and testing sets (80/20).
5. Apply `StandardScaler`.
6. Train and evaluate Linear Regression, Logistic Regression and K-Means.
7. Save plots, model metrics and clustered data in `results/`.

## Results

| Task | Metric | Result |
|---|---:|---:|
| Linear Regression | MSE | 66.1156 |
| Linear Regression | RMSE | 8.1312 |
| Linear Regression | R² | 0.1680 |
| Logistic Regression | Accuracy | 85.19% |
| Logistic Regression | Precision | 0.7857 |
| Logistic Regression | Recall | 0.9167 |
| K-Means (K=3) | Silhouette Score | 0.1276 |

## Files
- `notebooks/` — Jupyter/Colab notebook
- `results/` — evaluation CSV, clustered data and generated plots
- `project_report.pdf` — final project report

## Run
Open the notebook in Google Colab, upload the dataset CSV when prompted, and run the notebook cells.

## Links
- [Google Colab Notebook](https://colab.research.google.com/drive/1xSGJxGIMPG0rdLioBat-roTZpxLxPOhN?usp=sharing)
- [GitHub Repository](https://github.com/esraafawzv-glitch/ML-Capstone-Project.git)
- [Project Report](project_report.pdf)

## Limitations
The regression model has a relatively low R² score, and the K-Means silhouette score indicates weak cluster separation. The chosen K=3 is the value set in the submitted notebook; the Elbow curve does not show a uniquely sharp elbow. This project is educational and is not a medical diagnostic system.
