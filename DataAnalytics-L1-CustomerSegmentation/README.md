# Customer Segmentation Analysis using RFM and K-Means

**Internship:** Oasis Infobyte | **Track:** Data Analytics | **Level 1, Task 2**
**Author:** Ronak Mishra

## Objective
Segment an e-commerce company's customers into distinct groups based on their purchasing behaviour, so that each group can be targeted with a suitable marketing strategy.

## Dataset
[Online Retail dataset](https://archive.ics.uci.edu/dataset/352/online+retail) (UCI Machine Learning Repository): transactions of a UK-based online retailer from 1 December 2010 to 9 December 2011 (541,909 rows, 8 columns).

## Approach
1. Load and clean the data (missing CustomerID, duplicates, cancelled orders, invalid quantity/price)
2. Descriptive statistics: average purchase value, purchase frequency, customer lifetime value
3. Build RFM features (Recency, Frequency, Monetary)
4. Log-transform and standardise the features (StandardScaler)
5. Choose K with the Elbow Method and Silhouette Score, then apply K-Means (K = 4)
6. Visualise and profile the clusters
7. Recommend a marketing action for each segment

## Key Results
After cleaning, 4,338 customers remained.

| Segment | Customers | % of customers | % of revenue | Recommended action |
|---|---|---|---|---|
| Champions | 713 | 16.4% | 64.9% | Retain and reward (VIP programme) |
| Loyal | 1,166 | 26.9% | 23.6% | Cross-sell and upgrade |
| New / Recent | 837 | 19.3% | 5.2% | Convert to repeat buyers |
| Lost | 1,622 | 37.4% | 6.2% | Low-cost win-back campaign |

## Files
- `Customer_Segmentation.ipynb`: full analysis
- `Online_Retail.xlsx`: original dataset
- `online_retail.csv`: CSV version used by the notebook

## How to Run
```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
jupyter notebook Customer_Segmentation.ipynb
```
The notebook reads `online_retail.csv`. If you only have the Excel file, uncomment the first code cell to create it.

## Tech Stack
Python, pandas,scikit-learn (KMeans), matplotlib, seaborn, Jupyter Notebook