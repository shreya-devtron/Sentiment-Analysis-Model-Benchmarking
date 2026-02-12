📌 Sentiment Analysis & Model Benchmarking (IMDb Dataset)
📖 Project Overview

This project performs sentiment classification on IMDb movie reviews using Machine Learning techniques. The objective is to evaluate and benchmark multiple models to determine the most effective approach for text classification.

📂 Dataset

25,000 IMDb movie reviews

Binary sentiment labels:

0 → Negative

1 → Positive

⚙️ Methodology

Data Cleaning

Removed HTML tags

Removed non-alphabetic characters

Converted text to lowercase

Removed stopwords

Feature Engineering

Applied TF-IDF vectorization (5000 features)

Model Training

Naive Bayes

Logistic Regression

Model Evaluation

Accuracy

Precision

Recall

F1-score

Confusion Matrix

📊 Results
Model	Accuracy
Naive Bayes	85.36%
Logistic Regression	87.7%

Logistic Regression outperformed Naive Bayes across all evaluation metrics.

🔍 Key Observations

TF-IDF effectively captured sentiment-related patterns.

Logistic Regression provided better class balance.

Model achieved strong generalization on unseen data.

🚀 Future Improvements

Add n-grams

Increase feature size

Try SVM or XGBoost

Experiment with deep learning (LSTM/BERT)

🛠 Tech Stack

Python

Pandas

Scikit-learn

NLTK

Matplotlib

Seaborn