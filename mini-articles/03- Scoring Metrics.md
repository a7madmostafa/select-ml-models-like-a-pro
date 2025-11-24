# Scoring Metrics for Regression and Classification

When building machine learning models, **choosing the right scoring metric** is critical. It allows you to evaluate your model properly and make informed decisions during **hyperparameter tuning** and **model selection**.

![Scoring Metrics](../images/kfold_performance.png)

---

## 1️⃣ Regression Metrics

Regression models predict **continuous values**. Common metrics include:

| Metric | Description | Formula | When to Use |
|--------|-------------|---------|-------------|
| **Mean Absolute Error (MAE)** | Average absolute difference between predicted and actual values | $ \text{MAE} = \frac{1}{n}\sum_{i=1}^n \lvert y_i - \hat{y}_i \rvert $ | Use when all errors are equally important; less sensitive to outliers |
| **Mean Squared Error (MSE)** | Average squared difference between predicted and actual values | $ \text{MSE} = \frac{1}{n}\sum_{i=1}^n (y_i - \hat{y}_i)^2 $ | Penalizes larger errors more; useful when large errors are costly |
| **Root Mean Squared Error (RMSE)** | Square root of MSE | $ \text{RMSE} = \sqrt{\text{MSE}} $ | Interpretable in same units as target; similar use as MSE |
| **R-squared (R²)** | Proportion of variance explained by the model | $ R^2 = 1 - \frac{\sum_i (y_i - \hat{y}_i)^2}{\sum_i (y_i - \bar{y})^2} $ | Good for understanding model fit; sensitive to outliers |
| **Adjusted R²** | Adjusted for number of predictors | — | Use when comparing models with different number of features |

### 🔹 How to select for regression
- Use **MAE** when you care about average error magnitude.  
- Use **MSE / RMSE** when large errors are particularly bad.  
- Use **R² / Adjusted R²** for model comparison and overall fit.  
- If your data has outliers, **MAE** is more robust than MSE.  

---

## 2️⃣ Classification Metrics

Classification models predict **discrete labels**. Metrics depend on whether your classes are **balanced or imbalanced**.

### Confusion Matrix

|               | Predicted Positive | Predicted Negative |
|---------------|-----------------|-----------------|
| **Actual Positive** | True Positive (TP) | False Negative (FN) |
| **Actual Negative** | False Positive (FP) | True Negative (TN) |

Metrics derived from confusion matrix:

| Metric | Formula | When to Use |
|--------|---------|-------------|
| **Accuracy** | $ \frac{TP + TN}{TP + TN + FP + FN} $ | Use for **balanced classes** |
| **Precision** | $ \frac{TP}{TP + FP} $ | How many predicted positives are correct; use in **high FP cost** problems |
| **Recall (Sensitivity)** | $ \frac{TP}{TP + FN} $ | How many actual positives were detected; use in **high FN cost** problems |
| **F1-score** | $ 2 \cdot \frac{\text{Precision} \cdot \text{Recall}}{\text{Precision + Recall}} $ | Harmonic mean of precision & recall; use for **imbalanced data** |
| **ROC-AUC** | Area under ROC curve | Evaluate classifier’s ability to separate classes; insensitive to class imbalance |
| **Log Loss** | $ -\frac{1}{n} \sum_i y_i \log(\hat{p}_i) + (1-y_i) \log(1-\hat{p}_i) $ | Probabilistic prediction evaluation; penalizes wrong confident predictions |

### 🔹 How to select for classification
- **Balanced dataset:** Accuracy is usually enough.  
- **Imbalanced dataset:** Focus on **Precision, Recall, F1-score**, and **ROC-AUC**.  
- **High FP cost** (e.g., spam filter): prioritize **Precision**.  
- **High FN cost** (e.g., disease detection): prioritize **Recall**.  
- **Probabilistic outputs / ranking:** use **Log Loss** or **ROC-AUC**.

---

## 3️⃣ General Guidelines

1. **Know your business problem** — metric choice should reflect the real-world cost of errors.  
2. **Multiple metrics are okay** — don’t rely on a single metric for tuning.  
3. **Use cross-validation** — ensures metrics are robust and not biased by a single train/test split.  
4. **Metric alignment with optimization** — always tune models on the same metric used for evaluation.  


---

## 4️⃣ Example Use Cases

| Use Case | Task Type | Challenge / Consideration | Recommended Metric |
|----------|-----------|--------------------------|------------------|
| Predict house prices | Regression | Outliers in prices; need robust evaluation | **MAE** if outliers are present; **RMSE** if large errors are costly |
| Credit card fraud detection | Classification (imbalanced) | Fraud cases rare; high cost for false negatives | **Recall** (catch most frauds) or **F1-score**; **ROC-AUC** for overall model ranking |
| Sentiment analysis on reviews | Classification (text) | Balanced dataset, multiple classes possible | **Accuracy** or **F1-score** if class imbalance exists |
| Predict customer churn | Classification | Imbalanced dataset; business cost for missed churn | **F1-score** or **ROC-AUC** |
| Forecast product demand | Regression | Need to minimize large prediction errors | **RMSE** |
| Image classification (cats vs dogs) | Classification | Large dataset; high accuracy required | **Accuracy**, optionally **ROC-AUC** if probabilistic outputs |
| Predict patient readmission | Classification | Interpretability important; false negatives costly | **Recall** (capture as many at-risk patients as possible); **F1-score** for balance |
| Energy consumption prediction | Regression | Need interpretable and actionable predictions | **MAE** or **RMSE**; optionally **R²** for overall fit |


---

### 🔹 Summary Table

| Task | Recommended Metric |
|------|------------------|
| Regression, outliers present | MAE |
| Regression, large errors costly | RMSE |
| Regression, model fit comparison | R² / Adjusted R² |
| Classification, balanced | Accuracy |
| Classification, imbalanced | F1-score, ROC-AUC |
| Classification, high FP cost | Precision |
| Classification, high FN cost | Recall |
| Probabilistic predictions | Log Loss |
