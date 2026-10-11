## Train test split 
```python
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.20, random_state=20)
```
> For classification, use stratify=y so that the class proportions are approximately preserved in both subsets.
```python
from sklearn.model_selection import train_test_split

X_train, X_valid, y_train, y_valid = train_test_split(
    X,
    y,
    test_size=0.20,
    random_state=42,
    stratify=y
)
```
Your notebook's target counts are:
Class	Training dataset count
|1|	66,889|
|-|-------|
|2|	81,530|
|3|	60,839|
|4|	70,488|
- These counts show that all four classes have substantial representation. 
- The classes are not perfectly balanced, but there isn't an extreme imbalance either. Start with ordinary multiclass classification before trying 
- class weights or resampling.

# 1. Correct model parameters
These are reasonable starting grids for your four-class classification task. They are not guaranteed to be optimal; we will select the best values using validation Macro F1.
|Model	|Parameters|why|
|-------|----------|---|
|SVM|	C, kernel, gamma|	Controls regularization and the decision boundary|
|Random Forest|	n_estimators, max_depth, min_samples_split, min_samples_leaf|	Controls tree count and complexity|
|Logistic Regression|	C, solver|	Controls regularization and optimization|
|LightGBM	|n_estimators, learning_rate, num_leaves, max_depth	|Controls boosting and tree complexity|
|CatBoost	|iterations, learning_rate, depth, l2_leaf_reg	|Controls boosting, tree depth, and regularization|
|SGD Classifier|	alpha, penalty, loss|	Controls regularization and the classification objective|
