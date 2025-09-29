# Sentiment Analysis on Amazon Alexa
A sentiment analysis project on Amazon Alexa product reviews using Natural Language Processing(NLP) techniques to classify customer feedback as Positive or Negative
---

## Table of Contents

- [Overview](#overview)  
- [Dataset](#dataset)  
- [Data Analysis](#data-analysis)  
- [Preprocessing](#preprocessing)  
- [Models](#models)  
- [Deployment](#deployment)  
- [Usage](#usage)  
- [Results](#results)  

---

## Overview

The project performs the following:

- Load and explore the Amazon Alexa reviews dataset.
- Analyze feedback, rating, and variation of reviews.
- Visualize distributions using plots and word clouds.
- Preprocess reviews using **tokenization**, **stopword removal**, and **stemming**.
- Build machine learning models (Random Forest, XGBoost, Decision Tree) for sentiment prediction.
- Deploy a **Flask API** for single and bulk predictions.

---

## Dataset

The dataset is obtained from Kaggle: [Amazon Alexa Reviews](https://www.kaggle.com/datasets/sid321axn/amazon-alexa-reviews).  
It contains the following columns:

- `rating` → User rating (1-5)  
- `variation` → Product variation  
- `verified_reviews` → Textual review  
- `feedback` → Sentiment label (0 = Negative, 1 = Positive)

**Dataset size after balancing:**  
- Equal number of positive and negative reviews for training

---

## Data Analysis

- Distribution of ratings, feedback, and variations are visualized using **bar plots** and **pie charts**.
- **WordClouds** are generated to identify common words in positive and negative reviews.
- Review length analysis shows trends between feedback and review length.

---

## Preprocessing

Steps for preprocessing reviews:

1. Replace non-alphabet characters with a space.
2. Convert text to lowercase and split into words.
3. Remove stopwords using NLTK.
4. Apply stemming using **PorterStemmer**.
5. Convert text into a **Bag-of-Words** representation using `CountVectorizer`.
6. Scale features between 0 and 1 using `MinMaxScaler`.

---

## Models

Three models are trained on the preprocessed dataset:

| Model              | Accuracy (Test Set) |
|-------------------|------------------|
| Random Forest      | ~95%             |
| XGBoost            | ~96%             |
| Decision Tree      | ~94%             |

**Saved artifacts:**

- `model_rf.pkl` → Random Forest  
- `model_xgb.pkl` → XGBoost  
- `model_dt.pkl` → Decision Tree  
- `countVectorizer.pkl` → Bag-of-Words vectorizer  
- `scaler.pkl` → Feature scaler  

---

## Deployment

The project uses **Flask API** for predictions:

- **Endpoints:**
  - `/predict` → Accepts single review text or CSV file for bulk prediction
  - `/test` → Test endpoint to ensure API is running

**Run the Flask API:**

```bash
flask --app api.py run --port 5000
The API will be available at: http://127.0.0.1:5000