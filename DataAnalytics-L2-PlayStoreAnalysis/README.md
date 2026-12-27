# Task 4 (Level 2): Unveiling the Android App Market (Google Play Store Analysis)

**Oasis Infobyte Internship | Data Analytics | Level 2, Task 4**

## Objective
Analyse the Google Play Store: clean messy real-world data, explore categories, ratings, size, installs and pricing, run a sentiment analysis on user reviews with VADER, and give 3 data-driven insights for a developer who plans to launch a new app.

## Datasets
"Google Play Store Apps" (Kaggle, https://www.kaggle.com/datasets/lava18/google-play-store-apps), two separate files:
- `googleplaystore.csv`: 10,841 app listings
- `googleplaystore_user_reviews.csv`: 64,295 user reviews

## Data Cleaning
| Problem | Fix |
|---|---|
| 1 corrupted row (values shifted by one column, rating 19.0) | removed |
| `Installs` "10,000+", `Price` "$4.99", `Size` "19M" / "201k", `Reviews`, `Last Updated` stored as text | converted to numbers and dates |
| 1,695 apps with size "Varies with device" | left empty (not guessed) |
| 483 exact duplicates + 698 repeated app names | kept one row per app (most reviews): **9,659 unique apps** |
| 1,463 apps without a rating (median 1 review, 100 installs) | left empty, rating analyses use 8,196 rated apps |
| Reviews: 26,868 rows without text, 7,735 duplicates | removed: **29,692 reviews of 865 apps** |

## Category Analysis
FAMILY (19.4%), GAME (9.8%) and TOOLS (8.6%) hold 37.8% of the apps. A **demand index** (share of installs / share of apps) shows the most saturated categories: MEDICAL (0.02), DATING (0.11), FINANCE (0.17), LIFESTYLE (0.18), BUSINESS (0.21).

![Category distribution](category_distribution.png)

## Ratings
Mean 4.17, median 4.3; 76.7% of the rated apps have 4.0 or more. Category averages range from 3.98 (DATING) to 4.44 (EVENTS).

![Ratings analysis](ratings_analysis.png)

## Size vs. Installs
Spearman correlation 0.31 (weak to moderate). The median installs grow from 5,000 (under 5 MB) to 1,000,000 (50 to 100 MB), but this reflects bigger teams and games, not a cause.

![Size vs installs](size_vs_installs.png)

## Pricing
92.2% of the apps are free. Paid apps have a median price of 2.99 USD (79.2% cost 5 USD or less) and a median of 1,000 installs vs. 100,000 for free apps. The estimated gross revenue of paid apps (price x installs, without 20 novelty apps above 100 USD) is 204.6 million USD, 71.6% of it from FAMILY and GAME.

![Pricing analysis](pricing_analysis.png)

## Sentiment Analysis (VADER)
68.0% positive, 19.8% negative, 12.2% neutral; 76.5% agreement with the labels shipped with the dataset.

![Sentiment overview](sentiment_overview.png)

Most positive categories: HEALTH_AND_FITNESS (78.5% positive), EDUCATION (77.7%), ART_AND_DESIGN (76.1%). Most negative: SOCIAL (31.5% negative), VIDEO_PLAYERS (31.9%), ENTERTAINMENT (26.5%).

![Sentiment by category](sentiment_by_category.png)

## Interactive Visualisations (plotly)
Download and open in a browser (internet needed):
- `interactive_market_map.html`: bubble chart of all categories (apps vs. installs per app)
- `interactive_sentiment.html`: sentiment by category

## 3 Insights for a New Developer
1. **Choose the category by demand, not by the number of apps:** strong demand per app in COMMUNICATION, VIDEO_PLAYERS, SOCIAL, PHOTOGRAPHY, PRODUCTIVITY and GAME; weak demand in MEDICAL, DATING, FINANCE, LIFESTYLE and BUSINESS (typical app has only 1,000 to 10,000 installs).
2. **Go free; if paid, keep the price low:** free apps get 100 times more installs than paid ones, and the top 10 paid apps make 57% of the paid revenue.
3. **The quality bar is about 4.3 stars:** the best opportunity is where demand is high but users are unhappy (VIDEO_PLAYERS and SOCIAL have about 32% negative reviews).

## Files
- `Play_Store_Analysis.ipynb`: the full notebook with outputs
- `googleplaystore.csv`, `googleplaystore_user_reviews.csv`: datasets
- `*.png`, `*.html`: plots and interactive charts
- `README.md`: this file

## How to Run
```
pip install pandas numpy matplotlib seaborn plotly vaderSentiment jupyter
jupyter notebook
```
Open `Play_Store_Analysis.ipynb` and choose Kernel > Restart & Run All.

## Tech Stack
Python, pandas, NumPy, matplotlib, seaborn, plotly, VADER (vaderSentiment), Jupyter Notebook
