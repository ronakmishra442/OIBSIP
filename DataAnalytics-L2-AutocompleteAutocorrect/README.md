# Autocomplete and Autocorrect: NLP Text Prediction Analysis

**Oasis Infobyte | Data Analytics Internship | Level 2, Task 5**
**Author:** Ronak Mishra

## Objective
Build and compare an **autocomplete** (next-word prediction with n-grams) and an **autocorrect** (spelling repair with edit distance) on a real text corpus, and measure their accuracy, precision and recall.

## Dataset
13 public-domain books from [Project Gutenberg](https://www.gutenberg.org/) (Pride and Prejudice, Emma, Dracula, Moby Dick, Great Expectations, Frankenstein, Sherlock Holmes, Alice in Wonderland and others), stored in the `books/` folder.
After cleaning: **78,335 sentences, 1,514,326 words, 33,179 different words.**

## Tech Stack
Python, pandas, NumPy, NLTK, pyspellchecker, textdistance, collections, matplotlib, seaborn, Jupyter Notebook

## Method
1. **Preprocessing:** remove Gutenberg header/license, sentence splitting, tokenisation, lowercasing, punctuation removal, stopword removal
2. **Word frequency:** bar chart of the 20 most frequent words
3. **Autocomplete:** unigram, bigram and trigram models with backoff, 80/20 train/test split of the sentences
4. **Autocomplete test:** 16 typed inputs with the top 3 suggestions each
5. **Autocomplete evaluation:** top-1 / top-3 accuracy, precision and recall at different confidence thresholds, stopword experiment
6. **Autocorrect:** own Levenshtein, own Damerau-Levenshtein (swaps count as 1) and pyspellchecker
7. **Autocorrect test:** 34 hand-written misspellings + 1,000 one-error typos, 300 two-error typos and 1,000 correct words
8. **Confusion matrix, comparison and discussion** of limits versus production keyboards

## Results

### Most frequent words
![Word frequency](word_frequency.png)

20 words make 32.7% of all text; 1,032 words cover 80%. Without stopwords the top words are *said, would, one, could, mr*.

### Autocomplete (301,695 unseen words to predict)
| Model | Top-1 accuracy | Top-3 accuracy |
|---|---|---|
| Unigram (baseline) | 5.0% | 11.3% |
| Bigram | 13.0% | 23.8% |
| **Trigram** | **14.5%** | **25.6%** |

With a confidence threshold of 0.3 the trigram model shows a suggestion for 25.9% of the words, with a precision of 23.8% (top-1) / 36.9% (top-3 list) and a recall of 6.2% / 9.6%.
Removing stopwords is wrong for autocomplete: top-1 accuracy falls from 14.5% to 4.1%.

![Autocomplete evaluation](autocomplete_evaluation.png)

### Autocorrect
**34 hand-written misspellings:** Levenshtein 61.8%, Damerau-Levenshtein 82.4%, pyspellchecker 88.2%.

**1,000 generated one-error typos + 1,000 correct words:**
| Approach | Precision | Recall | F1 | Accuracy with 2 errors | Correct words wrongly changed |
|---|---|---|---|---|---|
| Levenshtein (own dictionary) | 0.768 | 0.768 | 0.768 | 49.3% | 0 |
| **Damerau-Levenshtein (own dictionary)** | **0.867** | **0.867** | **0.867** | **62.3%** | 0 |
| pyspellchecker | 0.808 | 0.807 | 0.807 | 58.7% | 21 |

![Confusion matrices](autocorrect_confusion.png)

### Comparison
![Comparison](algorithm_comparison.png)

## Key Insights
- Context matters: the bigram model is 2.6 times better than the unigram baseline; the trigram adds only 1.5 more points because the corpus is small (data sparsity).
- A confidence threshold trades recall for precision, but even confident predictions stay below 40% precision because many words fit one context.
- Counting a letter swap as one edit (Damerau-Levenshtein) is worth about +10 points of recall.
- A bigger dictionary (pyspellchecker) wins on realistic words, but it also changes some correct words (names, old-fashioned words).
- Context-free correctors cannot separate "address"/"dress" or "which"/"with" and cannot find real-word errors.

## Limitations (compared with Google Keyboard and similar)
Small old-fashioned corpus, only 2 words of context, no neural language model, no keyboard-layout awareness, no personalisation, artificial typo test, and a random sentence split in which names and phrases of a book appear in both parts. Details are in the last notebook sections.

## Project Structure
```
DataAnalytics-L2-AutocompleteAutocorrect/
|-- Autocomplete_Autocorrect.ipynb
|-- README.md
|-- word_frequency.png
|-- autocomplete_evaluation.png
|-- autocorrect_confusion.png
|-- algorithm_comparison.png
`-- books/            (13 Project Gutenberg .txt files)
```

## How to Run
```bash
pip install pandas numpy matplotlib seaborn nltk pyspellchecker textdistance jupyter
jupyter notebook Autocomplete_Autocorrect.ipynb
```
No NLTK data download is needed.
