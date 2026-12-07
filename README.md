# 📱 SMS Spam Classifier (NLP Project)

## 📌 Project Overview
This is a Natural Language Processing (NLP) and Machine Learning project built to classify SMS messages as **Spam** (unwanted/fraudulent) or **Ham** (legitimate/normal). 

## 🛠️ Technologies & Libraries Used
* **Language:** Python
* **Environment:** Google Colab
* **Libraries:** Pandas, NLTK, Scikit-learn (`TfidfVectorizer`, `MultinomialNB`)

## ⚙️ How It Works
1. **Text Preprocessing:** Removes punctuation, converts text to lowercase, and filters out common stopwords.
2. **Feature Extraction:** Uses **TF-IDF Vectorizer** to convert cleaned text messages into numerical values.
3. **Model Training:** Trains a **Multinomial Naive Bayes** classifier on the SMS Spam Collection dataset.
4. **Prediction:** Accurately predicts whether any new custom SMS is Spam or Ham.

## 📊 Dataset
* **Source:** Kaggle (SMS Spam Collection Dataset - `spam.csv`)
*
