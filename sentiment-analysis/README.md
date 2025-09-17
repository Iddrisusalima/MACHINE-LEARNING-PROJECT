
# Sentiment Analysis on Movie Reviews

An advanced natural language processing project using the NLTK Movie Reviews corpus. The notebook performs text preprocessing, TF-IDF vectorization, model training (Logistic Regression, Naive Bayes, Random Forest), hyperparameter tuning with GridSearchCV, evaluation, and a prediction demo.

## Files
- `sentiment_analysis.ipynb` - Jupyter notebook with the full pipeline.
- `sentiment_logreg_tuned.joblib` - saved model (created when you run the notebook).
- `requirements.txt` - Python dependencies.

## How to run
1. Clone or download the repo.
2. (Optional) Create a virtual environment and activate it.
3. Install requirements: `pip install -r requirements.txt`
4. Open `sentiment_analysis.ipynb` in Jupyter or Colab and run cells from top to bottom.

## Notes
- NLTK data (movie_reviews, punkt, stopwords) will be downloaded the first time you run the notebook.
- To scale up, consider using Hugging Face transformers (BERT) for state-of-the-art performance.
