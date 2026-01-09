# 📊 Tokopedia App Reviews Sentiment Analysis

This project focuses on sentiment analysis of user reviews for the **Tokopedia mobile application** collected from the Google Play Store. The goal of this project is to classify user reviews into **positive** and **negative** sentiments using **Natural Language Processing (NLP)** and **Deep Learning** models.

The project demonstrates a complete NLP pipeline, starting from data collection, text preprocessing, sentiment labeling, model training, and performance evaluation.

---

## 🔍 Problem Statement

Online marketplace platforms receive thousands of user reviews every day. Manually analyzing these reviews to understand user satisfaction and complaints is inefficient and time-consuming.

This project aims to:
- Automatically classify user sentiment from Tokopedia app reviews
- Evaluate the performance of multiple deep learning models
- Provide insights into user perceptions of the Tokopedia application

---

## 📁 Dataset & Data Collection

- **Data Source:** Google Play Store (Tokopedia App)
- **Data Collection Method:** `google-play-scraper`
- **Language:** Indonesian
- **Data Type:** User reviews text
- **Sentiment Classes:** Positive, Negative

---

## ⚙️ Text Preprocessing

The following preprocessing steps were applied to clean and normalize the text data:

1. Case folding (convert text to lowercase)
2. Text cleaning (remove URLs, emojis, punctuation, numbers)
3. Tokenization
4. Stopword removal (Bahasa Indonesia)
5. Stemming
6. Sentence reconstruction

These steps ensure that the text data is suitable for deep learning-based sentiment classification.

---

## 🏷️ Sentiment Labeling

Sentiment labeling was performed using a **lexicon-based approach**, where reviews were classified as:
- **Positive** if they contain more positive sentiment words
- **Negative** if they contain more negative sentiment words

This approach allows automatic labeling without manual annotation.

---

## 🧠 Modeling & Algorithms

The following deep learning models were trained and evaluated:

- **LSTM (Long Short-Term Memory)**
- **CNN (Convolutional Neural Network)**
- **GRU (Gated Recurrent Unit)**

All models were implemented using **TensorFlow/Keras**.

---

## 📈 Model Performance

| Model | Train Accuracy | Test Accuracy |
|------|---------------|---------------|
| LSTM | 93.09% | 92.13% |
| CNN  | 94.75% | 92.16% |
| GRU  | 93.98% | 92.10% |

**Key observations:**
- CNN achieved the most stable generalization performance
- All models achieved test accuracy above 92%
- Minimal overfitting was observed across models

---

## 💡 Key Insights

- The majority of Tokopedia app reviews show **positive sentiment**
- Negative sentiment is commonly associated with:
  - Delivery delays
  - Application performance issues
- Deep learning models perform effectively for Indonesian sentiment classification tasks

---

## 🛠️ Tools & Technologies

- **Programming Language:** Python
- **Libraries & Frameworks:**
  - TensorFlow / Keras
  - Pandas, NumPy
  - Matplotlib
  - NLTK
  - Sastrawi
  - google-play-scraper
- **Techniques:** NLP, Deep Learning, Sentiment Analysis

---

## 🚀 How to run this project
- Clone this repository:

  ```git clone https://github.com/farisgp/tokopedia-sentimen-analysis.git```

- Install dependencies:

  ```pip install -r requirements.txt```

- Run the preprocessing and modeling notebooks/scripts as needed.
