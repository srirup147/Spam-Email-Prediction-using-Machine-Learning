#Spam Email Detection using Machine Learning

This project implements a supervised machine learning model to detect spam emails based on text features. The model is trained on a labeled dataset of spam and non-spam (ham) emails and achieves over **97% accuracy** on test data.

##Problem Statement
The goal is to classify incoming emails as **spam** or **not spam (ham)** based on the content of the email. This helps reduce unwanted and potentially harmful content from reaching users' inboxes.

##Features
- Text preprocessing and feature extraction (using TF-IDF)
- Supervised machine learning (classification)
- Evaluation using accuracy, precision, recall, F1-score
- Clean and modular Jupyter Notebook for experimentation

##Tools & Libraries Used
- **Python**
- **Pandas**, **NumPy** – Data handling and manipulation
- **scikit-learn** – Model building and evaluation
- **NLTK** – Text preprocessing
- **Jupyter Notebook** – Interactive development

## 📁 Project Structure
Spam-Email-Prediction
├── spam_email_detection.ipynb # Jupyter notebook with all steps
├── spam.csv # Dataset (can be downloaded from Kaggle)
├── README.md # Project documentation


## 🧪 How It Works

### 1. Data Preprocessing
- Load dataset (emails labeled as spam or ham)
- Clean and normalize text (remove stopwords, punctuation, lowercase)
- Convert text to numerical features using **TF-IDF Vectorizer**

### 2. Model Training
- Train a **Multinomial Naive Bayes** (or Logistic Regression) classifier
- Split data into training and test sets (e.g., 80/20 split)
- Fit the model and make predictions

### 3. Evaluation
- Calculate **accuracy**, **precision**, **recall**, **F1-score**
- Display confusion matrix
- Achieved:
  - **Training Accuracy**: 96.7%
  - **Test Accuracy**: 97.2%


