# Task 1 (Level 2): Predicting House Prices with Linear Regression

**Oasis Infobyte Internship | Data Analytics | Level 2, Task 1**

## Objective
Build and evaluate a linear regression model that predicts house prices from features such as living area, quality, number of rooms, location and age, and explain which features move the price the most.

## Dataset
Ames Housing dataset from the Kaggle competition [House Prices: Advanced Regression Techniques](https://www.kaggle.com/c/house-prices-advanced-regression-techniques) (`train.csv`): 1,460 houses sold in Ames, Iowa (2006 to 2010), 79 features and the sale price.

The price is skewed to the right (skewness 1.88), so the model is trained on `log(price)` (skewness 0.12) and the predictions are converted back to dollars.

![Price distribution](price_distribution.png)

## Approach
1. EDA: null check, descriptive statistics, distribution of the price
2. Feature selection: 12 numeric and 6 categorical features, plus a new feature `HouseAge`
3. Removed 2 unusual sales (living area above 4,000 sq ft with a low price)
4. Missing values: `GarageType` empty means "No Garage"; the median fills `LotFrontage` and `MasVnrArea` (learned on the training set only)
5. One-Hot Encoding of the 6 categorical features (54 features in total)
6. Correlation heatmap
7. Train/test split 80/20 (1,166 / 292 houses)
8. Linear Regression in a scikit-learn pipeline
9. Evaluation: MSE, RMSE, R²; actual vs. predicted plot; residual plot
10. Coefficient analysis
11. Bonus: Ridge and Lasso

![Outliers](outliers.png)

## Correlation Heatmap
Most correlated with the price: `OverallQual` (0.80), `GrLivArea` (0.74), `TotalBsmtSF` (0.65), `GarageCars` (0.64). `HouseAge` is negative (-0.52).

![Correlation heatmap](correlation_heatmap.png)

## Results (292 test houses)

| Metric | Train | Test |
|---|---|---|
| R² | 0.922 | **0.891** |
| RMSE | $22,507 | **$24,574** |
| MSE | 506.6 million | 603.9 million |

- Mean absolute error: $17,702
- 63.0% of the predictions are within 10% of the real price, 87.7% within 20%
- Training on `log(price)` improved the test R² from 0.860 to 0.891

![Actual vs predicted](actual_vs_predicted.png)

## Residual Plot
The residuals are centred at zero (mean -0.007) with no clear pattern, so the assumptions of linear regression are reasonably met.

![Residual plot](residual_plot.png)

## Coefficient Analysis
- **Strongest positive:** living area (+13.7% per +505 sq ft), overall quality (+8.1% per +1.4 points), basement area, garage size, good neighbourhoods (`Crawfor` +17.0%, `Veenker` +13.8%, `StoneBr` +12.9%), excellent kitchen (+13.4%)
- **Strongest negative:** house age (-6.9% per +30 years), commercial zoning (-27.9%), no central air (-12.5%), townhouses (-11.1%)
- Coefficients show associations in this data, not proof of cause and effect

![Coefficients](coefficients.png)

## Bonus: Linear Regression vs. Ridge vs. Lasso

| Model | R² (test) | RMSE ($) | Coefficients equal to 0 |
|---|---|---|---|
| Linear Regression | 0.8907 | 24,574 | 0 |
| Ridge | 0.8915 | 24,486 | 0 |
| Lasso | 0.8938 | 24,215 | 7 |

The three models perform almost the same (difference about 0.003 in R²), so the simple Linear Regression is a good choice for this data.

## Real-World Application
A real estate website, a bank or a buyer can use a model like this for a first estimate of a fair price. It does not replace a professional valuation.

## Files
- `House_Price_Prediction.ipynb`: the full notebook with outputs
- `train.csv`: dataset
- `*.png`: saved plots
- `README.md`: this file

## How to Run
```
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
jupyter notebook
```
Open `House_Price_Prediction.ipynb` and choose Kernel > Restart & Run All.

## Tech Stack
Python, pandas, NumPy, scikit-learn, matplotlib, seaborn, Jupyter Notebook
