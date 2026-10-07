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
   ├──Linear Models
           │
           ├──Linear regression
           ├──SGD regression
           └──Polynomial regression
```
# About Models
## Nave base classifier:

| Algorithm | Main use | Type of input/data |
|---|---|---|
| **GaussianNB** | Classification | Continuous numerical features |
| **BernoulliNB** | Classification | Binary features (`0/1`, True/False) |
| **MultinomialNB** | Classification | Counts/frequencies, commonly text |
| **CategoricalNB** | Classification | Categorical features |
| **ComplementNB** | Classification | Mainly text classification, especially imbalanced data |



