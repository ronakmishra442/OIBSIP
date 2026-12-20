# Task 4: Sentiment Analysis (Airline Tweets)

**Oasis Infobyte Internship | Data Analytics | Level 1, Task 4**

## Objective
Build machine learning models that classify the sentiment of a tweet as **positive**, **negative** or **neutral**, to give insight into customer feedback.

## Dataset
Twitter US Airline Sentiment (Kaggle): `Tweets.csv`, 14,640 tweets about six US airlines (February 2015).

| Sentiment | Tweets | Share |
|---|---|---|
| Negative | 9,178 | 62.7% |
| Neutral | 3,099 | 21.2% |
| Positive | 2,363 | 16.1% |

![Sentiment distribution](sentiment_distribution.png)

## Approach
1. Load the data and inspect the class distribution
2. Preprocessing: lowercase, remove URLs, mentions and punctuation, tokenisation (NLTK `TweetTokenizer`), stop word removal (negations kept), stemming (`SnowballStemmer`)
3. Word cloud for each sentiment
4. Stratified 80/20 train/test split
5. TF-IDF features (unigrams and bigrams)
6. Four classifiers: Multinomial NB, Complement NB, Logistic Regression, Linear SVM
7. Evaluation: accuracy, precision, recall, F1, confusion matrices
8. Error analysis of misclassified tweets

## Word Clouds
![Word clouds](wordclouds.png)

Negative tweets are about problems (cancelled, delayed, hours, hold), positive tweets about gratitude (thanks, great, love, good) and neutral tweets about questions and requests (help, need, dm, tomorrow).

## Results (2,877 test tweets)

| Model | Accuracy | Macro Precision | Macro Recall | Macro F1 |
|---|---|---|---|---|
| **Logistic Regression** | 0.778 | 0.714 | 0.746 | **0.728** |
| Linear SVM | 0.784 | 0.716 | 0.712 | 0.714 |
| Complement Naive Bayes | 0.780 | 0.728 | 0.680 | 0.696 |
| Multinomial Naive Bayes | 0.718 | 0.798 | 0.504 | 0.537 |

The "always negative" baseline is 63.1% accuracy. Logistic Regression is the best model by macro F1.

![Model comparison](model_comparison.png)

## Confusion Matrices
![Confusion matrices](confusion_matrices.png)

## Key Findings
- The data is imbalanced, so macro F1 is a fairer metric than accuracy
- Multinomial Naive Bayes mostly predicts the majority class (neutral recall only 0.19)
- The neutral class is the hardest: 78.6% of the best model's errors involve it
- Accuracy is 85.4% on tweets with fully agreed labels, but only 60.0% on uncertain ones, so part of the error is label noise

## Real-World Application
Airline customer service can use the model to flag negative tweets for a fast answer, track sentiment per day or airline on a dashboard, and measure the effect of policy changes.

## Files
- `Sentiment_Analysis.ipynb`: the full notebook with outputs
- `Tweets.csv`: dataset
- `sentiment_distribution.png`, `wordclouds.png`, `confusion_matrices.png`, `model_comparison.png`: saved plots
- `README.md`: this file

## How to Run
```
pip install pandas numpy matplotlib seaborn scikit-learn nltk wordcloud jupyter
jupyter notebook
```
Open `Sentiment_Analysis.ipynb` and choose Kernel > Restart & Run All. No `nltk.download()` is needed.

## Tech Stack
Python, pandas, NumPy, scikit-learn, NLTK, matplotlib, seaborn, WordCloud, Jupyter Notebook
