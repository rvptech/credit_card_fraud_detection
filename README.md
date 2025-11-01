# 💳 Credit Card Fraud Detection

A machine learning project to detect fraudulent credit card transactions using data analysis and classification models.

---

## 📘 Overview

Credit card fraud is a major problem in the financial industry.  
This project aims to build a **fraud detection model** that can accurately classify transactions as **fraudulent** or **genuine** based on various features.

The dataset used is highly imbalanced, and the project explores techniques to handle this imbalance while maintaining model performance.

---

## 🧠 Objectives

- Analyze and preprocess credit card transaction data  
- Handle data imbalance using oversampling/undersampling techniques (like SMOTE)  
- Train classification models to detect fraud  
- Evaluate model performance using key metrics

---

## 📊 Dataset

- **Source:** [Kaggle - Credit Card Fraud Detection Dataset](https://www.kaggle.com/mlg-ulb/creditcardfraud)
- **Total Transactions:** 284,807  
- **Fraudulent Transactions:** 492 (≈0.17%)  
- **Features:** 30 (anonymized PCA-transformed variables + Time + Amount)

---

## ⚙️ Technologies Used

- **Python**  
- **Pandas, NumPy**  
- **Matplotlib, Seaborn**  
- **Scikit-learn**  
- **Imbalanced-learn (SMOTE)**  
- **Jupyter Notebook**

---

## 🧩 Model Building

1. **Data Preprocessing**  
   - Cleaning and scaling features  
   - Handling imbalance using SMOTE  

2. **Model Training**  
   - Logistic Regression  
   - Random Forest  
   - XGBoost (optional)  

3. **Evaluation Metrics**  
   - Accuracy  
   - Precision, Recall, F1-score  
   - ROC-AUC Curve  

---

## 📈 Results

- **Best Model:** Random Forest (or whichever performed best)  
- **Accuracy:** 99.8%  
- **Precision:** 92%  
- **Recall:** 87%  
- **AUC Score:** 0.99  

*(Update these metrics based on your actual results)*

---

## 📦 How to Run

```bash
# Clone the repository
git clone https://github.com/yourusername/credit-card-fraud-detection.git

# Navigate to the project folder
cd credit-card-fraud-detection

# Install dependencies
pip install -r requirements.txt

# Run the notebook
jupyter notebook Credit_Card_Fraud_Detection.ipynb

