# Optimizing-Sentiment-Detection-Using-Machine-Learning-Techniques
The project explores sentiment classification of COVID-19 vaccine–related tweets using various machine learning models and optimization techniques.

📌 Project Overview
The goal of this project is to build a generalized sentiment classification framework capable of categorizing text into Positive, Negative, and Neutral sentiments.
To demonstrate this framework, we analyzed a dataset of manually tagged COVID-19 vaccine tweets and applied multiple ML models with hyperparameter tuning.

🚀 Key Features: 
✔️ Text Preprocessing (cleaning, tokenization, stemming, lemmatization)
✔️ Feature Extraction using Count Vectorizer & TF-IDF
✔️ Multiple ML Models including: Logistic Regression, Decision Tree, KNN, SVM, XGBoost
✔️ Hyperparameter Optimization using GridSearchCV
✔️ Visualizations such as Word Clouds & Data Distribution
✔️ Performance metrics: Accuracy, Precision, Recall, F1-Score, Confusion Matrix

🧹 1. Data Preparation: The dataset consists of tweets annotated with sentiment labels:
UserName, ScreenName, Location, TweetAt, OriginalTweet, Sentiment (Positive / Negative / Neutral)
Tweets were collected using hashtags related to COVID-19 vaccines.

🔧 2. Text Preprocessing Steps:
1) Convert to lowercase
2) Remove URLs, punctuation, digits
3) Remove stopwords
4) Stemming using Porter Stemmer
5) Lemmatization using WordNet
6) Tokenization
These steps convert raw noisy text into a structured format.

📊 3. Feature Extraction: Two major representation techniques used:
1) Count Vectorizer: Converts text into a matrix of token counts.
2) TF-IDF: Assigns weights based on the importance of words across documents.

🤖 4. Machine Learning Models: 
1) Logistic Regression + Count Vectorizer + GridSearchCV
Achieved 78.25% accuracy
Best F1-score for Positive sentiment: 0.82

2) Decision Tree + Count Vectorizer
Achieved 69.92% accuracy
F1-score for Positive sentiment: 0.74

3)XGBoost + Count Vectorizer
Achieved 76.81% accuracy
F1-score for Positive sentiment: 0.80

=> Overall, Logistic Regression and XGBoost gave the best performance.

📈 5. Evaluation Metrics
For each model, the following metrics were computed:
Accuracy
Precision
Recall
F1-Score
Confusion Matrix
