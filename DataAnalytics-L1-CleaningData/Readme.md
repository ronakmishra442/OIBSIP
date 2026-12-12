# Data Cleaning: Dirty Cafe Sales

**Internship:** Oasis Infobyte | **Track:** Data Analytics | **Level 1, Task 3**
**Author:** Ronak Mishra

## Objective
Take a deliberately messy dataset and transform it into a clean, analysis-ready dataset, documenting every decision.

## Dataset
Dirty Cafe Sales dataset from Kaggle (`dirty_cafe_sales.csv`): 10,000 cafe transactions from 2023 with 8 columns (Transaction ID, Item, Quantity, Price Per Unit, Total Spent, Payment Method, Location, Transaction Date).

## Problems Found
- 10,082 missing or invalid cells: 6,826 blanks, 1,622 `ERROR` and 1,634 `UNKNOWN`, affecting 69.1% of rows
- All columns loaded as text, including numbers and dates
- Location (39.6%) and Payment Method (31.8%) were the most incomplete
- No duplicate rows and no duplicate Transaction IDs

## Approach
1. Data quality report: nulls, placeholders, duplicates, data types and value ranges
2. Standardisation: trimmed text, checked case variants, converted `ERROR` / `UNKNOWN` to real missing values
3. Data type correction: numeric, datetime, string and category types
4. Duplicate check and removal
5. Missing data handling, with a justified strategy for every column:
   - **Calculated** missing price, total, quantity and item using the business rules (fixed menu price per item, Total = Quantity x Price), which recovered                 1,951 values exactly
   - **Deleted** the 486 rows (4.9%) that could not be recovered (no date, or numeric values that could not be calculated)
   - **Labelled "Unknown"** for Item (450), Payment Method (3,005) and Location (3,770), instead of inventing values with the mode
6. Outlier detection with the IQR method and Z-score (259 totals of 25.00 flagged by IQR, all valid orders, so all values were retained)
7. Final validation with assertions, before vs. after summary, and saving the cleaned CSV

## Before vs. After

Metric                                      Before          After
-------------------------------------------------------------------
Row count                                   10,000          9,514
Blank (NaN) cells                           6,826           0
ERROR / UNKNOWN cells                       3,256           0
Rows with a missing/invalid value           6,911           0
Cells labelled "Unknown" (kept on purpose)  0               7,225
Duplicate rows                              0               0
Columns with correct dtype                  4 / 8 (50%)     8 / 8 (100%)

## Files
- `Data_Cleaning.ipynb`: full cleaning workflow with a documented decision for every step
- `dirty_cafe_sales.csv`: original messy dataset (not modified)
- `cleaned_cafe_sales.csv`: cleaned, analysis-ready dataset

## How to Run
```bash
pip install pandas numpy jupyter
jupyter notebook Data_Cleaning.ipynb
```
Keep `dirty_cafe_sales.csv` in the same folder as the notebook. Running all cells recreates `cleaned_cafe_sales.csv`.

## Tech Stack
Python, pandas, NumPy, Jupyter Notebook