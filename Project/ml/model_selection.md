# Machine Learning Model Selection Guide
## Which Model to Use, When to Use It, and in What Order

# 1. First Identify the Problem Type

Machine learning problems are divided into different categories.

```text
Machine Learning Problem
│
├── 1. Supervised Learning
│   ├── Classification → Predict a category or class
│   └── Regression → Predict a numerical value
│
├── 2. Unsupervised Learning
│   ├── Clustering → Discover groups in data
│   ├── Dimensionality Reduction → Reduce the number of features
│   └── Association Rules → Discover item relationships
│
├── 3. Time Series Forecasting
│   └── Predict future values using time-ordered data
│
├── 4. Anomaly Detection
│   └── Identify unusual observations
│
└── 5. Reinforcement Learning
    └── Learn actions through rewards and penalties
```

---

# 2. Classification: Which Models Should I Use?

**Goal:** Predict a class, category, or label.

Examples:
- Spam or not spam
- Disease or no disease
- Customer will leave or stay
- Fraudulent or legitimate transaction
- Predict one of several product categories

## Recommended Model Selection Order

```text
Classification Dataset
│
├── Step 1: Establish a baseline
│   ├── DummyClassifier
│   └── Logistic Regression
│
├── Step 2: Test simple nonlinear patterns
│   ├── Decision Tree
│   └── K-Nearest Neighbors (KNN)
│
├── Step 3: Test alternative approaches
│   ├── Naive Bayes
│   └── Support Vector Machine (SVM)
│
├── Step 4: Test tree ensembles
│   ├── Random Forest
│   └── Extra Trees
│
├── Step 5: Test boosting
│   ├── CatBoost
│   ├── XGBoost
│   ├── LightGBM
│   └── Gradient Boosting
│
├── Step 6: Tune the promising models
│   ├── GridSearchCV
│   ├── RandomizedSearchCV
│   └── Bayesian Optimization / Optuna
│
└── Step 7: Consider combining models
    ├── Voting Classifier
    └── Stacking Classifier
```

## When Should I Use Each Classification Model?

| Model | Use it when... |
|---|---|
| Dummy Classifier | You need a baseline to beat. |
| Logistic Regression | You want a fast, interpretable baseline, especially when the decision boundary may be approximately linear. |
| Decision Tree | You want interpretable nonlinear decision rules. |
| KNN | Nearby observations may have similar labels and the dataset is not too large. |
| Naive Bayes | You want a fast probabilistic baseline, especially for text classification. |
| SVM | The dataset is small or medium-sized and a maximum-margin boundary may work well. Scale features for most SVM setups. |
| Random Forest | You want a strong general-purpose model for tabular data with nonlinear relationships. |
| Extra Trees | You want another randomized tree-ensemble candidate. |
| CatBoost | You have tabular data, particularly when categorical features are important. |
| XGBoost | You want a flexible, powerful gradient-boosted tree model. |
| LightGBM | You have larger tabular datasets and want efficient gradient boosting. |
| MLP | You have enough data and want to test a neural network on structured features. |
| Voting | Several good models make complementary predictions. |
| Stacking | You want to learn how to combine different models using out-of-fold predictions. |

### Special Cases in Classification

```text
Classification Dataset
│
├── Text Classification
│   ├── TF-IDF + Naive Bayes
│   ├── TF-IDF + Logistic Regression
│   └── Transformer Models
│
├── Image Classification
│   ├── CNN
│   └── Vision Transformer
│
├── Highly Imbalanced Classes
│   ├── Logistic Regression with class_weight
│   ├── Random Forest with class_weight
│   ├── CatBoost / XGBoost with suitable class weights
│   └── Evaluate using Precision, Recall, F1, PR-AUC
│
└── Very Large Tabular Dataset
    ├── LightGBM
    ├── XGBoost
    └── CatBoost
```

**Important:** These are candidate models, not guaranteed rankings. Always compare them using validation data and a metric appropriate to your objective.

---

# 3. Regression: Which Models Should I Use?

**Goal:** Predict a continuous numerical value.

Examples:
- House prices
- Equipment selling prices
- Sales revenue
- Delivery time
- Temperature

## Recommended Model Selection Order

```text
Regression Dataset
│
├── Step 1: Establish a baseline
│   ├── DummyRegressor
│   └── Linear Regression
│
├── Step 2: Test regularized linear models
│   ├── Ridge Regression
│   ├── Lasso Regression
│   └── Elastic Net
│
├── Step 3: Test nonlinear relationships
│   ├── Decision Tree Regressor
│   ├── Random Forest Regressor
│   └── Extra Trees Regressor
│
├── Step 4: Test boosting
│   ├── CatBoost Regressor
│   ├── XGBoost Regressor
│   ├── LightGBM Regressor
│   └── Gradient Boosting Regressor
│
├── Step 5: Test other candidates if appropriate
│   ├── Random Forest Alternatives
│   ├── Support Vector Regression (SVR)
│   ├── KNN Regressor
│   └── Neural Network Regressor
│
├── Step 6: Hyperparameter Tuning
│
└── Step 7: Ensembling, if validation supports it
    ├── Voting Regressor
    └── Stacking Regressor
```

## When Should I Use Each Regression Model?

| Model | Use it when... |
|---|---|
| Dummy Regressor | You need a simple benchmark. |
| Linear Regression | Relationships are approximately linear. |
| Ridge | You have correlated features and want L2 regularization. |
| Lasso | You want L1 regularization, which can shrink some coefficients to zero. |
| Elastic Net | You want a combination of L1 and L2 regularization. |
| Decision Tree Regressor | You expect nonlinear rules and want a relatively interpretable model. |
| Random Forest Regressor | You want a robust nonlinear tabular-data baseline. |
| Extra Trees Regressor | You want to test a more randomized tree ensemble. |
| CatBoost Regressor | You have tabular data with potentially important categorical features. |
| XGBoost Regressor | You want a flexible boosted-tree model. |
| LightGBM Regressor | You want efficient boosting, particularly on larger datasets. |
| SVR | You have relatively small or medium-sized data and want to model nonlinear patterns using kernels. |
| KNN Regressor | Similar observations are likely to have similar numerical outcomes. |
| Neural Network Regressor | You have sufficient data and reason to expect a neural network to be competitive. |

### Special Case: Skewed Regression Targets

```text
Regression Target
│
├── Approximately symmetric
│   └── Start with the original target
│
├── Strongly right-skewed and positive
│   ├── Consider log1p transformation
│   ├── Linear / Ridge / Lasso
│   └── Compare suitable tree-boosting models
│
└── Many zero values or negative values
    └── Choose a transformation and loss function
        appropriate for the target's actual distribution
```

Do not automatically transform the target. Select the evaluation metric first, then determine whether a transformation helps.

---

# 4. Clustering: Which Models Should I Use?

**Goal:** Discover groups without using known target labels.

Examples:
- Customer segmentation
- Grouping similar products
- Finding communities of similar observations

## Recommended Model Selection Order

```text
Clustering Dataset
│
├── Step 1: Inspect and scale features when appropriate
│
├── Step 2: Try K-Means
│
├── Step 3: Choose alternatives based on data structure
│   ├── Hierarchical Clustering
│   ├── Gaussian Mixture Model (GMM)
│   ├── DBSCAN
│   └── HDBSCAN
│
└── Step 4: Evaluate clusters
    ├── Silhouette Score
    ├── Davies-Bouldin Index
    ├── Calinski-Harabasz Index
    └── Domain-specific usefulness
```

| Model | Use it when... |
|---|---|
| K-Means | You expect compact clusters and can choose a reasonable number of clusters. |
| Hierarchical Clustering | You want a hierarchy of groups. |
| DBSCAN | You expect irregularly shaped clusters and want to identify noise points. |
| HDBSCAN | Cluster densities vary and you want a density-based approach. |
| Gaussian Mixture Model | You want probabilistic cluster assignments. |
| Spectral Clustering | Relationships between observations are better captured by a similarity graph. |
| BIRCH | You want incremental clustering for large datasets. |

---

# 5. Dimensionality Reduction: Which Models Should I Use?

**Goal:** Reduce the number of features while retaining useful information or structure.

```text
High-Dimensional Dataset
│
├── Need linear dimensionality reduction?
│   ├── PCA
│   ├── Truncated SVD
│   └── Factor Analysis
│
├── Need nonlinear visualization?
│   ├── UMAP
│   └── t-SNE
│
├── Need independent latent components?
│   └── ICA
│
├── Need nonnegative parts-based representations?
│   └── NMF
│
└── Need learned nonlinear representations?
    └── Autoencoder
```

| Method | Use it when... |
|---|---|
| PCA | You want a compact linear representation of numerical features. |
| Truncated SVD | You have sparse high-dimensional data, such as TF-IDF matrices. |
| UMAP | You want a low-dimensional representation that can preserve useful local structure. |
| t-SNE | You want to visualize local neighborhood structure, commonly in 2D or 3D. |
| ICA | You want statistically independent components. |
| NMF | Your data are nonnegative and parts-based representations are useful. |
| Autoencoder | You have sufficient data and want a learned nonlinear representation. |

---

# 6. Time Series Forecasting: Which Models Should I Use?

**Goal:** Predict future observations using time-ordered data.

Examples:
- Daily sales
- Stock demand
- Electricity consumption
- Monthly revenue

```text
Time Series Dataset
│
├── Step 1: Establish a naive baseline
│   ├── Last Value
│   └── Seasonal Naive Forecast
│
├── Step 2: Test statistical models
│   ├── Exponential Smoothing
│   ├── ARIMA
│   ├── SARIMA
│   └── SARIMAX
│
├── Step 3: If using external features or lag features
│   ├── Linear Regression
│   ├── Random Forest Regressor
│   ├── XGBoost
│   ├── LightGBM
│   └── CatBoost
│
└── Step 4: If sequential complexity and data volume justify it
    ├── LSTM / GRU
    ├── Temporal Convolutional Network
    └── Time Series Transformer
```

| Model | Use it when... |
|---|---|
| Naive Forecast | You need a simple benchmark. |
| Exponential Smoothing | Recent observations and trend or seasonality are useful. |
| ARIMA | Autocorrelation and statistical time-series structure are important. |
| SARIMA | You have seasonal patterns. |
| SARIMAX | You want seasonal modeling plus external explanatory variables. |
| Boosted Trees | You can create useful lag, calendar, and external features. |
| LSTM / GRU | You have sufficient sequential data and a reason to test recurrent neural networks. |

**Important:** Keep the chronological order during splitting and validation. Random train-test splitting is usually inappropriate for forecasting future values.

---

# 7. Anomaly Detection: Which Models Should I Use?

**Goal:** Find observations that differ significantly from normal behavior.

Examples:
- Fraud detection
- Sensor faults
- Unusual transactions
- Manufacturing defects

```text
Anomaly Detection
│
├── Simple statistical baseline
│   ├── Z-Score
│   └── IQR
│
├── General-purpose unsupervised models
│   ├── Isolation Forest
│   ├── Local Outlier Factor (LOF)
│   └── One-Class SVM
│
├── Density-based approaches
│   └── DBSCAN
│
└── Complex data or learned representations
    └── Autoencoder
```

| Model | Use it when... |
|---|---|
| Z-Score | You need a simple rule for approximately well-behaved numerical data. |
| IQR | You want a robust, distribution-light univariate outlier rule. |
| Isolation Forest | You want a general-purpose anomaly detection baseline. |
| LOF | Anomalies are unusual relative to their local neighborhoods. |
| One-Class SVM | You want a boundary around normal data, especially on smaller datasets. |
| Autoencoder | You have sufficient representative normal data and complex patterns. |

---

# 8. Natural Language Processing: Which Models Should I Use?

```text
Text Dataset
│
├── Small / Medium Text Classification
│   ├── TF-IDF + Naive Bayes
│   ├── TF-IDF + Logistic Regression
│   └── TF-IDF + Linear SVM
│
├── Semantic Similarity or Embeddings
│   └── Sentence Transformers
│
├── Complex Language Understanding
│   ├── BERT
│   └── Other Transformer Encoders
│
└── Text Generation
    └── Decoder-Only Transformers / LLMs
```

Start with TF-IDF and a linear classifier before using a large transformer when the task and dataset make that a sensible baseline.

---

# 9. Computer Vision: Which Models Should I Use?

```text
Image Dataset
│
├── Image Classification
│   ├── Small CNN
│   ├── ResNet
│   └── Vision Transformer
│
├── Object Detection
│   ├── YOLO
│   └── Faster R-CNN
│
├── Image Segmentation
│   ├── U-Net
│   └── Mask R-CNN
│
└── Image Generation
    ├── Diffusion Models
    └── Generative Adversarial Networks (GANs)
```

For many practical image tasks, start with transfer learning from a pretrained model rather than training a large neural network from scratch.

---

# 10. Reinforcement Learning: Which Models Should I Use?

**Goal:** Learn actions that maximize cumulative rewards through interaction with an environment.

```text
Reinforcement Learning
│
├── Small / Discrete State Spaces
│   ├── Q-Learning
│   └── SARSA
│
├── Large / High-Dimensional State Spaces
│   └── Deep Q-Network (DQN)
│
├── Policy Optimization
│   ├── REINFORCE
│   └── PPO
│
└── Continuous Action Spaces
    ├── SAC
    ├── TD3
    └── DDPG
```

Use these methods for sequential decision-making problems, not ordinary supervised classification or regression.

---

# 11. After Choosing Models: The Correct Experimentation Order

```text
Dataset
   ↓
Understand the target and evaluation metric
   ↓
Split training, validation, and test data correctly
   ↓
Build preprocessing pipeline
   ↓
Train a simple baseline
   ↓
Train a small selection of suitable models
   ↓
Compare validation metrics
   ↓
Inspect errors and diagnose underfitting / overfitting
   ↓
Tune promising models using cross-validation
   ↓
Adjust decision threshold or features if appropriate
   ↓
Compare tuned models
   ↓
Try ensembling if it offers a validation improvement
   ↓
Evaluate the selected workflow on untouched test data
   ↓
Generate final predictions
```

## Important Rules

1. Do not choose a model solely because it is popular.
2. Use the same validation strategy when comparing models.
3. Fit preprocessing steps on training data only, preferably inside a pipeline.
4. Never use final test performance repeatedly to select hyperparameters.
5. Do not assume a complex model is always better than a simple model.
6. Use cross-validation and tuning only when appropriate for the dataset size and problem.
7. Choose evaluation metrics based on the real objective, not just accuracy.
8. Consider computational cost and prediction latency as well as predictive performance.
