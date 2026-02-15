# 🎭 YouTube Sentiment Analysis & Opinion Mining

**Author:** Fatwa Nurhidayat  
**Focus:** Web Scraping, Natural Language Processing (NLP), and Machine Learning Classification.

---

## 📊 Project Overview

This project provides an end-to-end solution for analyzing public discourse on social media. By leveraging the **YouTube Data API v3**, the system extracts thousands of comments from specific videos and applies a comprehensive **NLP Pipeline** to classify sentiments into Positive, Neutral, or Negative categories.

The goal is to demonstrate how raw, unstructured text can be transformed into actionable insights using modern machine learning algorithms like **Support Vector Machines (SVM)** and **Random Forest**.

---

## 🏗️ Technical Workflow

### 1. Data Acquisition (`scraping.ipynb`)
- Automated comment extraction using the **YouTube Data API v3**.
- Secure API handling using environment variables (`.env`).
- Implementation of pagination logic to retrieve up to 10,000 comments per video.
- Exporting raw data into structured `.csv` format.

### 2. NLP Pipeline & Analysis (`analisis.ipynb`)
- **Text Preprocessing:** Case folding, URL/Number removal, Punctuation stripping, and Stopword removal.
- **Normalization:** POS-tag based **Lemmatization** for higher accuracy in word base-form retrieval.
- **Sentiment Labeling:** Automated labeling using **VADER (Valence Aware Dictionary and sEntiment Reasoner)**.
- **Feature Extraction:** Comparison between **TF-IDF** (statistical) and **Word2Vec** (semantic) embeddings.
- **Machine Learning:** Implementation of **Random Forest** and **SVM** with **Hyperparameter Tuning** via `GridSearchCV`.

---

## 📂 Repository Structure

```text
youtube-sentiment-analysis/
├── scraping.ipynb         <-- API-based Data Extraction
├── analisis.ipynb         <-- NLP Pipeline & ML Modeling
├── comments.csv           <-- Sample Dataset
├── .env.example           <-- Template for API Credentials
├── requirements.txt       <-- Project Dependencies
└── README.md
