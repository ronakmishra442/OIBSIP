# Task 2 (Level 2): Wine Quality Prediction

**Oasis Infobyte Internship | Data Analytics | Level 2, Task 2**

## Objective
Train and compare three classification models (Random Forest, SGD Classifier and SVC) that predict the quality of a red wine from its physicochemical properties, and decide which model is the most suitable for deployment.

## Dataset
Wine Quality dataset (UCI Machine Learning Repository, also on Kaggle), red "Vinho Verde" wine: 1,599 wines, 11 chemical features (acidity, sulphates, density, alcohol, ...) and the quality score (3 to 8) given by wine experts. File: `winequality-red.csv`.

- 240 duplicate rows were removed (they leak between train and test: Random Forest accuracy 0.681 with duplicates, 0.621 without), leaving **1,359 wines**
- The scores are very imbalanced: scores 5 and 6 are 82% of the wines, the scores 3, 4 and 8 are rare

![Quality distribution](quality_distribution.png)

## Approach
1. Load the data, remove duplicates
2. EDA: distributions of all features, relation to quality, correlation heatmap
3. Class imbalance: a six-class Random Forest ignores the rare scores (macro F1 only 0.29)
4. Feature engineering: **binary target, good = score 6 or higher (52.9%), bad = 5 or lower (47.1%)**
5. Stratified 80/20 split (1,087 train / 272 test)
6. Train Random Forest, SGD Classifier and SVC (scaling for SGD and SVC)
7. Evaluation: accuracy, classification report, confusion matrix
8. Feature importance, comparison table, bonus: hyperparameter tuning with 5-fold cross-validation

![Feature distributions](feature_distributions.png)

## Correlation Heatmap
Strongest correlation with quality: `alcohol` (+0.48), `volatile acidity` (-0.40), `sulphates` (+0.25), `citric acid` (+0.23).

![Correlation heatmap](correlation_heatmap.png)

## Results (272 test wines)

| Model | Accuracy | F1 (macro) | CV accuracy (5-fold) | Accuracy after tuning | CV after tuning |
|---|---|---|---|---|---|
| Random Forest | 0.739 | 0.739 | 0.750 | **0.779** | **0.765** |
| SGD Classifier | 0.724 | 0.724 | 0.685 | 0.735 | 0.742 |
| SVC | 0.754 | 0.753 | 0.746 | 0.754 | 0.750 |

The baseline (always "good") is 52.9% accuracy.

![Model comparison](model_comparison.png)

## Confusion Matrices
![Confusion matrices](confusion_matrices.png)

## Feature Importance (Random Forest)
Alcohol (0.206), sulphates (0.124) and volatile acidity (0.107) are the most important features.

![Feature importance](feature_importance.png)

## Conclusion
The **tuned Random Forest** is the most suitable model for deployment: it has the best cross-validation and test results, needs no feature scaling, is robust against outliers, and gives feature importance and probabilities, so uncertain wines can be sent to a human tasting panel. SVC is a close alternative; SGD is the fastest but least accurate. The accuracy is limited to about 75 to 78% because the expert scores are subjective and neighbouring scores have similar chemistry.

## Files
- `Wine_Quality_Prediction.ipynb`: the full notebook with outputs
- `winequality-red.csv`: dataset
- `*.png`: saved plots
- `README.md`: this file

## How to Run
```
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
jupyter notebook
```
Open `Wine_Quality_Prediction.ipynb` and choose Kernel > Restart & Run All.

## Tech Stack
Python, pandas, NumPy, scikit-learn (Random Forest, SGD, SVC), matplotlib, seaborn, Jupyter Notebook
