# 🔍 Grid Search CV 



## 🎯 What Is Grid Search?
Grid Search is a systematic method to find the best hyperparameters for a machine learning model.  
It works by exhaustively trying every possible combination of parameters you specify.

## ⚙️ How Grid Search Works

1. **Choose a model**  
   Example: RandomForest, SVM, Logistic Regression.

2. **Define a parameter grid**  
The parameter grid can be defined in **two forms**:

   ###  Single dictionary
   - Keys represent hyperparameter names  
   - Values represent lists of candidate values  
   - Used When all hyperparameters are compatible with each other

    Example:  
   ```
   {
    'n_estimators': [50, 100],
    'max_depth': [10, 20]
    }
   ```

   ###  List of dictionaries
   - Each dictionary represents a separate search space
   - Grid search is performed independently for each dictionary
   - Prevents invalid or meaningless hyperparameter combinations

    Example:  
   ```
   [
    {'kernel': ['linear'], 'C': [0.1, 1, 10]},
    {'kernel': ['rbf'], 'C': [0.1, 1], 'gamma': [0.01, 0.1]}
   ]
   ```
  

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

---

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

---

# 🧠 Bayesian Search (Bayesian Optimization)

Bayesian Optimization is a **smart hyperparameter tuning method** that learns from previous trials to select the next best hyperparameters.
It is designed to **find the best hyperparameters with the fewest model evaluations**.


## **Step 1: Try a few random settings**

* Pick 3–5 random hyperparameter sets.
* Train the model and record performance.

> These initial trials give the optimizer some data to start learning.


## **Step 2: Make smarter guesses**

* Predict which hyperparameters might perform better using a **surrogate model**.
* Balance:

  * **Exploitation** → Choose hyperparameters predicted to perform well
  * **Exploration** → Try hyperparameters with high uncertainty to learn more
* The next hyperparameters are selected using an **acquisition function**.


### 1️⃣ Surrogate Model

A **surrogate model** is a **probabilistic model** that approximates the relationship between hyperparameters and model performance:

$$
\text{validation score} \approx f(\text{hyperparameters})
$$

#### 🔹 Why "Surrogate"?

* It **replaces the expensive real model** to quickly estimate performance.
* Training the actual model every time is costly, so the surrogate is a **cheap approximation**.

#### 🔹 How it works

1. Start with **initial random trials**.
2. Train the surrogate on these results:

   * Input: hyperparameter values
   * Output: validation performance
3. Predict performance for **untried hyperparameters** without training the real model.


### 2️⃣ Acquisition Function

The **acquisition function** decides **which hyperparameters to try next**, balancing:

| Strategy         | Description                                                          |
| ---------------- | -------------------------------------------------------------------- |
| **Exploitation** | Pick hyperparameters predicted to perform well (from the surrogate). |
| **Exploration**  | Pick hyperparameters with high uncertainty to learn more.            |

> It uses predicted performance **and** uncertainty to guide the search.


## **Step 3: Train → Evaluate → Update**

1. Train the real model with the suggested hyperparameters
2. Measure performance (this is the costly step)
3. Update the surrogate with the new result
4. Repeat until maximum iterations or convergence


### ⭐ Advantages

* Fewer trials than Grid/Random Search
* Learns from previous evaluations
* Works well for expensive models (XGBoost, Neural Networks)
* Handles continuous & high-dimensional spaces
* Often achieves better performance


### ⚠️ Limitations

* More complex to implement
* Slower per iteration due to modeling overhead
* Struggles with very noisy or extremely high-dimensional spaces
* Harder to parallelize


### 🧠 When to Use

* Expensive model training
* Large or continuous hyperparameter spaces
* Need higher accuracy with fewer evaluations
* Advanced models (XGBoost, LightGBM, Deep Learning)


## ⚡ Bayesian Search Libraries: skopt vs Optuna

| Feature                         | **scikit-optimize (`skopt`)**                                                | **Optuna**                                                           |
| ------------------------------- | ---------------------------------------------------------------------------- | -------------------------------------------------------------------- |
| **Approach**                    | Bayesian Optimization (Gaussian Processes by default), Random, Gradient-free | Bayesian Optimization (TPE), Random, CMA-ES, multi-objective         |
| **Parallelization**             | Limited, mainly sequential                                                   | Excellent, multi-threading, multi-process, multi-machine             |
| **Ease of Use**                 | Simple, Scikit-learn-like syntax                                             | Very user-friendly, “define objective + suggest parameters” workflow |
| **Integration with ML**         | Scikit-learn & custom functions                                              | Any ML framework (Scikit-learn, XGBoost, PyTorch, LightGBM)          |
| **Conditional Hyperparameters** | Limited                                                                      | Fully supported, very flexible                                       |
| **Visualization**               | Some plots (`skopt.plots`)                                                   | Rich built-in visualizations (`optuna.visualization`)                |
| **Performance**                 | Good for small-medium problems                                               | Very good for medium-large, scalable problems                        |
| **Community & Maintenance**     | Medium, less active                                                          | Large, very active, modern features                                  |
| **Best Use Case**               | Quick Bayesian optimization with Scikit-learn                                | Modern, flexible, scalable optimization for any ML framework         |


### 🔹 Intuitive Summary

* **skopt** → Easy to use, Scikit-learn style, best for small datasets and simple hyperparameter spaces
* **Optuna** → Modern, flexible, supports dynamic/condi
