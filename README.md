# 🏥 Hospital Stay Duration Prediction
### Healthcare Analytics – Machine Learning Capstone Project

![Python](https://img.shields.io/badge/Python-3.8%2B-blue?logo=python)
![scikit-learn](https://img.shields.io/badge/scikit--learn-ML-orange?logo=scikit-learn)
![Domain](https://img.shields.io/badge/Domain-Healthcare-green)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen)

---

## 📌 Overview

Predicting how long a patient will stay in a hospital is a critical operational challenge for healthcare providers. Accurate predictions help hospitals allocate beds, staff, and resources more efficiently — and ultimately improve patient outcomes.

This project builds and compares **8 machine learning classification models** to predict the length of a patient's hospital stay using a dataset of **318,438 real-world patient records** from hospitals across India.

---

## 🎯 Project Objectives

| Task | Description |
|------|-------------|
| **Task 1** | Comprehensive Exploratory Data Analysis (EDA) |
| **Task 2** | Build and evaluate multiple ML classification models |
| **Task 3** | Model comparison report with production recommendation |
| **Task 4** | Document challenges faced and techniques used |

---

## 📁 Project Structure

```
hospital-stay-prediction/
│
├── PRCP-1022-HospitalStayPred.ipynb   # Main notebook (EDA + Modelling)
├── hospitalstay.csv                    # Dataset (not included – see below)
└── README.md
```

---

## 📊 Dataset

- **Source:** Hospital patient records (India)
- **Size:** 318,438 rows × 18 columns
- **Target Variable:** `Stay` — length of hospital stay, bucketed into 11 ordinal classes:
  `0-10`, `11-20`, `21-30`, ..., `91-100`, `More than 100 Days`

### Key Features

| Feature | Type | Description |
|---------|------|-------------|
| `Hospital_type_code` | Categorical | Type of hospital |
| `Hospital_region_code` | Categorical | Region of the hospital |
| `Department` | Categorical | Department handling the case |
| `Ward_Type` | Categorical | Type of ward |
| `Ward_Facility_Code` | Categorical | Ward facility classification |
| `Type_of_Admission` | Categorical | Emergency / Trauma / Urgent |
| `Severity_of_Illness` | Categorical | Minor / Moderate / Extreme |
| `Age` | Ordinal Range | Patient age group (e.g. 21-30) |
| `Bed_Grade` | Ordinal | Quality grade of the bed |
| `Visitors_with_Patient` | Numerical | Number of visitors |
| `Admission_Deposit` | Numerical | Deposit paid at admission (₹) |
| `Available_Extra_Rooms_in_Hospital` | Numerical | Hospital capacity indicator |

---

## 🔍 Exploratory Data Analysis Highlights

- **Most common stay:** 11–20 days (~17% of admissions)
- **Top department:** Gynaecology (highest patient volume)
- **Most common age group:** 31–40 years
- **Severity vs Stay:** Extreme severity strongly correlates with longer stays
- **Admission Deposit:** Positive relationship with stay duration
- **Data Quality Issues Found:**
  - Excel date corruption: `'Nov-20'` stored instead of `'11-20'`
  - Minor missing values in `Bed_Grade` (0.04%) and `City_Code_Patient` (1.4%)

---

## ⚙️ Data Preprocessing

- **Missing value imputation:** Mode imputation for `Bed_Grade` and `City_Code_Patient`
- **Target encoding:** Ordinal integer mapping (0–10) preserving natural stay order
- **Feature engineering:**
  - `Age_Numeric` — midpoint derived from age range strings
  - `Deposit_per_Visitor` — admission deposit normalised by visitor count
- **Categorical encoding:** Label Encoding for nominal features
- **Scaling:** StandardScaler applied for distance-based models (LR, KNN, Naive Bayes)
- **Train/Test Split:** 80/20 stratified split
- **Sampling:** Ensemble models trained on a stratified 50,000-row sample to manage memory

---

## 🤖 Models Trained & Results

| Rank | Model | Accuracy | F1-Score (Weighted) |
|------|-------|----------|---------------------|
| 🥇 1 | **Gradient Boosting** | **~40.8%** | **~36.9%** |
| 2 | Decision Tree | ~38.2% | ~35.3% |
| 3 | Random Forest | ~38.2% | ~35.8% |
| 4 | Logistic Regression | ~37.8% | ~32.6% |
| 5 | Extra Trees | ~35.8% | ~34.1% |
| 6 | Naive Bayes | ~35.6% | ~31.0% |
| 7 | AdaBoost | ~34.2% | ~21.7% |
| 8 | K-Nearest Neighbours | ~33.7% | ~31.5% |

> **Note:** Predicting hospital stay across 11 ordinal classes is an inherently difficult problem. Accuracy in the 38–41% range is competitive for this task, especially without clinical data (lab results, diagnoses).

---

## ✅ Recommended Model: Gradient Boosting Classifier

**Why Gradient Boosting?**

- Highest accuracy and weighted F1-score among all 8 models
- Handles mixed feature types natively (no scaling required)
- Sequential boosting corrects previous errors — especially effective on imbalanced multi-class problems
- Robust to outliers in numerical features like `Admission_Deposit`
- Provides native feature importance for healthcare explainability

---

## 🚧 Challenges & Solutions

| Challenge | Technique Used |
|-----------|----------------|
| Excel date corruption in target column (`Nov-20` → `11-20`) | Direct string replacement |
| Missing values in `Bed_Grade` and `City_Code_Patient` | Mode imputation (MCAR assumption) |
| Ordinal multi-class target variable | Ordinal integer encoding + weighted F1 evaluation |
| Class imbalance across stay buckets | Stratified train-test split |
| High cardinality categorical features | Label Encoding (avoids dimensionality explosion) |
| Memory constraints on 318k-row dataset | Stratified 50,000-row training sample for ensemble models |

---

## 🔮 Future Improvements

1. **Hyperparameter tuning** with Optuna or GridSearchCV (target: >45% accuracy)
2. **SMOTE oversampling** for minority stay classes (81-100+ days) to improve recall
3. **XGBoost / LightGBM** for faster, scalable training on the full dataset
4. **Integrate clinical features** (lab results, diagnoses, procedures) for higher predictive power
5. **Ordinal regression models** to explicitly leverage the ordered nature of the target

---

## 🛠️ Tech Stack

- **Language:** Python 3.8+
- **Data:** pandas, NumPy
- **Visualisation:** Matplotlib, Seaborn
- **ML:** scikit-learn (Logistic Regression, Decision Tree, Random Forest, Extra Trees, Gradient Boosting, AdaBoost, KNN, Naive Bayes)
- **Environment:** Jupyter Notebook

---

## 🚀 Getting Started

```bash
# 1. Clone the repository
git clone https://github.com/your-username/hospital-stay-prediction.git
cd hospital-stay-prediction

# 2. Install dependencies
pip install numpy pandas matplotlib seaborn scikit-learn jupyter

# 3. Add the dataset
# Place hospitalstay.csv in the project root directory

# 4. Launch the notebook
jupyter notebook PRCP-1022-HospitalStayPred.ipynb
```

---

## 📄 License

This project is for educational purposes as part of a healthcare analytics capstone.
