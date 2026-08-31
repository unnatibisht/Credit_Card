# 💳 Credit Card Fraud Detection — EDA

---

## Exploratory Data Analysis of the Credit Card Fraud Detection dataset to understand transaction patterns, data quality, class imbalance, and potential fraud indicators.

---

## 📊 Dataset

- 284,807 transactions
- 31 columns
- 492 fraudulent transactions
- Fraud rate: 0.172%
- Target: "Class" — 0 = Genuine, 1 = Fraud
- "V1–V28" are anonymized PCA-transformed features

---

## 🔍 EDA & Cleaning

The analysis covers:

- Data quality and missing-value checks
- Duplicate detection and removal
- Class distribution
- Transaction amount and time analysis
- PCA feature distributions
- Correlation and outlier analysis
- Fraud vs. genuine transaction comparisons

A total of 1,081 duplicate rows were removed. Outliers were intentionally retained because extreme transactions may contain useful fraud-related information.

---

## 💡 Key Findings

- The dataset is highly imbalanced, with fraud representing only 0.17%.
- Transaction amounts are highly skewed.
- Several PCA features show clear differences between genuine and fraudulent transactions.
- V14, V17, V12, and V10 show particularly strong class separation.
- Accuracy alone is not suitable for fraud detection; metrics such as Precision, Recall, F1-score, ROC-AUC, and PR-AUC are recommended.

---

## 🛠️ Tools

"Python" · "Pandas" · "NumPy" · "Matplotlib" · "Seaborn" · "SciPy"
