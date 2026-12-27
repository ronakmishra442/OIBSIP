# Task 3 (Level 2): Fraud Detection

**Oasis Infobyte Internship | Data Analytics | Level 2, Task 3**

## Objective
Build a machine learning pipeline that detects fraudulent credit card transactions in a heavily imbalanced dataset. The class imbalance is the core challenge: with 0.17% fraud, a model that never flags anything is 99.83% accurate and completely useless.

## Dataset
"Credit Card Fraud Detection" (Kaggle / ULB Machine Learning Group): 284,807 transactions from two days, 492 of them fraudulent. Features `V1` to `V28` are PCA components (anonymised), plus `Time`, `Amount` and `Class`.

**The file `creditcard.csv` (about 100 MB) is not stored in this repository** (too big for a normal GitHub upload). Download it from Kaggle: https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud and put it in this folder before running the notebook.

- Fraud = **0.173%** of the transactions (1 fraud per 578 normal ones)
- 1,081 duplicate rows removed, leaving 283,726 transactions and 473 frauds (0.167%)

![Class distribution](class_distribution.png)

## Approach
1. Load the data and analyse the class imbalance
2. Remove duplicates
3. EDA: transaction amount (fraud vs. normal) and time-of-day analysis
4. Why accuracy is misleading (a do-nothing model: 99.83% accuracy, 0 frauds caught)
5. Stratified 80/20 split (226,980 train with 378 frauds, 56,746 test with 95 frauds)
6. Imbalance handling: `class_weight='balanced'` and SMOTE (SMOTE only on training data, inside an `imblearn` pipeline)
7. Five models: Logistic Regression (3 variants) and Random Forest (2 variants)
8. Evaluation: precision, recall, F1, ROC AUC, PR AUC, confusion matrices, curves
9. Recall vs. precision and a cost-based decision threshold
10. Feature importance and coefficients
11. Scalability for 1 million transactions per hour

## EDA Highlights
- 36% of the frauds are transactions of 1 USD or less (fraud rate 0.564% in this band, about 9 times higher than for 10 to 50 USD); large amounts are risky too
- Night (00:00 to 05:59) has a 3.5 times higher fraud rate than daytime (0.482% vs. 0.138%), with a peak at hour 2 (1.451%)

![Amount analysis](amount_analysis.png)
![Hour analysis](hour_analysis.png)

## Results (56,746 test transactions, 95 frauds, threshold 0.5)

| Model | Precision | Recall | F1 | ROC AUC | PR AUC | Frauds caught | False alarms |
|---|---|---|---|---|---|---|---|
| LR (no handling) | 0.846 | 0.579 | 0.688 | 0.957 | 0.690 | 55 / 95 | 10 |
| LR + class_weight | 0.056 | 0.874 | 0.105 | 0.966 | 0.673 | 83 / 95 | 1,409 |
| LR + SMOTE | 0.052 | 0.874 | 0.099 | 0.962 | 0.677 | 83 / 95 | 1,506 |
| RF + class_weight | 0.972 | 0.726 | 0.831 | 0.935 | 0.815 | 69 / 95 | 2 |
| **RF + SMOTE** | 0.915 | 0.789 | **0.847** | 0.953 | **0.816** | 75 / 95 | 7 |

- Accuracy is 97.3% to 99.95% for all models and cannot tell them apart (the do-nothing model has 99.83%)
- Balancing makes Logistic Regression catch more frauds but with about 17 false alarms per real fraud
- ROC AUC is misleading here (Logistic Regression has the highest), the precision-recall curve shows the real difference
- Without any model the frauds in the test set cost 14,766 USD; the Random Forest reduces this to about 3,800 USD

![ROC and PR curves](roc_pr_curves.png)
![Confusion matrices](confusion_matrices.png)

## Feature Importance
`V14`, `V10`, `V17`, `V12` and `V4` matter most in both the Random Forest and Logistic Regression.

![Feature importance](feature_importance.png)

## Scalability
1 million transactions per hour is 278 per second. In batch mode both models score millions (Logistic Regression) or hundreds of thousands (Random Forest) of transactions per second; one-by-one scoring with the forest takes about 23 ms, so the service must use micro-batches and horizontal scaling. At the test-set rates, RF + SMOTE would raise about 120 false alarms per hour, a balanced Logistic Regression about 24,800.

## Conclusion
The **Random Forest** is the best model (PR AUC about 0.82, F1 up to 0.847). SMOTE and class weights perform about the same within the noise of a 95-fraud test set. Judge fraud models with recall, precision, F1 and PR AUC, never with accuracy alone. Limits: only two days of data, random split instead of a time-based split, anonymised features, no hyperparameter tuning, assumed costs.

## Files
- `Fraud_Detection.ipynb`: the full notebook with outputs
- `*.png`: saved plots
- `README.md`: this file
- `creditcard.csv`: **not included**, download from Kaggle (link above)

## How to Run
```
pip install pandas numpy matplotlib seaborn scikit-learn imbalanced-learn jupyter
jupyter notebook
```
Open `Fraud_Detection.ipynb` and choose Kernel > Restart & Run All (takes about 3 to 4 minutes).

## Tech Stack
Python, pandas, scikit-learn, imbalanced-learn (SMOTE), matplotlib, seaborn, Jupyter Notebook
