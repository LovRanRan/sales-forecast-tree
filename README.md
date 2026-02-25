# Sales Forecasting using Time-Aware Tree-Based Models

## 🎯 Objective
Develop a production-style time-series forecasting pipeline to predict daily retail sales while strictly preventing data leakage through chronological validation.

---

## 📊 Dataset
- Source: Rossmann Store Sales (Kaggle)
- Granularity: Daily sales
- Modeling scope: Single-store forecasting
- Time range: 2013–2015

---

## 🧠 Methodology

### 1️⃣ Data Preparation
- Filtered for open business days
- Sorted chronologically
- Removed closed days (Sales = 0 when Open = 0)

### 2️⃣ Feature Engineering (Leakage-Safe)
Engineered strictly past-only features:

- Lag features: 1, 7, 14, 30 days
- Rolling mean & rolling std (shifted)
- Calendar features: month, day, week, day-of-week
- Promotion & holiday indicators

All rolling and lag features used `.shift(1)` to ensure no future information leakage.

### 3️⃣ Time-Aware Split
- Chronological split
- Last 6 months reserved as holdout test set
- No random sampling

---

## 🤖 Models Compared

| Model | RMSE | MAE | R² |
|-------|------|------|------|
| Naive Lag-1 | 662.71 | 515.48 | 0.359 |
| Random Forest | 284.52 | 223.98 | 0.882 |
| Gradient Boosting | **278.08** | **223.71** | **0.887** |
| XGBoost | 280.54 | 227.53 | 0.885 |

---

## 📈 Results

- Gradient Boosting achieved best performance
- RMSE reduced by ~57% compared to naive baseline
- R² improved from 0.36 → 0.887
- Model successfully captured trend, seasonality, and promotional spikes

---

## 🔍 Model Interpretation (SHAP)

SHAP analysis revealed:

- Short-term lag features (lag_1, lag_7) were dominant predictors
- Rolling averages captured momentum effects
- Promotional indicators significantly increased sales
- Calendar features contributed to weekly and seasonal patterns

---

## 🏭 Production Considerations

To productionize:

- Retrain model weekly
- Monitor feature drift
- Use walk-forward validation
- Extend to multi-store grouped lag modeling
- Automate prediction pipeline via scheduled batch jobs

---

## 💬 Interview Talking Points

- Strict time-based validation to simulate real forecasting
- Leakage prevention via shifted rolling windows
- Ensemble tree models outperform naive persistence baseline
- SHAP used for interpretability and business insight extraction