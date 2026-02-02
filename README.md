# Kindle Review Sentiment Analysis using NLP

This project performs **sentiment analysis** on Amazon Kindle product reviews using **Natural Language Processing (NLP)** and **Machine Learning** techniques.  
The goal is to classify reviews as **Positive** or **Negative** based on their textual content.

---

##  Dataset
- Amazon Kindle Reviews dataset (subset)
- Source: Amazon Product Data – Julian McAuley (UCSD)
- Each review contains a rating, review text, and metadata

---

##  Problem Statement
Given a textual review, predict whether the sentiment expressed is **positive** or **negative**.

---

##  Project Workflow

1. **Data Loading & Exploration**
   - Checked missing values
   - Analyzed rating distribution
   - Converted ratings into sentiment labels

2. **Text Preprocessing**
   - Lowercasing text
   - Removing HTML tags
   - Removing URLs and special characters
   - Stopword removal
   - Lemmatization using WordNet

3. **Feature Extraction**
   - Bag of Words (BoW)
   - TF-IDF Vectorization

4. **Model Training**
   - Logistic Regression (final model)

5. **Evaluation**
   - Accuracy score
   - Confusion matrix
   - Classification report
   - Comparison between BoW and TF-IDF

---

##  Results
- Achieved **~85% accuracy** using **TF-IDF + Logistic Regression**
- TF-IDF performed better than Bag of Words
- Logistic Regression proved effective for sparse text features

---

##  Tech Stack
- Python
- Pandas
- NumPy
- NLTK
- Scikit-learn
- Matplotlib
- BeautifulSoup

---

##  Requirements

Install dependencies using:

```bash
pip install -r requirements.txt
