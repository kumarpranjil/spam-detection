# 📧 Spam Detection System using Machine Learning

A **Spam Detection System** built using **Python, NLP, and Machine Learning** to classify messages as **Spam** or **Ham (Not Spam)**.

---

## 📌 Project Overview

This project uses **Natural Language Processing (NLP)** and **Machine Learning algorithms** to automatically detect whether a message is spam or not. It is trained on a labeled dataset of SMS messages and can predict new unseen messages in real-time.

---

## 🚀 Features

* 📩 Classifies messages as **Spam** or **Not Spam**
* 🧠 Uses NLP techniques for text preprocessing
* 🔍 TF-IDF vectorization for feature extraction
* 🤖 Machine Learning model (Naive Bayes)
* 💬 Interactive user input system
* 📊 High accuracy and efficient performance

---

## 🛠️ Technologies Used

* Python
* Pandas
* NumPy
* Scikit-learn
* NLTK (Natural Language Toolkit)
* Machine Learning (Naive Bayes)

---

## 📂 Dataset

* **SMS Spam Collection Dataset**
* Contains:

  * `label` → spam / ham
  * `message` → SMS text

👉 Available on Kaggle / UCI Machine Learning Repository

---

## ⚙️ How It Works

1. Load dataset
2. Clean and preprocess text:

   * Lowercasing
   * Removing punctuation
   * Removing stopwords
   * Stemming
3. Convert text into numerical form using **TF-IDF**
4. Split data into training and testing sets
5. Train model using **Multinomial Naive Bayes**
6. Evaluate model performance
7. Predict new messages using user input

---

## ▶️ How to Run

### 1️⃣ Install Dependencies

```bash
pip install pandas numpy scikit-learn nltk
```

### 2️⃣ Download NLTK Stopwords

```python
import nltk
nltk.download('stopwords')
```

### 3️⃣ Run the Script

```bash
python spam_detection.py
```

### 4️⃣ Enter Message

```
Enter a message: Congratulations! You won a prize
```

---

## 📊 Sample Output

```
Accuracy: 0.97

Enter a message: Free entry in a contes
```
