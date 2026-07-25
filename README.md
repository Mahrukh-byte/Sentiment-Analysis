# 🚀 Hybrid Sentiment Analysis using Random Forest, Emoji & Hashtag Intelligence

![Python](https://img.shields.io/badge/Python-3.10-blue?logo=python)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-RandomForest-orange?logo=scikitlearn)
![Status](https://img.shields.io/badge/Status-Completed-success)

## 📖 Overview

This project implements a **hybrid sentiment analysis system** for social media text by combining **Natural Language Processing (NLP)**, **TF-IDF vectorization**, **Random Forest classification**, **emoji sentiment mapping**, and **hashtag-based sentiment detection**. The objective is to improve sentiment prediction by leveraging both textual and symbolic features while maintaining computational efficiency. The implementation is based on the accompanying research paper. :contentReference[oaicite:0]{index=0}

---

## ✨ Features

- Multi-class sentiment classification
- TF-IDF feature extraction
- Random Forest classifier
- Emoji sentiment detection
- Hashtag sentiment mapping
- Confusion Matrix & ROC-AUC visualization
- Model confidence analysis
- Real-time sentiment prediction

---

## 🛠️ Tech Stack

- Python
- Pandas
- NumPy
- Scikit-learn
- NLTK
- Matplotlib
- Seaborn
- WordCloud

---

## ⚙️ Workflow

```
Twitter Dataset
      │
      ▼
Data Preprocessing
      │
      ▼
TF-IDF Vectorization
      │
      ▼
Random Forest Training
      │
      ▼
Emoji & Hashtag Detection
      │
      ▼
Hybrid Sentiment Prediction
      │
      ▼
Evaluation & Visualization
```

---

## 📂 Project Structure

```
Sentiment-Analysis/
│
├── data/
│   ├── twitter_training.csv
│   └── processed_twitter_data.csv
│
├── src/
│   └── finalcodesent.py
│
├── README.md
├── requirements.txt
└── .gitignore
```

---

## 📊 Results

| Metric | Score |
|--------|------:|
| Accuracy | **89.87%** |
| Precision | **90%** |
| Recall | **90%** |
| F1-Score | **90%** |
| ROC-AUC | **0.98** |

The hybrid approach demonstrates strong performance by combining symbolic sentiment cues (hashtags and emojis) with traditional machine learning, achieving high accuracy while remaining computationally efficient. :contentReference[oaicite:1]{index=1}

---

## 🚀 Installation

```bash
git clone https://github.com/Mahrukh-byte/Sentiment-Analysis.git
cd Sentiment-Analysis
pip install -r requirements.txt
python src/finalcodesent.py
```

---

## 🔮 Future Work

- BERT/LSTM integration
- Multilingual sentiment analysis
- Enhanced sarcasm detection
- Expanded emoji and hashtag dictionaries
- Web application deployment

---

## 📄 Research Paper

This implementation is based on the research paper:

**On the Study of Resource-Efficient Sentiment Analysis in Social Media: Leveraging Emoji, Hashtags, and Random Forest Classifier.** :contentReference[oaicite:2]{index=2}
