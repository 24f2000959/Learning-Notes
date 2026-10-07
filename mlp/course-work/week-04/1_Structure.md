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
   ──────────────────────────────────────────────────────────────────────────────────────────────────────────────
   │                                                                                                            │ 
Regression                                                                                                Classification                
   │                                                                                                          │
   ├──DummyRegressor(baseline model)                                                                          ├── Naive base(prbabilistic model) 
   ├──Linear Models                                                                                                           ├── GaussianNB
           │                                                                                                                  ├── BernoulliNB         
           ├──Linear regression                                                                                               ├── MultinomialNB
           ├──SGD regression                                                                                                  ├── CategoricalNB 
           └──Polynomial regression                                                                                           └── ComplementNB
                                                                                                              ├── KNN
                                                                                                                    ├── KNeighborsClassifier
                                                                                                                    └── RadiusNeighborsClassifier
             
             
             
             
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



