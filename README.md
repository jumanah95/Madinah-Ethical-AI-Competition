# 🕌 Madinah Ethical AI Competition
### Machine Learning for CCTV Crowd Count Estimation

A machine learning project developed for the **Madinah Ethical AI Competition**, focused on estimating missing crowd-count data from multiple CCTV cameras using historical numerical observations.

The challenge involves predicting missing people counts across different cameras and time intervals while following the competition's data-use constraints.

---

## 🎯 Project Overview

The competition provides numerical crowd-count data collected from multiple cameras in Madinah. Participants are required to estimate missing values under four different scenarios.

### Gap Types

| Scenario | Description |
|---|---|
| Forecast | Predicting crowd counts 1–15 minutes ahead for visible cameras |
| Hidden | Estimating counts for cameras hidden throughout a recording |
| Hidden-Future | Predicting future counts for hidden cameras |
| Missing | Recovering counts during temporary camera dropouts |

---

## 🧠 Approach

The solution uses machine learning and time-based feature engineering, with separate prediction strategies for different missing-data scenarios.

Key techniques include:

- Historical crowd-count analysis
- Time-series feature engineering
- Cross-camera information
- Gradient boosting regression
- Missing-value interpolation and correction
- Scenario-specific prediction pipelines

### Model Architecture

| Scenario | Approach |
|---|---|
| Forecast | HistGradientBoosting with historical and temporal features |
| Hidden | Cross-camera regression |
| Hidden-Future | Historical-only prediction with future horizon features |
| Missing | Linear interpolation with cross-camera correction |

---

## 📊 Results

**Public Leaderboard Score**

# 0.797

Lower scores indicate better performance in the competition's evaluation metric.

| Metric | Result |
|---|---:|
| Public Leaderboard Score | 0.797 |
| Previous Submission | 0.933 |
| Score Improvement | 0.136 |

*The score shown is the public leaderboard result and may differ from the final private leaderboard score.*

---

## 🛠️ Technologies

- Python
- Pandas
- NumPy
- Scikit-learn
- Jupyter Notebook
- Kaggle

**Main Model:** HistGradientBoostingRegressor

---


## 🔍 Key Challenges

- Handling different types of missing-data scenarios.
- Capturing temporal patterns in crowd movement.
- Using relationships between multiple cameras.
- Avoiding future-data leakage in forecasting scenarios.
- Generalizing predictions to cameras not present in the training data.

---

## 📌 Competition Context

**Competition:** Madinah Ethical AI Competition  
**Platform:** Kaggle  
**Task:** CCTV Crowd Count Estimation  
**Data Type:** Numerical time-series data

---

This repository presents the machine learning approach, experimental workflow, prediction strategies, and leaderboard results for the competition.
