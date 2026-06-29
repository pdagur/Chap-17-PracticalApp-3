



# Bank Marketing: Comparing Classifiers

> Comparing KNN, Logistic Regression, Decision Trees, and SVM on the UCI Bank Marketing Dataset

GITHUB URL:
https://github.com/pdagur/Chap-17-PracticalApp-3/blob/bc373e34cc9d7af0c989546fbc7149b1ba3355ca/Practical3-Compare_Classifiers_1.ipynb


---

## Business Problem

A Portuguese bank runs telephone marketing campaigns to sell term deposits. Calling everyone is costly and inefficient.

Goal: Predict *before* a call whether a client will subscribe (`yes`/`no`), so the bank can target high-probability customers — reducing wasted calls and increasing conversion rates.

---

## Dataset at a Glance

- **Source:** UCI Bank Marketing Dataset (`bank-additional-full.csv`)
- **Records:** 41,188 | **Features:** 20 input variables + 1 target (`y`)
- **Campaigns:** 17 (May 2008 – November 2010)
- **No missing values** across all columns

### Target Variable Distribution

| Class | Count | Share |
|---|---|---|
| No (0) | 36,548 | 88.7% |
| Yes (1) | 4,640 | 11.3% |

**Note:** The dataset is highly imbalanced — the naive baseline (always predict "No") = **88.76% accuracy**. Models must beat this to add value.

**Note:** `duration` is excluded — call duration is unknown before a call is made (data leakage).

---

## Model Comparison Results

### Baseline (Bank Client Features Only)

| Model | Train Time (s) | Train Acc | Test Acc |
|---|---|---|---|
| Logistic Regression | 0.21 | 88.72% | 88.76% |
| KNN | 0.007 | 89.17% | 87.99% |
| Decision Tree | 0.085 | 91.80% | 86.24% |
| SVM | 8.04 | 88.72% | 88.76% |

### Tuned Models (All Features + GridSearchCV, scored by ROC-AUC)

| Model | Best Params | CV AUC | Test AUC |
|---|---|---|---|
| KNN | `n_neighbors=31` | 0.777 | 0.771 |
| Decision Tree | `max_depth=7` | 0.784 | 0.765 |

---

## Key Findings

- **Accuracy is misleading** — due to class imbalance, ROC-AUC is the correct metric.
- **Bank features alone are weak** — adding economic and campaign history features significantly improves performance.
- **Decision Tree overfits** — highest train accuracy (91.8%) but lowest test accuracy (86.2%). Regularization via `max_depth` is essential.
- **SVM is impractical** — 8x slower than Logistic Regression for identical results.
- **KNN is fast but limited** — struggles with high-dimensional, imbalanced data.

---

## Next Steps and Recommendations

1. **Use ROC-AUC or F1** as the primary metric — not accuracy.
2. **Address class imbalance** via `class_weight='balanced'` or SMOTE oversampling.
3. **Try ensemble models** — Random Forest and Gradient Boosting (XGBoost/LightGBM) are natural next steps.
4. **Expand hyperparameter search** — especially for Logistic Regression (`C`, `solver`) and SVM (`kernel`, `gamma`).
5. **Focus on Recall for "Yes"** — the bank's goal is to find subscribers, so missing a potential customer is costlier than a false positive.
6. **Retrain periodically** — economic features like `euribor3m` are time-sensitive and model performance will degrade without fresh data.

---

*Dataset: Moro et al., 2014 — "A Data-Driven Approach to Predict the Success of Bank Telemarketing." Decision Support Systems, Elsevier.*
