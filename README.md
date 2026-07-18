# Bidirectional-Fake-News-Classifier
A deep learning model that detects fake news articles using a **Bidirectional LSTM**  architecture, built with TensorFlow/Keras. The model processes news text through  NLP preprocessing and word embeddings to classify articles as **real** or **fake**.
**## 🔍 Overview**
Fake news detection is a binary text classification problem. This project uses a 
Bidirectional LSTM network, which reads sequences both forward and backward, 
allowing the model to capture context from both directions of a sentence — 
improving its understanding of word relationships compared to a standard LSTM.

**## ⚙️ Features**
- Text preprocessing pipeline (lowercasing, punctuation removal, stopword removal, stemming)
- Tokenization and padding of sequences using Keras' `Tokenizer` and `pad_sequences`
- Word embeddings for dense vector representation of text
- Bidirectional LSTM layers for context-aware sequence learning
- Binary classification with sigmoid output and binary cross-entropy loss
- Model evaluation using accuracy, confusion matrix, and classification report
**
## 🧠 Model Architecture**
Embedding Layer → Bidirectional LSTM → Dense (sigmoid output)

## 📊 Tech Stack
- Python
- TensorFlow / Keras
- NLTK (stopwords, stemming)
- Scikit-learn (evaluation metrics)
- Pandas, NumPy
- Matplotlib (loss/accuracy visualization)

## 📁 Dataset
[Kaggle Fake News dataset linkn: https://www.kaggle.com/datasets/saurabhshahane/fake-news-classification]
