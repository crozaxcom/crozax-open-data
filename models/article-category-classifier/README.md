# CROZAX article category classifier

A small scikit-learn pipeline (TF-IDF word 1-2 grams + logistic regression) that guesses the category of a CROZAX market article from its headline and summary.

- Trained on 159 public CROZAX articles (see `articles/` in this repository).
- Classes: Business, Crypto, Fed, Forex, Gold, Macro, Oil, Other, Pakistan, Stocks, Tech & AI, World.
- Stratified 5-fold CV: accuracy 0.647, macro F1 0.565 (majority baseline 0.151). Small data, expect mistakes.
- Saved with scikit-learn 1.9.1 and joblib (compress=9). Load with `joblib.load(...)` and call `.predict([text])`.
- Also on Kaggle: kaggle.com/models/crozax/crozax-article-category-classifier

Licence: Apache 2.0 for the model files.
