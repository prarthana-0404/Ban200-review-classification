# Predicting Customer Recommendations from Review Text

BAN200 Text Mining and Sentiment Analysis: final project.

## Question
Can the text of a clothing review predict whether the customer recommends the product?

## Data
Women's E-Commerce Clothing Reviews (Kaggle, CC0):
https://www.kaggle.com/datasets/nicapotato/womens-ecommerce-clothing-reviews

23,486 reviews; 22,641 used after removing rows with no review text.
81.9% recommended, 18.1% not recommended.
Download the CSV and upload it when the notebook asks.

## Models
1. Lexicon-based scoring
2. Multinomial Naive Bayes
3. Keras logistic regression (multi-hot bag of words)
4. Two-layer neural network
5. Zero-shot and few-shot prompting with Flan-T5 (300-review sample)

## Results
Full test set (3,397 reviews). Precision, recall and F1 are for the "not recommended" class.

| Model | Accuracy | Precision | Recall | F1 |
| --- | --- | --- | --- | --- |
| Majority baseline | 81.9% | 0.000 | 0.000 | 0.000 |
| Lexicon | 79.9% | 0.449 | 0.483 | 0.465 |
| Naive Bayes | 89.9% | 0.703 | 0.764 | 0.732 |
| Keras logistic regression | 90.1% | 0.772 | 0.644 | 0.702 |
| Two-layer neural network | 90.1% | 0.746 | 0.688 | 0.716 |

300-review test sample.

| Model | Accuracy | Precision | Recall | F1 |
| --- | --- | --- | --- | --- |
| Flan-T5 zero-shot | 89.3% | 0.652 | 0.849 | 0.738 |
| Flan-T5 few-shot | 89.7% | 0.657 | 0.868 | 0.748 |
| Keras logistic regression | 90.0% | 0.848 | 0.528 | 0.651 |

## How to run
Open BAN200.ipynb in Google Colab, choose Runtime > Run all, and upload the CSV when prompted.
