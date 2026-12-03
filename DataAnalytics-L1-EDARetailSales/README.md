# Exploratory Data Analysis on Retail Sales Data

**Internship:** Oasis Infobyte | **Track:** Data Analytics | **Level 1, Task 1**
**Author:** Ronak Mishra

## Objective
Perform an exploratory data analysis on a retail sales dataset to uncover sales patterns, customer behaviour and actionable business insights.

## Dataset
Retail Sales Dataset (Kaggle, by Mohammad Talib): 1000 transactions and 9 columns (Transaction ID, Date, Customer ID, Gender, Age, Product Category, Quantity, Price per Unit, Total Amount), covering January 2023 to January 2024.

## Tech Stack
Python, pandas, NumPy, Matplotlib, Seaborn, Jupyter Notebook

## What the notebook covers
- Data loading and inspection (shape, dtypes, null values, duplicates)
- Descriptive statistics (mean, median, mode, standard deviation)
- Monthly and quarterly sales trends
- Customer demographics (age groups, gender)
- Product category analysis (revenue and units)
- Correlation heatmap
- Gender x category revenue analysis
- Conclusion with business recommendations

## Key Findings
- Total revenue is 456,000. Electronics (156,905) and Clothing (155,580) lead, and Beauty (143,515) trails.
- Sales peaked in May and Q4, and dipped sharply in September.
- Price per unit drives revenue (correlation 0.85); age has almost no effect.
- Women spend more on Clothing and Beauty, men spend more on Electronics.
- 
## Visualizations

### Sales Trends Over Time
![Time Series](time_series.png)

### Customer Demographics
![Demographics](demographics.png)

### Product Category Revenue
![Category Revenue](category_revenue.png)

### Correlation Matrix
![Correlation Matrix](correlation_matrix.png)

### Gender x Category Revenue
![Gender Category](gender_category.png)

## Note
The dataset has only three product categories and no product names, so "top 10 products" was replaced by a category-level analysis.

## Files
- `EDA_Retail_Sales.ipynb`: the analysis notebook
- `retail_sales_dataset.csv`: the dataset
