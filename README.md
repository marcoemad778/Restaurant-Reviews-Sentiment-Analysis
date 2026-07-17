# 🍽️ Restaurant Reviews Sentiment Analysis

## 📌 Overview

This project focuses on Sentiment Analysis of restaurant reviews using Natural Language Processing (NLP) and Machine Learning techniques. The objective is to automatically classify customer reviews into two categories:

* **Liked (Positive Review)**
* **Not Liked (Negative Review)**

By processing textual feedback, the model learns patterns in customer opinions and predicts the sentiment of unseen reviews.

---

## 🎯 Project Objectives

* Perform sentiment analysis on restaurant reviews.
* Apply text preprocessing and cleaning techniques.
* Convert textual data into numerical features.
* Train and evaluate machine learning classification models.
* Analyze customer feedback to extract meaningful insights.

---

## 🛠️ Technologies & Libraries

### Programming Language

* Python

### Data Analysis

* Pandas
* NumPy

### Data Visualization

* Matplotlib
* Seaborn

### Natural Language Processing (NLP)

* NLTK
* Regular Expressions (re)

### Machine Learning

* Scikit-Learn

---

## 📂 Dataset

The dataset contains restaurant customer reviews along with their corresponding sentiment labels:

| Review                             | Liked |
| ---------------------------------- | ----- |
| Amazing food and excellent service | 1     |
| The food was cold and tasteless    | 0     |

Where:

* **1 = Positive Review**
* **0 = Negative Review**

---

## 🔄 Project Workflow

### 1. Data Loading

* Import the dataset using Pandas.
* Explore dataset structure and identify missing values.

### 2. Exploratory Data Analysis (EDA)

* Analyze sentiment distribution.
* Visualize class balance.
* Examine review characteristics.

### 3. Text Preprocessing

* Convert text to lowercase.
* Remove punctuation and special characters.
* Remove stop words.
* Apply tokenization.
* Perform stemming.

### 4. Feature Engineering

* Calculate review length.
* Extract useful text-based features.
* Convert text into numerical vectors using Bag of Words.

### 5. Model Training

* Split data into training and testing sets.
* Train classification models using Scikit-Learn.

### 6. Model Evaluation

Evaluate performance using:

* Accuracy Score
* Confusion Matrix
* Classification Report

---

## 📊 Key Features

✔️ Complete NLP preprocessing pipeline

✔️ Sentiment classification of restaurant reviews

✔️ Exploratory Data Analysis (EDA)

✔️ Feature Engineering

✔️ Machine Learning Classification

✔️ Data Visualization

---

## 🚀 Installation

Clone the repository:

```bash
git clone https://github.com/YourUsername/Restaurant-Reviews-Sentiment-Analysis.git
```

Move to the project directory:

```bash
cd Restaurant-Reviews-Sentiment-Analysis
```

Install dependencies:

```bash
pip install -r requirements.txt
```

---

## ▶️ Running the Project

Open Jupyter Notebook:

```bash
jupyter notebook
```

Then run:

```bash
TASK FINAL.ipynb
```

---

## 📋 Requirements

* Python 3.9+
* pandas
* numpy
* matplotlib
* seaborn
* nltk
* scikit-learn

---

## ⚠️ Important Note

Before running the notebook for the first time, download the NLTK stopwords package:

```python
import nltk
nltk.download('stopwords')
```
## 🎯 Model Performance

Accuracy:  0.73 %      
---

## 👨‍💻 Author

**Marco Emad**

Computer Science & Artificial Intelligence Student

Interested in:

* Machine Learning
* Data Science
* Natural Language Processing (NLP)

---

## 📜 License

This project is created for educational and learning purposes.
