# Spam Classification

This notebook classifies SMS messages as spam or ham (legitimate) using the included [spam.csv](spam.csv).

## Workflow

1. Read the message text and labels. Encode ham as 0 and spam as 1.
2. Use an 80/20 train/test split with `random_state=42`.
3. Fit TF-IDF on the training messages, then transform the test messages with the same vectorizer. The vectorizer lowercases text and removes English stop words.
4. Train Multinomial Naive Bayes and evaluate it on the held-out messages.

## Recorded test results

| Metric | Value |
| --- | ---: |
| Accuracy | 96.68% |
| Spam precision | 100.00% |
| Spam recall | 75.33% |
| Spam F1 | 85.93% |

The model flagged 113 of the 150 spam messages in the test split, with 37 missed spam messages and zero false positives in that split.

## Run

Follow the [repository setup](../README.md#run-the-notebooks), then open [main.ipynb](main.ipynb) and run all cells. Keep `spam.csv` alongside the notebook because it loads the file using a relative path.
