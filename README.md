\# Predicting Hospital Readmission Among Diabetic Patients



\## Project Overview



The goal of this project is to predict whether a diabetic patient will be readmitted to the hospital within 30 days. We implemented and compared three supervised machine learning models to understand their performance in predicting hospital readmission.



\## Dataset



We used the Diabetes 130-US Hospitals dataset from the UCI Machine Learning Repository. The original dataset contains 101,766 hospital encounters and 50 columns.



The target variable was converted into two classes:



\- 0: No readmission within 30 days

\- 1: Readmission within 30 days



\## Data Preprocessing



The following steps were performed before training the models:



\- Handling missing values

\- Removing unnecessary columns

\- Checking for duplicate records

\- Standardizing numerical features

\- One-hot encoding categorical features

\- Splitting the dataset at the patient level to prevent data leakage

\- Handling class imbalance during model training



The dataset was divided into approximately 70% training, 15% validation, and 15% testing data.



\## Machine Learning Models



Three classification models were implemented:



\- Logistic Regression

\- Decision Tree

\- Random Forest



Hyperparameter tuning and validation were used to select model configurations before evaluating them on the test dataset.



\## Model Evaluation



All three models were evaluated using the same test dataset.



| Metric | Decision Tree | Logistic Regression | Random Forest |

|---|---:|---:|---:|

| Accuracy | 0.6609 | 0.6636 | 0.6589 |

| Precision | 0.1752 | 0.1737 | 0.1756 |

| Recall | 0.5589 | 0.5452 | 0.5655 |

| F1-score | 0.2668 | 0.2635 | 0.2679 |

| ROC-AUC | 0.6529 | 0.6597 | 0.6691 |

| Average Precision | 0.2009 | 0.2228 | 0.2105 |



\## Results and Conclusion



All three models showed similar performance. Logistic Regression achieved the highest accuracy and average precision, while Random Forest achieved slightly better precision, recall, F1-score, and ROC-AUC.



Since the dataset is imbalanced, accuracy alone is not enough to determine the best model. Random Forest showed slightly better performance in identifying actual readmission cases. However, the low precision across all three models shows that there is still room for improvement.



\## Visualizations



The project includes the following visualizations:



\- Class distribution

\- Model performance comparison

\- Confusion matrices

\- ROC curves

\- Precision-Recall curves

\- Random Forest feature importance



\## Project Structure



\- `data/` — Original and processed datasets

\- `models/` — Saved machine learning models

\- `notebook/` — Data preprocessing, model training, evaluation, and visualization notebooks

\- `requirements.txt` — Required Python libraries

\- `README.md` — Project documentation



\## Installation



The project was developed using Python 3.9.9.



Install the required libraries using:



`pip install -r requirements.txt`



JupyterLab is also required to run the notebooks.



\## Running the Project



Open JupyterLab from the project directory.



The notebooks are organized in the following order:



1\. `main.ipynb` — Data exploration and preprocessing

2\. `Logistic\_Regression.ipynb` — Logistic Regression

3\. `decision\_tree.ipynb` — Decision Tree

4\. `random\_forest.ipynb` — Random Forest

5\. `model\_comparision.ipynb` — Model evaluation and comparison

6\. `Results\_and\_Visualizations.ipynb` — Results and visualizations



The processed dataset and trained models are already included in the repository. The comparison and visualization notebooks can be run directly without retraining the models.



\## Team Members



\- Suyog Dhakal 

\- Sindhu Aryal 

\- Pramesh Maharjan 

Model evaluation, comparison, and report writing are shared responsibilities.



\## Dataset Reference



UCI Machine Learning Repository — Diabetes 130-US Hospitals for Years 1999–2008.



https://archive.ics.uci.edu/dataset/296/diabetes+130-us+hospitals+for+years+1999-2008

