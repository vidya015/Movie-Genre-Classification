# 🎬 Movie Genre Classification using NLP and Machine Learning

## 📌 Project Overview

This project builds an end-to-end **Movie Genre Classification System** using **Natural Language Processing (NLP)** and **Machine Learning**. Movie data is collected from the **TMDB (The Movie Database) API**, preprocessed using NLP techniques, converted into numerical features with **TF-IDF**, and classified into movie genres using multiple machine learning algorithms.

---

## 🚀 Features

- Collects movie data from the TMDB API
- Performs Exploratory Data Analysis (EDA)
- Cleans and preprocesses movie overviews
- Converts Genre IDs into Genre Names
- Extracts text features using TF-IDF
- Trains multiple Machine Learning models
- Compares model performance
- Evaluates models using standard classification metrics

---

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Requests
- NLTK
- Scikit-learn
- Matplotlib
- Joblib
- Jupyter Notebook

---

## 📂 Project Structure

```
Movie-Genre-Classification/
│
├── data/
│   ├── raw_movies.csv
│   └── processed_movies.csv
│
├── models/
│   ├── logistic_regression.pkl
│   ├── naive_bayes.pkl
│   └── linear_svm.pkl
│
├── notebooks/
│   ├── 01_Data_Collection.ipynb
│   ├── 02_EDA.ipynb
│   ├── 03_Text_Preprocessing.ipynb
│   ├── 04_Feature_Engineering.ipynb
│   ├── 05_Model_Training.ipynb
│   └── 06_Model_Evaluation.ipynb
│
├── requirements.txt
├── README.md
├── LICENSE
└── .gitignore
```

---

## 📊 Workflow

1. Data Collection using TMDB API
2. Data Cleaning and EDA
3. Text Preprocessing
   - Lowercasing
   - Remove HTML Tags
   - Remove URLs
   - Remove Punctuation
   - Remove Stopwords
   - Tokenization
   - Stemming
4. Feature Engineering using TF-IDF
5. Train-Test Split
6. Model Training
7. Model Evaluation
8. Performance Comparison

---

## 🤖 Machine Learning Models

- Multinomial Naive Bayes
- Logistic Regression
- Linear Support Vector Machine (Linear SVM)

---

## 📈 Evaluation Metrics

The models are evaluated using:

- Accuracy
- Precision
- Recall
- F1-Score
- Classification Report
- Confusion Matrix

---

## 📥 Dataset

Movie data is collected using the **TMDB (The Movie Database) API**.

The dataset contains:

- Movie Title
- Movie Overview
- Genre IDs
- Processed Text
- Genre Labels

---

## ▶️ How to Run the Project

### Clone the repository

```bash
git clone https://github.com/your-username/Movie-Genre-Classification.git
```

### Install dependencies

```bash
pip install -r requirements.txt
```

### Launch Jupyter Notebook

```bash
jupyter notebook
```

Open the notebooks in order:

1. 01_Data_Collection.ipynb
2. 02_EDA.ipynb
3. 03_Text_Preprocessing.ipynb
4. 04_Feature_Engineering.ipynb
5. 05_Model_Training.ipynb
6. 06_Model_Evaluation.ipynb

---

## 📌 Future Improvements

- Collect a larger dataset (1000+ movies)
- Fine-tune hyperparameters
- Apply Deep Learning models
- Use Transformer models such as BERT
- Deploy the model using Flask or Streamlit

---

## 👩‍💻 Author

**Vidya Yadagond**

AI & Machine Learning Enthusiast

---

