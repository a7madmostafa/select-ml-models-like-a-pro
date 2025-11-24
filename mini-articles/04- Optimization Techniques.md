# 🔍 Grid Search CV 



## 🎯 What Is Grid Search?
Grid Search is a systematic method to find the best hyperparameters for a machine learning model.  
It works by exhaustively trying every possible combination of parameters you specify.

## ⚙️ How Grid Search Works

1. **Choose a model**  
   Example: RandomForest, SVM, Logistic Regression.

2. **Define a parameter grid**  
   A dictionary where:
   - Keys = hyperparameter names  
   - Values = list of candidate values  
   Example:  
   `{'n_estimators': [50, 100], 'max_depth': [10, 20]}`

3. **Generate all combinations**  
   Every possible set of hyperparameters is tested.  
   Example:  
   2 × 2 = **4 combinations**

4. **Perform Cross-Validation (CV)**  
   For each combination:  
   - Split data into *k* folds  
   - Train on k−1 folds  
   - Test on the remaining fold  
   - Repeat for all folds  
   - Take the average score

5. **Select the best hyperparameters**  
   GridSearchCV picks the combination with the highest performance  
   (based on the `scoring` metric: accuracy, F1, ROC-AUC, etc.)

## ⭐ Advantages of Grid Search
- Simple and easy to understand  
- Ensures all combinations are tested  
- Works well with small–medium search spaces  

## ⚠️ Limitations
- Computationally expensive for many parameters  
- Slow for large datasets  
- Not efficient for large continuous parameter ranges  


## 🧠 When to Use Grid Search
- When your search space is small  
- When you need reliable and reproducible model tuning  
- When trying discrete parameter choices (e.g., 50/100/200 trees)

## 📌 Conclusion
Grid Search helps find the optimal hyperparameters by  
**testing all combinations + cross-validation**,  
ensuring a stable and robust model performance.


# 🎲 Randomized Search CV 



## 🎯 What Is Randomized Search?
Randomized Search CV is a hyperparameter tuning technique that **samples random combinations** of parameters instead of trying all possible combinations like Grid Search.

It is **faster**, **more efficient**, and works well with **large search spaces**.


## ⚙️ How Randomized Search Works

1. **Choose a model**  
   Example: RandomForest, SVM, XGBoost, Logistic Regression.

2. **Define a parameter distribution**  
   A dictionary where:
   - Keys = hyperparameter names  
   - Values = ranges, distributions, or lists  
   Example:  
   `{'n_estimators': [50, 100, 200], 'max_depth': range(5, 50)}`

3. **Set number of iterations (`n_iter`)**  
   This controls how many **random combinations** will be tested.  
   More iterations → better search (but slower).

4. **Random sampling**  
   RandomizedSearchCV randomly selects parameter combinations  
   from the distributions for each iteration.

5. **Cross-Validation for each sampled combination**  
   For every sampled set of parameters:  
   - Perform K-Fold CV  
   - Compute average score  
   - Keep the best combination


## ⭐ Advantages of Randomized Search
- Much **faster** than Grid Search  
- Can explore **large** parameter ranges  
- Good for **continuous** parameters (e.g., learning rate)  
- Finds good models with **fewer computations**  
- More flexible (supports distributions: uniform, log-uniform, etc.)


## ⚠️ Limitations
- Does **not guarantee** testing all combinations  
- Best combination might be missed  
- Results vary between runs unless `random_state` is set


## 🧠 When to Use Randomized Search
- When parameter space is large  
- When training is expensive  
- When continuous ranges are involved  
- When you want faster but still strong tuning performance  


## 📌 Conclusion
Randomized Search CV speeds up hyperparameter tuning by  
**randomly sampling combinations** and evaluating them with cross-validation,  
offering a great balance between **speed** and **model performance**.


# 🧠 Bayesian Search

+ Bayesian Optimization (a.k.a Bayesian Search) is a **smart hyperparameter tuning method** that learns from previous trials to select the next best hyperparameters. 
+ It is designed to **find the best hyperparameters with the fewest model evaluations**.

+ Imagine training a **Random Forest** model with hyperparameters like `n_estimators`, `max_depth`, and `min_samples_split`. 

Your goal: **maximize validation accuracy**.

**Step 1: Try a few random settings**  
- Pick 3–5 random hyperparameter sets.  
- Train the model and record performance.  

**Step 2: Make smarter guesses**  
- Predict which hyperparameters might perform better.  
- Balance:
  - **Exploitation** → Try hyperparameters that look promising  
  - **Exploration** → Try uncertain hyperparameters to learn more  
- The prediction model is the **surrogate**, and the rule picking the next hyperparameters is the **acquisition function**.  

**Step 3: Train → Evaluate → Update**  
1. Train model with suggested hyperparameters  
2. Measure performance  
3. Update surrogate with new results  
4. Repeat until iteration limit  

**Step 4: Pick the best hyperparameters**  
- Choose the hyperparameters with the **highest validation score**.  

**Key idea:**  
> Bayesian Search = *learn from previous trials to pick better hyperparameters next*, making tuning faster and smarter.


### 🤖 Theory Summary

#### 1️⃣ Surrogate / Prior Model
- A probabilistic model estimates the relationship:  
  **hyperparameters → performance score**  
- Common surrogates: Gaussian Process (GP), TPE, Random Forest  

#### 2️⃣ Acquisition Function
- Decides *where to search next*  
- Common functions:
  - Expected Improvement (EI)  
  - Upper Confidence Bound (UCB)  
  - Probability of Improvement (PI)  

#### 3️⃣ Iterative Search
For each iteration:
- Fit surrogate model on previous results  
- Use acquisition function to choose next hyperparameters  
- Train model, measure performance  
- Update surrogate  
- Repeat until convergence  

#### 4️⃣ Convergence
- Stop when maximum iterations or time is reached  
- Bayesian optimization typically finds good hyperparameters **faster** than Grid or Random Search  


### ⭐ Advantages
- Efficient: fewer trials than Grid/Random Search  
- Learns from previous evaluations  
- Works well for expensive models (XGBoost, Neural Nets)  
- Handles continuous & high-dimensional spaces  
- Often achieves better performance  

### ⚠️ Limitations
- More complex to implement  
- Slower per-iteration due to modeling overhead  
- Struggles with very noisy or extremely high-dimensional spaces  
- Harder to parallelize  


### 🧠 When to Use
- Expensive model training  
- Large or continuous hyperparameter spaces  
- Need higher accuracy with fewer evaluations  
- Advanced models (XGBoost, LightGBM, Deep Learning)


# ⚡ Hyperparameter Optimization Libraries: skopt vs Hyperopt vs Optuna

| Feature | **scikit-optimize (`skopt`)** | **Hyperopt** | **Optuna** |
|---------|-------------------------------|--------------|------------|
| **Approach** | Bayesian Optimization (Gaussian Processes by default), Random, Gradient-free | Bayesian Optimization (TPE), Random, Adaptive | Bayesian Optimization (TPE), Grid, Random, CMA-ES, multi-objective |
| **Parallelization** | Limited, mainly sequential | Yes, supports distributed search with MongoDB | Excellent, multi-threading, multi-process, multi-machine |
| **Ease of Use** | Simple, Scikit-learn-like syntax | Moderate, requires `fmin` and `space` definition | Very user-friendly, “define objective + suggest parameters” workflow |
| **Integration with ML** | Scikit-learn & custom functions | Any ML framework | Any ML framework (Scikit-learn, XGBoost, PyTorch, LightGBM) |
| **Conditional Hyperparameters** | Limited | Supported | Fully supported, very flexible |
| **Visualization** | Some plots (`skopt.plots`) | Minimal, mostly external tools | Rich built-in visualizations (`optuna.visualization`) |
| **Performance** | Good for small-medium problems | Good for small-medium problems | Very good for medium-large, scalable problems |
| **Community & Maintenance** | Medium, less active | Large, older but stable | Large, very active, modern features |
| **Best Use Case** | Quick Bayesian optimization with Scikit-learn | Classic TPE optimization for structured hyperparameters | Modern, flexible, scalable optimization for any ML framework |


### 🔹 Intuitive Summary
- **skopt** → Easy, Scikit-learn style, small datasets, simple hyperparameter spaces.  
- **Hyperopt** → Robust, handles conditional parameters, small to moderately complex problems.  
- **Optuna** → Modern, flexible, handles dynamic/conditional spaces, parallel/distributed tuning, visualization, ideal for scalable ML.
