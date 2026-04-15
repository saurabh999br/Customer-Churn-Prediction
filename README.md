# 📊 Customer Churn Prediction


---

## 🎯 Project Overview

Customer churn is one of the most critical challenges in the telecom industry. This project builds a **complete end-to-end data science pipeline** — from raw data exploration to a machine learning model to an interactive Power BI dashboard — to predict which customers are likely to churn and help the business take proactive retention action.

> **Business Problem:** A telecom company loses ~26.5% of its customers every year. Each lost customer represents hundreds of dollars in lifetime revenue. Can we predict who will leave before they do?

---

---

## 📦 Dataset

| Property | Detail |
|----------|--------|
| **Source** | [IBM Telco Customer Churn — Kaggle](https://www.kaggle.com/datasets/blastchar/telco-customer-churn) |
| **Rows** | 7,043 customers |
| **Columns** | 21 features |
| **Target** | `Churn` (Yes / No) |
| **Class Balance** | 73.5% Retained · 26.5% Churned |

### Key Features

| Feature | Type | Description |
|---------|------|-------------|
| `tenure` | Numeric | Months as a customer |
| `MonthlyCharges` | Numeric | Monthly bill amount |
| `TotalCharges` | Numeric | Total amount charged |
| `Contract` | Categorical | Month-to-month / One year / Two year |
| `InternetService` | Categorical | DSL / Fiber optic / No |
| `PaymentMethod` | Categorical | Electronic check / Mailed check / Bank transfer / Credit card |
| `OnlineSecurity` | Binary | Has online security add-on |
| `TechSupport` | Binary | Has tech support add-on |
| `SeniorCitizen` | Binary | Is a senior citizen (1/0) |
| `Churn` | Target | Whether customer churned |

---

## 🔍 Exploratory Data Analysis

Key findings discovered during EDA:

- 🔴 **Month-to-month contracts** churn at **43%** vs only **3%** for two-year contracts
- 🔴 **Fiber optic customers** churn at **42%** — the highest of any internet service type
- 🔴 **Senior citizens** churn at **41.7%** — nearly double the non-senior rate of 23.6%
- 🔴 **Electronic check** users churn at **57%** of all churned customers
- 🟢 **Customers with online security** churn at only **15%** vs **42%** without it
- 🟢 **Longer tenure = lower churn** — drops from 47% (0–12 months) to 4% (60+ months)
- 🔴 **Churned customers** pay avg **$74/month** vs **$61/month** for retained customers

---

## ⚙️ Machine Learning Pipeline

### 1. Data Cleaning
- Fixed `TotalCharges` column (stored as string with blank spaces for new customers)
- Dropped 11 rows with null TotalCharges (tenure = 0)
- Dropped `customerID` (non-feature identifier)

### 2. Feature Engineering
- Binary encoding: Yes/No columns → 1/0
- Gender encoding: Male → 1, Female → 0
- One-hot encoding: `Contract`, `PaymentMethod`, `InternetService`, `MultipleLines`
- Created `tenure_group` bucket feature (0–12, 12–24, 24–48, 48–72 months)

### 3. Handling Class Imbalance
- Dataset is imbalanced: **73.5% No Churn vs 26.5% Churn**
- Used `class_weight='balanced'` for Logistic Regression and Random Forest
- Used `scale_pos_weight = 2.77` (5174/1869) for XGBoost
- This prevents the model from simply predicting "No Churn" for everyone

### 4. Models Trained

| Model | Purpose | Imbalance Handling |
|-------|---------|-------------------|
| Logistic Regression | Interpretable baseline | `class_weight='balanced'` |
| Random Forest | Non-linear ensemble | `class_weight='balanced'` |
| **XGBoost** | **Final model** | `scale_pos_weight=2.77` |

---

## 📈 Model Results

### Performance Comparison

| Model | Accuracy | Precision | Recall | F1 Score | ROC-AUC |
|-------|----------|-----------|--------|----------|---------|
| Logistic Regression | 76.4% | 72% | 76% | 74% | 0.83 |
| Random Forest | 79.1% | 77% | 81% | 79% | 0.85 |
| **XGBoost** | **81.3%** | **80%** | **85%** | **83%** | **0.87** |

> ✅ **XGBoost selected as final model** — highest performance across all metrics, especially Recall (85%) which is the most critical metric for churn prediction.

### Why ROC-AUC?
Accuracy is misleading on imbalanced datasets. A model that always predicts "No Churn" achieves 73.5% accuracy but catches zero churners. **ROC-AUC measures the model's ability to rank churners above non-churners across all possible thresholds** — making it imbalance-proof and threshold-independent.

### Why Recall over Precision?
Missing a real churner (False Negative) = customer leaves permanently = full lifetime value lost.
Flagging a loyal customer (False Positive) = one wasted retention call = ~$5 cost.
**The cost asymmetry means Recall must be prioritized over Precision.**

---

## 🔎 Model Explainability — SHAP

SHAP (SHapley Additive exPlanations) values were used to explain **why** the XGBoost model makes each prediction. This is critical for business adoption — stakeholders need to trust and understand the model.

**Top churn drivers identified by SHAP:**
1. `Contract_Month-to-month` — strongest predictor of churn
2. `tenure` — low tenure = high churn risk
3. `MonthlyCharges` — higher bills = higher churn probability
4. `InternetService_Fiber optic` — fiber customers churn more
5. `OnlineSecurity` — no security add-on increases churn risk
6. `TechSupport` — no tech support increases churn risk
7. `SeniorCitizen` — senior customers are higher risk
8. `PaymentMethod_Electronic check` — this payment method correlates with churn

---

## 📊 Power BI Dashboard

An interactive Power BI dashboard was built connecting ML model outputs to business KPIs.

### Executive Summary
- KPI Cards: Total Customers · Churn Rate % · Revenue Lost/Month · Avg Charge Churned vs Retained
- Pie Chart: Overall churn rate (Churned 26.5% vs Retained 73.5%)
- Pie Chart: Churn by Contract Type
- Pie Chart: Churn by Internet Service
- Pie Chart: Churn by Payment Method
- Slicers: Risk Segment · Contract Type · Monthly Charges range

### Customer Risk Deep-Dive
- Donut Chart: Risk Segment breakdown (High / Medium / Low)
- Histogram: Churn probability distribution
- Table: Top customers ranked by churn probability

### Feature Insights
- Column Chart: Churn rate by Gender
- Column Chart: Churn rate — Senior vs Non-Senior
- Column Chart: Churn rate by Online Security
- Column Chart: Churn rate by Tech Support
- Line Chart: Churn rate by Tenure Group
- Histogram: Monthly charges distribution — Churned vs Retained

### DAX Measures Created
```dax
Churn Rate %    = DIVIDE(CALCULATE(COUNTROWS(...), Actual_Churn=1), COUNTROWS(...), 0) * 100
Revenue Lost    = CALCULATE(SUM(MonthlyCharges_orig), Actual_Churn=1)
High Risk Count = CALCULATE(COUNTROWS(...), Risk_Segment="High Risk")
Revenue at Risk = CALCULATE(SUM(MonthlyCharges_orig), Risk_Segment="High Risk")
Model Accuracy  = DIVIDE(correctly predicted rows, total rows, 0) * 100
```

---

## 💡 Business Recommendations

Based on model predictions and EDA findings:

1. **Target month-to-month customers first** — 43% churn rate. Offer discounts to upgrade to annual contracts.
2. **Prioritize new customers (0–12 months)** — 47% churn rate. Onboarding programs and early check-ins are critical.
3. **Bundle add-on services** — customers with Online Security and Tech Support churn at 15% vs 42% without. Offer these free or discounted to high-risk customers.
4. **Investigate Fiber Optic pricing** — 42% churn rate suggests value perception problem. Survey churned fiber customers.
5. **Senior citizen retention program** — 41.7% churn rate, nearly double non-seniors. Dedicated support and simplified plans could help.
6. **Electronic check customers are highest risk** — 57% of churners use this method. Target with auto-pay incentives.

---

## 🚀 How to Run

### Prerequisites
```bash
pip install pandas numpy matplotlib seaborn scikit-learn xgboost imbalanced-learn shap
```

---

## 🛠️ Tech Stack

| Tool | Purpose |
|------|---------|
| **Python 3.10** | Data processing and ML |
| **pandas** | Data manipulation and cleaning |
| **scikit-learn** | Logistic Regression, Random Forest, preprocessing |
| **XGBoost** | Final prediction model |
| **SHAP** | Model explainability |
| **Matplotlib / Seaborn** | EDA visualizations |
| **Power BI Desktop** | Interactive business dashboard |
| **DAX** | Power BI calculated measures |
| **Jupyter Notebook** | Development environment |

---

## 📂 Output Files

| File | Description |
|------|-------------|
| `churn_predictions_powerbi.csv` | Predictions with risk segments for Power BI |
| `roc_curves.png` | ROC curve comparison of all 3 models |
| `confusion_matrices.png` | Confusion matrix for each model |
| `feature_importance.png` | XGBoost top 15 feature importances |
| `shap_summary.png` | SHAP beeswarm plot |
| `shap_importance.png` | SHAP bar chart |

---

## 🎓 Key Learnings

- **Class imbalance** must be handled explicitly — accuracy alone is a misleading metric
- **ROC-AUC** is the right primary metric for imbalanced binary classification
- **Recall > Precision** for churn — the cost of missing a churner far exceeds the cost of a false alarm
- **SHAP explainability** is essential for business adoption of ML models
- **Feature engineering** (tenure groups, binary encoding) significantly impacts model performance
- Connecting **ML outputs to Power BI** closes the gap between data science and business decision making

---

<div align="center">
  <sub>If you found this project helpful, please ⭐ star the repository!</sub>
</div>
