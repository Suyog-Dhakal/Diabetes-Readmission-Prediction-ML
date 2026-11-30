# Predicting Hospital Readmission Among Diabetic Patients

## Project Overview

The goal of this project is to predict whether a diabetic patient will be readmitted to the hospital within 30 days. Three supervised machine learning models were implemented and compared to evaluate their performance.

## Dataset

We used the Diabetes 130-US Hospitals dataset from the UCI Machine Learning Repository. The original dataset contains 101,766 hospital encounters and 50 columns.

The target variable was converted into two classes:

- **0:** No readmission within 30 days
- **1:** Readmission within 30 days

## Data Preprocessing

- Handling missing values
- Removing unnecessary columns
- Checking for duplicate records
- Standardizing numerical features
- One-hot encoding categorical features
- Patient-level splitting to prevent data leakage
- Handling class imbalance during model training

### Dataset Split

| Dataset | Percentage | Samples |
|---|---:|---:|
| Training | 70% | 71,520 |
| Validation | 15% | 15,027 |
| Testing | 15% | 15,219 |

## Machine Learning Models

- Logistic Regression
- Decision Tree
- Random Forest

## Model Evaluation and Comparison

All three models were evaluated using the same test dataset.

| Metric | Decision Tree | Logistic Regression | Random Forest |
|---|---:|---:|---:|
| Accuracy | 0.6609 | **0.6636** | 0.6589 |
| Precision | 0.1752 | 0.1737 | **0.1756** |
| Recall | 0.5589 | 0.5452 | **0.5655** |
| F1-score | 0.2668 | 0.2635 | **0.2679** |
| ROC-AUC | 0.6529 | 0.6597 | **0.6691** |
| Average Precision | 0.2009 | **0.2228** | 0.2105 |

## Results and Conclusion

All three models showed similar performance. Logistic Regression achieved the highest accuracy and average precision, while Random Forest achieved slightly better precision, recall, F1-score, and ROC-AUC.

Since the dataset is imbalanced, accuracy alone is not enough to determine the best model. Random Forest showed slightly better performance in identifying actual readmission cases. However, the low precision across all three models shows that there is still room for improvement.

## Visualizations

The project includes the following visualizations:

- Class distribution
- Model performance comparison
- Confusion matrices
- ROC curves
- Precision-Recall curves
- Random Forest feature importance

## Project Structure

```
Diabetes-Readmission-Prediction-ML/
|
|-- data/
|   |-- IDS_mapping.csv
|   |-- diabetic_data.csv
|   |-- processed/
|       |-- model_data.joblib
|
|-- models/
|   |-- decision_tree.joblib
|   |-- logistic_regression.joblib
|   |-- random_forest.joblib
|
|-- notebook/
|   |-- main.ipynb
|   |-- Logistic_Regression.ipynb
|   |-- decision_tree.ipynb
|   |-- random_forest.ipynb
|   |-- model_comparision.ipynb
|   |-- Results_and_Visualizations.ipynb
|
|-- .gitignore
|-- README.md
|-- requirements.txt
```

## Installation

The project was developed using Python 3.9.9.

Install the required libraries:

```bash
pip install -r requirements.txt
```

Install JupyterLab if it is not already installed:

```bash
pip install jupyterlab
```

Launch JupyterLab:

```bash
jupyter lab
```

## Running the Project

The notebooks are organized in the following order:

1. `main.ipynb` - Data exploration and preprocessing
2. `Logistic_Regression.ipynb` - Logistic Regression
3. `decision_tree.ipynb` - Decision Tree
4. `random_forest.ipynb` - Random Forest
5. `model_comparision.ipynb` - Model evaluation and comparison
6. `Results_and_Visualizations.ipynb` - Results and visualizations

The processed dataset and trained models are already included in the repository. The comparison and visualization notebooks can be run directly without retraining the models.

## Team Members

- Pramesh Maharjan
- Sindhu Aryal
- Suyog Dhakal


## Dataset Reference

[Diabetes 130-US Hospitals for Years 1999-2008 - UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/296/diabetes+130-us+hospitals+for+years+1999-2008)
