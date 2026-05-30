# Customer Churn Prediction — Artificial Neural Network

## Overview
A feedforward Artificial Neural Network (ANN) developed to predict customer churn for a telecommunications company. The model identifies customers likely to discontinue the service, enabling proactive retention strategies. The goal is to identify customers likely to discontinue the service so that proactive retention strategies can be applied.

**Dataset:** 7,043 customers · 21 features

---

## Project Workflow
1. Data Understanding & Preparation
2. Exploratory Data Analysis (EDA)
3. Neural Network Modelling
4. Evaluation & Interpretation
5. Business Recommendations

---

## Key Findings from EDA
| Factor | Insight |
|---|---|
| Contract Type | Month-to-month customers churn the most |
| Monthly Charges | Higher charges = higher churn risk |
| Tenure | Shorter tenure = more likely to churn |

---

## Model Architecture
- Input Layer → all 30 processed features
- Hidden Layers → ReLU activation
- Output Layer → Sigmoid activation (binary classification)

---

## Results

The model achieved balanced performance while maintaining minimal overfitting, as indicated by the close training and validation accuracy scores.

| Metric | Score |
|---|---|
| Test Accuracy | 78.7% |
| Training Accuracy | 82.67% |
| Validation Accuracy | 79.82% |
| Precision | 62% |
| Recall | 50.8% |
| F1-Score | 55.9% |

---

## Techniques Used
- One-hot encoding & binary encoding
- StandardScaler for feature scaling
- Early Stopping (patience = 7) to prevent overfitting
- Confusion matrix analysis

---

## Tools & Libraries
Python · TensorFlow/Keras · pandas · NumPy · Matplotlib · Seaborn · Jupyter Notebook

---

## Business Impact
- Offer incentives to move month-to-month customers to longer contracts.
- Identify high-risk customers with high monthly charges and provide targeted retention offers.
