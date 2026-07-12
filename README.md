# 🎥 YouTube Comment Spam Detection using Machine Learning

## 📌 Overview

Spam comments on YouTube negatively impact user experience and content quality. This project develops a Machine Learning-based spam detection system that classifies YouTube comments as **Spam** or **Ham (Non-Spam)** using Natural Language Processing (NLP) techniques.

The project covers the complete ML workflow, including data preprocessing, exploratory data analysis (EDA), feature engineering, model training, evaluation, and visualization.

---

## 🚀 Features

- Data Cleaning and Preprocessing
- Exploratory Data Analysis (EDA)
- Text Normalization
- Tokenization using NLTK
- Stopword Removal
- Word Cloud Visualization
- TF-IDF Feature Extraction
- Machine Learning Model Training
- Model Performance Evaluation
- Spam vs Non-Spam Prediction

---

## 📂 Dataset

The dataset contains YouTube comments collected from multiple videos.

Each comment is labeled as:

- **0 → Ham (Legitimate Comment)**
- **1 → Spam Comment**

---

## 🛠️ Tech Stack

- Python
- Pandas
- NumPy
- Matplotlib
- NLTK
- WordCloud
- Scikit-learn
- Jupyter Notebook

---

## 📊 Project Workflow

### 1. Data Collection
- Load multiple CSV files
- Merge datasets into a single dataframe

### 2. Data Preprocessing
- Remove URLs
- Remove HTML tags
- Remove punctuation
- Convert text to lowercase
- Tokenization
- Stopword removal
- Text normalization

### 3. Exploratory Data Analysis
- Class distribution
- Comment length analysis
- Most frequent words
- Word Cloud visualization

### 4. Feature Engineering
- TF-IDF Vectorization

### 5. Model Building
Machine Learning classifier trained for spam detection.

### 6. Model Evaluation
Evaluation metrics include:

- Accuracy
- Precision
- Recall
- F1 Score
- Confusion Matrix

---

## 📈 Results

The trained model successfully distinguishes spam comments from genuine comments using textual features extracted through TF-IDF vectorization.

---

## 📁 Project Structure

```
YouTube-Comment-Spam-Detection/
│
├── Dataset/
│   ├── Youtube01.csv
│   ├── Youtube02.csv
│   ├── Youtube03.csv
│   ├── Youtube04.csv
│   └── Youtube05.csv
│
├── notebooks/
│   └── YouTube_Comment_Spam_Detection.ipynb
│
├── images/
│   ├── wordcloud.png
│   ├── class_distribution.png
│   └── confusion_matrix.png
│
├── requirements.txt
├── README.md
└── LICENSE
```

---

## ▶️ Installation

Clone the repository

```bash
git clone https://github.com/your-username/YouTube-Comment-Spam-Detection.git
```

Move into the project folder

```bash
cd YouTube-Comment-Spam-Detection
```

Install dependencies

```bash
pip install -r requirements.txt
```

Launch Jupyter Notebook

```bash
jupyter notebook
```

---

## 📦 Required Libraries

```text
pandas
numpy
matplotlib
scikit-learn
nltk
wordcloud
openpyxl


---


---



