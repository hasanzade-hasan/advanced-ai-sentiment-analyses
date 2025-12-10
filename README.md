# Advanced AI - Sentiment Analysis of Azerbaijani sentences

This repo demonstrates sentiment analysis on a dataset of Azerbaijani sentences using two different pre-trained transformer models: BERT and XLM-RoBERTa.

## Models Used

1.  **BERT (Multilingual Uncased Sentiment)**: `nlptown/bert-base-multilingual-uncased-sentiment`
    *   This model predicts sentiment across five categories: 'Çox mənfi' (Very Negative), 'Mənfi' (Negative), 'Neytral' (Neutral), 'Müsbət' (Positive), 'Çox müsbət' (Very Positive).

2.  **XLM-RoBERTa (Twitter Sentiment)**: `cardiffnlp/twitter-xlm-roberta-base-sentiment`
    *   This model also predicts sentiment, and in this context, its predictions are mapped to similar categories for comparison.

## Input Data

The analysis is performed on sentences loaded from [`labelled_sentences.csv`](https://github.com/hasanzade-hasan/advanced-ai-sentiment-analyses/blob/main/labelled_sentences.csv). This CSV file contains Azerbaijani sentences along with their ground truth sentiment labels.

## Process

1.  **Loading Data**: The `labelled_sentences.csv` file is loaded into a pandas DataFrame.
2.  **Sentiment Prediction**: For each sentence in the dataset, sentiment predictions are generated using both the BERT and XLM-RoBERTa models.
3.  **Accuracy Calculation**: The predicted sentiment labels from each model are compared against the actual (ground truth) labels. A boolean column (`is_correct_bert`, `is_correct_xlm`) indicates whether the prediction was correct.
4.  **Output**: The results, including original sentences, actual labels, predicted labels, prediction probabilities, and correctness indicators for both models, are saved to a new CSV file named [`predicted_labels.csv`](https://github.com/hasanzade-hasan/advanced-ai-sentiment-analyses/blob/main/predicted_labels.csv).
5.  **Summary**: The overall accuracy for each model is calculated and printed.

## Results

Based on the analysis of `labelled_sentences.csv`:

*   **Accuracy BERT**: 41.00%
*   **Accuracy XLM**: 24.00%

These results indicate that for the given dataset, the BERT-based model (`nlptown/bert-base-multilingual-uncased-sentiment`) performed better in classifying sentiment compared to the XLM-RoBERTa-based model (`cardiffnlp/twitter-xlm-roberta-base-sentiment`).
