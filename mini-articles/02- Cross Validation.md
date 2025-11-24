# 📝 Cross-Validation Types — Definitions & Comparison

## ***What is Cross-Validation?***
Cross-validation is a technique used to evaluate the performance of a machine learning model by partitioning the data into subsets, training the model on some subsets, and validating it on others. This helps ensure that the model generalizes well to unseen data and provides a more reliable estimate of its performance.

## ***Why Use Cross-Validation?***
- **Robust Performance Estimates:** Reduces the variance associated with a single train/test split.
- **Generalization:** Ensures that the model performs well on new, unseen data.
- **Model Selection:** Helps choose the most appropriate model for a given problem.

## ***Cross-Validation Types***
### 1️⃣ K-Fold Cross-Validation
- **Definition:** Split the dataset into `k` folds. Train on `k-1` folds and test on the remaining fold. Repeat for each fold.
- **Use Case:** Regression or balanced classification.
- **Pros:** Simple and widely used; reduces variance compared to a single train/test split.
- **Cons:** May give biased results for imbalanced classification.

![K-fold Cross Validation](../images/k-foldCV.png)

### 2️⃣ Repeated K-Fold Cross-Validation
- **Definition:** Repeat K-Fold CV multiple times with different random splits to reduce variance.
- **Use Case:** Small datasets needing more robust performance estimates.
- **Pros:** More stable estimate of model performance.
- **Cons:** Higher computational cost; may still not handle class imbalance.

![Repeated K-fold Cross Validation](../images/repeatedkfoldcv.png)

### 3️⃣ Stratified K-Fold Cross-Validation
- **Definition:** Ensures each fold maintains the **same class proportion** as the original dataset.
- **Use Case:** Classification tasks, especially with imbalanced classes.
- **Pros:** Fair evaluation for imbalanced classification.
- **Cons:** Only works for classification, not regression.

![Stratified K-fold Cross Validation](../images/stratified_cv.png)

### 4️⃣ Repeated Stratified K-Fold Cross-Validation
- **Definition:** Combines repetition with stratification. Performs Stratified K-Fold multiple times with different random splits.
- **Use Case:** Small datasets in classification tasks with imbalanced classes.
- **Pros:** Most stable and reliable performance estimate for imbalanced classification.
- **Cons:** Higher computational cost.

![Repeated Stratified K-fold Cross Validation](../images/repeated_stratified_kfold.png)

### ⚡ Comparison Table

| Type                     | Use Case                                    | Preserves Class Proportion | Variance Reduction | Computational Cost |
|--------------------------|--------------------------------------------|---------------------------|-----------------|-----------------|
| K-Fold                   | Regression / balanced classification       | ❌                         | Medium           | Low              |
| Repeated K-Fold          | Small dataset, robust estimate             | ❌                         | High             | Medium-High      |
| Stratified K-Fold        | Classification, imbalanced classes        | ✅                         | Medium           | Low              |
| Repeated Stratified K-Fold | Small, imbalanced classification          | ✅                         | High             | Medium-High      |

### 5️⃣ Leave-One-Out Cross-Validation (LOOCV)
- **Definition:** Each observation is used once as a test set while the rest form the training set.
- **Use Case:** Very small datasets.
- **Pros:** Simple and fast; suitable for small datasets.
- **Cons:** High variance; may not handle class imbalance.  

![Leave-One-Out Cross Validation](../images/LOOCV.png)

### 6️⃣ Leave-P-Out Cross-Validation
- **Definition:** Similar to LOOCV but leaves out `p` observations for testing.
- **Use Case:** Small datasets.

### 7️⃣ Time Series Cross-Validation
- **Definition:** Uses past data to predict future data, maintaining temporal order.
- **Use Case:** Forecasting, time series analysis.
- We `cannot choose random samples` and assign them to either the test set or the train set because it makes no sense to use the values from the future to forecast values in the past. 
- There is a `temporal dependency` between observations, and we must preserve that relation during testing.

![Time Series Cross Validation](../images/time_series_cv.png)