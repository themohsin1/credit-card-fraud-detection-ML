# 💳 Credit Card Fraud Detection (Machine Learning Project)

## 🧩 Project Overview
This project aims to detect fraudulent credit card transactions using Machine Learning.  
Because fraud cases are extremely rare, the dataset is highly **imbalanced**, so techniques like **SMOTE** and **class weighting** were used to handle this issue.

---

## ⚙️ Steps in the Project
1. **Load & explore the dataset**  
2. **Handle data imbalance** using SMOTE and class_weight  
3. **Train models** (Random Forest, etc.)  
4. **Evaluate** using Precision, Recall, F1-score, and ROC-AUC  
5. **Visualize** feature importances and confusion matrix  

---

## 📊 Dataset
**Source:** [Kaggle Credit Card Fraud Detection Dataset](https://www.kaggle.com/mlg-ulb/creditcardfraud)

- 284,807 transactions  
- 30 anonymized numerical features (V1–V28, Amount, Time)  
- Target column:  
  - `0` → Legitimate  
  - `1` → Fraud  

---

## 🧠 Techniques Used
- **SMOTE** for oversampling  
- **Random Forest Classifier** for detection  
- **ROC–AUC** and **Recall** for model evaluation  
- **Class weighting** as a fast SMOTE alternative  

---

## 🧪 Results
| Metric | Score |
|---------|--------|
| Accuracy | 99% |
| Precision (Fraud) | 0.88 |
| Recall (Fraud) | 0.86 |
| ROC–AUC | 0.98 |

The model successfully detects the majority of fraudulent transactions while minimizing false positives.

---

## ⚙️ Tech Stack
- Python  
- scikit-learn  
- pandas, numpy  
- seaborn, matplotlib  
- imbalanced-learn  

---

## 🚀 How to Run
1. Clone this repository  
   ```bash
   git clone https://github.com/themohsin1/credit-card-fraud-detection.git
   cd credit-card-fraud-detection
