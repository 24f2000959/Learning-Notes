<div align="center">
  <h1>Supervised learning</h1>
</div>

```
Vertical line --> │
Middle branch --> ├──
Last branch --> └──
wide brach --> ──────────────
```
# supervised learning hirearchy
```
                              Supervised_learning : 
                                        │ 
   ───────────────────────────────────────────────────────────────────
   │                                                                 │ 
Regression                                                       Classification                
   │                                                                  │
   ├──DummyRegressor(baseline model)                                  ├── Naive base(prbabilistic model) 
   ├──Linear Models                                                                ├── GaussianNB
           │                                                                       ├── BernoulliNB         
           ├──Linear regression                                                    ├── MultinomialNB
           ├──SGD regression                                                       ├── CategoricalNB 
           └──Polynomial regression                                                └── ComplementNB
   ├──Decision Tree                                                   ├── KNN
           └──DecisionTreeRegressor                                        ├── KNeighborsClassifier
   ├──MLP(multilayer perceptron) model                                     └── Radius NeighborsClassifier
                 └──MLPRegressor                                      ├──SVM   
                                                                           ├──SVC
                                                                           ├── NuSVC
                                                                           └── LinearSVC
                                                                      ├──Decision Tree
                                                                            └──DecisionTreeClassifier
                                                                      ├──MLP(multilayer perceptron) model
                                                                                       └──MLPClassifier 
             
```
```
Ensemble Learning
│
├── Voting
│
├── Bagging
│   └── Random Forest
│
└── Boosting
    ├── AdaBoost
    ├── Gradient Boosting
    ├── XGBoost
    ├── LightGBM
    └── CatBoost
```
# About Supervised Models
## Regression

## Classification
### Nave base classifier:

| Algorithm | Main use | Type of input/data |
|---|---|---|
| **GaussianNB** | Classification | Continuous numerical features |
| **BernoulliNB** | Classification | Binary features (`0/1`, True/False) |
| **MultinomialNB** | Classification | Counts/frequencies, commonly text |
| **CategoricalNB** | Classification | Categorical features |
| **ComplementNB** | Classification | Mainly text classification, especially imbalanced data |

### KNN:
1. KNeighborsClassifier
> It chooses a fixed number K of nearest neighbors.

2. RadiusNeighborsClassifier
> Instead of saying "give me exactly K neighbors", you say:"Give me all neighbors within this radius."

### SVM:

| Algorithm | Task | Boundary |
|---|---|---|
| `SVC` | Classification | Linear + non-linear kernels |
| `NuSVC` | Classification | Linear + non-linear kernels |
| `LinearSVC` | Classification | **Linear only** |



