- we can any email id for kaggle account
- any phone no. for kaggle account 

## Basic steps in ml workflow:
```
1. Data Loading
       ↓
2. Basic EDA
       ↓
3. Train/Validation Split
       ↓
4. Preprocessing
       ↓
5. Feature Engineering
       ↓
6. Model Training
       ↓
7. Validation / Evaluation
       ↓
8. Hyperparameter Tuning
       ↓
9. Final Training
       ↓
10. Test Prediction
       ↓
11. Submission
```

## detail ml workflow:
```
1. COMPETITION UNDERSTANDING
       │
       ├── 1.1 Read competition description
       ├── 1.2 Understand problem statement
       ├── 1.3 Identify problem type
       │   ├── Regression
       │   ├── Binary Classification
       │   ├── Multiclass Classification
       │   ├── Multi-label Classification
       │   ├── Ranking
       │   ├── Time Series
       │   ├── NLP
       │   ├── Computer Vision
       │   └── Recommendation
       │
       ├── 1.4 Identify target variable
       ├── 1.5 Identify evaluation metric
       ├── 1.6 Understand whether higher/lower score is better
       ├── 1.7 Check submission format
       ├── 1.8 Check submission limit
       ├── 1.9 Check competition rules
       └── 1.10 Understand train/test structure


2. DATA LOADING
       │
       ├── 2.1 Import libraries
       ├── 2.2 Load train.csv
       ├── 2.3 Load test.csv
       ├── 2.4 Load sample_submission.csv
       ├── 2.5 Check files
       └── 2.6 Set random seed


3. BASIC DATA UNDERSTANDING
       │
       ├── 3.1 Check shape
       ├── 3.2 Check columns
       ├── 3.3 Check data types
       ├── 3.4 head()
       ├── 3.5 tail()
       ├── 3.6 info()
       ├── 3.7 describe()
       ├── 3.8 Unique values
       ├── 3.9 Number of unique values
       ├── 3.10 Missing values
       ├── 3.11 Duplicate rows
       ├── 3.12 Constant columns
       ├── 3.13 ID columns
       ├── 3.14 Target distribution
       └── 3.15 Train vs test columns


4. EDA
       │
       ├── 4.1 Univariate Analysis
       │   ├── Numerical distributions
       │   ├── Histograms
       │   ├── KDE
       │   ├── Boxplots
       │   ├── Categorical frequency
       │   └── Target distribution
       │
       ├── 4.2 Bivariate Analysis
       │   ├── Feature vs target
       │   ├── Numerical vs numerical
       │   ├── Numerical vs categorical
       │   └── Categorical vs target
       │
       ├── 4.3 Multivariate Analysis
       │   ├── Correlation matrix
       │   ├── Heatmap
       │   ├── Feature interactions
       │   └── Relationship analysis
       │
       ├── 4.4 Outlier Analysis
       │   ├── IQR
       │   ├── Z-score
       │   └── Visualization
       │
       ├── 4.5 Missing-value analysis
       ├── 4.6 Class distribution
       └── 4.7 Train/Test distribution comparison


5. BASIC DATA CLEANING
       │
       ├── 5.1 Remove duplicate rows
       ├── 5.2 Fix incorrect data types
       ├── 5.3 Fix invalid values
       ├── 5.4 Remove completely useless columns
       ├── 5.5 Handle impossible values
       ├── 5.6 Rename columns if necessary
       └── 5.7 Separate target from features


6. TRAIN/VALIDATION SPLIT
       │
       ├── 6.1 Random train/validation split
       │
       ├── 6.2 Stratified split
       │   └── Classification / imbalanced classes
       │
       ├── 6.3 Group split
       │   └── Same entity must not appear in both sets
       │
       ├── 6.4 Time-based split
       │   └── Time-series / chronological data
       │
       └── 6.5 Choose validation strategy


7. PREPROCESSING
       │
       ├── 7.1 Missing Value Handling
       │   ├── Drop rows
       │   ├── Drop columns
       │   ├── Mean
       │   ├── Median
       │   ├── Mode
       │   ├── Constant
       │   ├── KNN Imputation
       │   └── Model-based imputation
       │
       ├── 7.2 Categorical Encoding
       │   ├── One-Hot Encoding
       │   ├── Ordinal Encoding
       │   ├── Label Encoding
       │   ├── Target Encoding
       │   ├── Frequency Encoding
       │   ├── Count Encoding
       │   └── CatBoost Encoding
       │
       ├── 7.3 Numerical Scaling
       │   ├── StandardScaler
       │   ├── MinMaxScaler
       │   ├── RobustScaler
       │   └── MaxAbsScaler
       │
       ├── 7.4 Distribution Transformation
       │   ├── Log
       │   ├── log1p
       │   ├── Square root
       │   ├── Box-Cox
       │   └── Yeo-Johnson
       │
       ├── 7.5 Outlier Treatment
       │   ├── Remove
       │   ├── Clip
       │   ├── Winsorization
       │   └── Transform
       │
       └── 7.6 Build preprocessing pipeline


8. FEATURE ENGINEERING
       │
       ├── 8.1 Mathematical features
       │   ├── Addition
       │   ├── Subtraction
       │   ├── Multiplication
       │   └── Division
       │
       ├── 8.2 Ratio features
       ├── 8.3 Difference features
       ├── 8.4 Interaction features
       ├── 8.5 Polynomial features
       │
       ├── 8.6 Date/Time features
       │   ├── Year
       │   ├── Month
       │   ├── Day
       │   ├── Day of week
       │   ├── Week
       │   ├── Quarter
       │   ├── Weekend
       │   └── Days since event
       │
       ├── 8.7 Group features
       │   ├── Group mean
       │   ├── Group median
       │   ├── Group count
       │   ├── Group min
       │   ├── Group max
       │   └── Group standard deviation
       │
       ├── 8.8 Aggregation features
       ├── 8.9 Frequency features
       ├── 8.10 Lag features
       ├── 8.11 Rolling features
       │
       ├── 8.12 Text features
       │   ├── Character count
       │   ├── Word count
       │   ├── TF-IDF
       │   ├── Word embeddings
       │   └── Transformer embeddings
       │
       └── 8.13 Domain-specific features


9. FEATURE SELECTION
       │
       ├── 9.1 Remove constant features
       ├── 9.2 Remove duplicate features
       ├── 9.3 Remove highly correlated features
       ├── 9.4 Mutual Information
       ├── 9.5 Statistical tests
       ├── 9.6 Feature importance
       ├── 9.7 Permutation importance
       ├── 9.8 RFE
       └── 9.9 L1-based selection


10. BASELINE
       │
       ├── 10.1 Dummy baseline
       ├── 10.2 Simple model
       ├── 10.3 Calculate validation score
       └── 10.4 Record baseline


11. MODEL SELECTION
       │
       ├── 11.1 Linear Models
       │   ├── Linear Regression
       │   ├── Logistic Regression
       │   ├── Ridge
       │   ├── Lasso
       │   └── ElasticNet
       │
       ├── 11.2 Distance-based
       │   ├── KNN
       │   └── K-Means (unsupervised)
       │
       ├── 11.3 Tree Models
       │   ├── Decision Tree
       │   ├── Random Forest
       │   └── Extra Trees
       │
       ├── 11.4 Boosting
       │   ├── Gradient Boosting
       │   ├── XGBoost
       │   ├── LightGBM
       │   └── CatBoost
       │
       ├── 11.5 Kernel Models
       │   └── SVM / SVR
       │
       └── 11.6 Neural Networks
           ├── MLP
           ├── CNN
           ├── RNN
           ├── LSTM
           └── Transformers


12. MODEL TRAINING
       │
       ├── 12.1 Select model
       ├── 12.2 Set initial hyperparameters
       ├── 12.3 Fit model
       ├── 12.4 Generate validation predictions
       ├── 12.5 Calculate metric
       ├── 12.6 Record result
       ├── 12.7 Early stopping
       ├── 12.8 GPU training if applicable
       └── 12.9 Save trained model


13. CROSS-VALIDATION
       │
       ├── 13.1 K-Fold
       ├── 13.2 Stratified K-Fold
       ├── 13.3 Repeated K-Fold
       ├── 13.4 Group K-Fold
       ├── 13.5 Stratified Group K-Fold
       ├── 13.6 TimeSeriesSplit
       │
       └── 13.7 Calculate
           ├── Mean score
           ├── Standard deviation
           └── Fold-wise scores


14. HYPERPARAMETER TUNING
       │
       ├── 14.1 Manual tuning
       ├── 14.2 GridSearchCV
       ├── 14.3 RandomizedSearchCV
       ├── 14.4 Bayesian Optimization
       ├── 14.5 Optuna
       ├── 14.6 Hyperopt
       └── 14.7 Successive Halving


15. MODEL EVALUATION
       │
       ├── Regression
       │   ├── MAE
       │   ├── MSE
       │   ├── RMSE
       │   ├── RMSLE
       │   └── R²
       │
       ├── Classification
       │   ├── Accuracy
       │   ├── Precision
       │   ├── Recall
       │   ├── F1
       │   ├── ROC-AUC
       │   ├── PR-AUC
       │   └── Log Loss
       │
       └── Competition metric


16. ERROR ANALYSIS
       │
       ├── 16.1 Find worst predictions
       ├── 16.2 Analyze residuals
       ├── 16.3 Analyze misclassified samples
       ├── 16.4 Check prediction distribution
       ├── 16.5 Find difficult groups
       ├── 16.6 Find systematic errors
       └── 16.7 Identify new feature opportunities


17. ADVANCED FEATURE IMPROVEMENT
       │
       ├── 17.1 New features
       ├── 17.2 Remove useless features
       ├── 17.3 Interaction features
       ├── 17.4 Group statistics
       ├── 17.5 Target statistics
       ├── 17.6 Better transformations
       └── 17.7 Re-run CV


18. ENSEMBLE
       │
       ├── 18.1 Voting
       ├── 18.2 Bagging
       ├── 18.3 Boosting
       ├── 18.4 Blending
       ├── 18.5 Stacking
       └── 18.6 Weighted averaging


19. DATA LEAKAGE CHECK
       │
       ├── 19.1 Target leakage
       ├── 19.2 Train/validation leakage
       ├── 19.3 Test leakage
       ├── 19.4 Time leakage
       ├── 19.5 Group leakage
       ├── 19.6 Target encoding leakage
       ├── 19.7 Scaling/imputation leakage
       └── 19.8 Feature engineering leakage


20. FINAL MODEL
       │
       ├── 20.1 Select best preprocessing
       ├── 20.2 Select best features
       ├── 20.3 Select best model
       ├── 20.4 Select best hyperparameters
       ├── 20.5 Train on complete training data
       └── 20.6 Train ensemble if beneficial


21. TEST PREDICTION
       │
       ├── 21.1 Apply same preprocessing
       ├── 21.2 Apply same feature engineering
       ├── 21.3 Generate predictions
       ├── 21.4 Reverse transformation if required
       ├── 21.5 Clip predictions if justified
       └── 21.6 Check prediction distribution


22. SUBMISSION CREATION
       │
       ├── 22.1 Load sample_submission.csv
       ├── 22.2 Match ID column
       ├── 22.3 Match target column
       ├── 22.4 Check row count
       ├── 22.5 Check column names
       ├── 22.6 Check NaN
       ├── 22.7 Check duplicates
       ├── 22.8 Check prediction range
       └── 22.9 Save submission.csv


23. KAGGLE SUBMISSION
       │
       ├── 23.1 Submit CSV
       ├── 23.2 Record public leaderboard score
       ├── 23.3 Compare with CV score
       ├── 23.4 Analyze improvement
       └── 23.5 Track experiments


24. ITERATION
       │
       ├── 24.1 Improve preprocessing
       ├── 24.2 Improve feature engineering
       ├── 24.3 Try different models
       ├── 24.4 Tune hyperparameters
       ├── 24.5 Improve CV strategy
       ├── 24.6 Ensemble
       ├── 24.7 Check leakage
       └── 24.8 Submit improved version
```

# Major Categories of Classifiers in Scikit-Learn
> The 40+ classifiers are grouped into several core families depending on how they make predictions:
```
- Linear Models:
       - Logistic Regression
       - Ridge Classifier
       - SGD Classifier
       - Perceptron
       - Passive Aggressive Classifier.
- Tree-Based & Ensembles:
       - Decision Tree
       - Random Forest
       - Extra Trees
       - Gradient Boosting
       - AdaBoost
       - Bagging
       - Hist Gradient Boosting.
- Support Vector Machines (SVM):
       - SVC
       - Linear SVC
       - Nu SVC
       - Calibrated Classifier CV.
- K-Nearest Neighbors & Distance:
       - K-Neighbors Classifier
       - Radius Neighbors Classifier
       - Nearest Centroid.
- Naive Bayes:
       - Gaussian NB
       - Multinomial NB
       - Bernoulli NB
       - Categorical NB
       - Complement NB.
- Discriminant Analysis:
       - Linear Discriminant Analysis (LDA)
       - Quadratic Discriminant Analysis (QDA).
- Neural Networks:
       - MLP Classifier (Multi-Layer Perceptron).

Other Libraries Beyond Scikit-Learn
> While Scikit-Learn is the gold standard for standard machine learning, other specialized libraries provide powerful classification models:
- **XGBoost (xgboost):** Famous for winning tabular data competitions with extreme gradient boosting.
- **LightGBM (lightgbm):** Developed by Microsoft; highly optimized for speed and massive datasets.
- **CatBoost (catboost):** Created by Yandex; natively handles categorical variables extremely well with minimal preprocessing.
- **Deep Learning Frameworks (PyTorch / TensorFlow):** Used for complex unstructured data like images (CNNs), text (Transformers/LLMs), and audio.
```

# After model selection 
1. Evaluate your baseline model

`Accuracy, precision, recall, F1-score, confusion matrix`

2. Check underfitting or overfitting

`Compare training and validation performance`


3. Hyperparameter tuning (HPT)

`GridSearchCV or RandomizedSearchCV`


4. Experiment with the decision threshold

`Optimize precision, recall, or F1 when appropriate`


5. Try feature selection and other models

`SVM, Random Forest, XGBoost, CatBoost, etc.`


6. Final evaluation and prediction

`Evaluate on the untouched test set and save predictions`


# all models possible 
```
# Machine Learning Algorithms — Complete Roadmap

## 1. Supervised Learning

### 1.1 Linear Models
       ├── Linear Regression *(Regression)*
       ├── Polynomial Regression *(Regression using polynomial features)*
       ├── Logistic Regression *(Classification)*
       ├── Ridge Regression *(L2 Regularization)*
       ├── Lasso Regression *(L1 Regularization)*
       ├── Elastic Net Regression *(L1 + L2 Regularization)*
       ├── Bayesian Linear Regression
       ├── SGD Regressor
       ├── SGD Classifier
       ├── Passive-Aggressive Regressor
       └── Passive-Aggressive Classifier

### 1.2 Distance-Based Models
       ├── K-Nearest Neighbors (KNN)
       │   ├── KNeighborsClassifier
       │   ├── KNeighborsRegressor
       │   ├── Radius Neighbors Classifier
       │   └── Radius Neighbors Regressor
       └── Nearest Centroid Classifier

### 1.3 Probabilistic Models
       ├── Naive Bayes
       │   ├── Gaussian Naive Bayes
       │   ├── Multinomial Naive Bayes
       │   ├── Bernoulli Naive Bayes
       │   ├── Categorical Naive Bayes
       │   └── Complement Naive Bayes
       ├── Linear Discriminant Analysis (LDA)
       ├── Quadratic Discriminant Analysis (QDA)
       ├── Gaussian Process Classifier
       └── Gaussian Process Regressor

### 1.4 Tree-Based Models
       ├── Decision Tree
       │   ├── DecisionTreeClassifier
       │   └── DecisionTreeRegressor
       ├── Random Forest
       │   ├── RandomForestClassifier
       │   └── RandomForestRegressor
       ├── Extra Trees (Extremely Randomized Trees)
       │   ├── ExtraTreesClassifier
       │   └── ExtraTreesRegressor
       ├── Isolation Forest *(Primarily Anomaly Detection)*
       └── Oblique Decision Trees

### 1.5 Support Vector Machines (SVM)
       ├── Support Vector Classifier (SVC)
       ├── Linear SVM
       ├── Kernel SVM
       │   ├── Linear Kernel
       │   ├── Polynomial Kernel
       │   ├── RBF Kernel
       │   └── Sigmoid Kernel
       ├── Support Vector Regression (SVR)
       └── Nu-SVC / Nu-SVR

### 1.6 Boosting Algorithms
       ├── AdaBoost
       │   ├── AdaBoostClassifier
       │   └── AdaBoostRegressor
       ├── Gradient Boosting
       │   ├── GradientBoostingClassifier
       │   └── GradientBoostingRegressor
       ├── Histogram-Based Gradient Boosting
       ├── XGBoost
       │   ├── XGBClassifier
       │   └── XGBRegressor
       ├── LightGBM
       │   ├── LGBMClassifier
       │   └── LGBMRegressor
       ├── CatBoost
       │   ├── CatBoostClassifier
       │   ├── CatBoostRegressor
       │   └── CatBoostRanker
       ├── NGBoost
       └── Explainable Boosting Machine (EBM)

### 1.7 Neural Networks for Tabular Data
       ├── Multilayer Perceptron (MLP)
       │   ├── MLPClassifier
       │   └── MLPRegressor
       ├── TabNet
       ├── TabTransformer
       ├── FT-Transformer
       └── NODE (Neural Oblivious Decision Ensembles)

### 1.8 Other Supervised Models
       ├── Rule-Based Classifiers
       ├── RIPPER
       ├── Decision Lists
       ├── Symbolic Regression
       └── Learning Vector Quantization (LVQ)

-----------------------------------------------------------------------------------------------------------------------------

## 2. Ensemble Learning

### 2.1 Bagging
       ├── Bagging Classifier
       ├── Bagging Regressor
       ├── Random Forest
       └── Extra Trees

### 2.2 Boosting
       ├── AdaBoost
       ├── Gradient Boosting
       ├── XGBoost
       ├── LightGBM
       └── CatBoost

### 2.3 Voting
       ├── Hard Voting Classifier
       ├── Soft Voting Classifier
       └── Voting Regressor

### 2.4 Stacking and Blending
       ├── Stacking Classifier
       ├── Stacking Regressor
       ├── Blending
       └── Super Learner

### 2.5 Other Ensemble Techniques
       ├── Random Subspace Method
       ├── Random Patches
       └── Snapshot Ensembles

------------------------------------------------------------------------------------------------------------------------------------

## 3. Unsupervised Learning

### 3.1 Clustering
       ├── K-Means
       ├── Mini-Batch K-Means
       ├── K-Medoids
       ├── Hierarchical Clustering
       │   ├── Agglomerative Clustering
       │   └── Divisive Clustering
       ├── DBSCAN
       ├── HDBSCAN
       ├── OPTICS
       ├── Mean Shift
       ├── Spectral Clustering
       ├── BIRCH
       ├── Gaussian Mixture Models (GMM)
       ├── Affinity Propagation
       ├── Fuzzy C-Means
       └── Self-Organizing Maps (SOM)

### 3.2 Dimensionality Reduction
       ├── Principal Component Analysis (PCA)
       ├── Incremental PCA
       ├── Kernel PCA
       ├── Sparse PCA
       ├── Truncated SVD
       ├── Factor Analysis
       ├── Independent Component Analysis (ICA)
       ├── Non-Negative Matrix Factorization (NMF)
       ├── Random Projection
       ├── t-SNE
       ├── UMAP
       ├── Isomap
       ├── Locally Linear Embedding (LLE)
       ├── Multidimensional Scaling (MDS)
       ├── Autoencoders
       └── Feature Agglomeration

### 3.3 Association Rule Learning
       ├── Apriori
       ├── FP-Growth
       ├── Eclat
       └── Association Rules Mining

### 3.4 Unsupervised Representation Learning
       ├── Autoencoders
       ├── Variational Autoencoders (VAE)
       ├── Contrastive Learning
       ├── Self-Supervised Representation Learning
       └── Masked Modeling

### 3.5 Density Estimation
       ├── Kernel Density Estimation (KDE)
       ├── Gaussian Mixture Models
       ├── Parzen Windows
       └── Normalizing Flows

-----------------------------------------------------------------------------------------------------------------------------------------

## 4. Semi-Supervised Learning
       
       ├── Self-Training
       ├── Pseudo-Labeling
       ├── Label Propagation
       ├── Label Spreading
       ├── Co-Training
       ├── Semi-Supervised SVM (S3VM)
       ├── Mean Teacher
       └── FixMatch

----------------------------------------------------------------------------------------------------------------------------------------------

## 5. Self-Supervised Learning

       ├── Contrastive Learning
       │   ├── SimCLR
       │   ├── MoCo
       │   └── InfoNCE-Based Methods
       ├── Masked Language Modeling
       │   ├── BERT-Style Training
       │   └── Masked Autoencoders
       ├── Autoregressive Prediction
       └── Predictive Representation Learning

--------------------------------------------------------------------------------------------------------------------------------------------

## 6. Reinforcement Learning

### 6.1 Value-Based Methods
       ├── Q-Learning
       ├── Deep Q-Network (DQN)
       ├── Double DQN
       ├── Dueling DQN
       └── SARSA

### 6.2 Policy-Based Methods
       ├── REINFORCE
       ├── Vanilla Policy Gradient
       └── Natural Policy Gradient

### 6.3 Actor-Critic Methods
       ├── A2C
       ├── A3C
       ├── Advantage Actor-Critic
       ├── Proximal Policy Optimization (PPO)
       ├── Deep Deterministic Policy Gradient (DDPG)
       ├── Twin Delayed DDPG (TD3)
       └── Soft Actor-Critic (SAC)

### 6.4 Model-Based Reinforcement Learning
       ├── Dynamic Programming
       ├── Value Iteration
       ├── Policy Iteration
       ├── Monte Carlo Tree Search (MCTS)
       └── Model Predictive Control (MPC)

-------------------------------------------------------------------------------------------------------------------------------

## 7. Deep Learning Architectures

### 7.1 Feedforward Networks
       ├── Perceptron
       ├── Multilayer Perceptron (MLP)
       └── Deep Feedforward Neural Network

### 7.2 Convolutional Neural Networks (CNN)
       ├── LeNet
       ├── AlexNet
       ├── VGG
       ├── GoogLeNet / Inception
       ├── ResNet
       ├── DenseNet
       ├── MobileNet
       ├── EfficientNet
       ├── ConvNeXt
       └── U-Net

### 7.3 Recurrent Neural Networks (RNN)
       ├── Vanilla RNN
       ├── Long Short-Term Memory (LSTM)
       ├── Gated Recurrent Unit (GRU)
       ├── Bidirectional RNN
       └── Encoder-Decoder RNN

### 7.4 Transformer Architectures
       ├── Encoder-Only
       │   ├── BERT
       │   └── RoBERTa
       ├── Decoder-Only
       │   ├── GPT-Style Models
       │   └── LLaMA-Style Models
       ├── Encoder-Decoder
       │   ├── T5
       │   └── BART
       ├── Vision Transformer (ViT)
       ├── Swin Transformer
       ├── Time Series Transformers
       └── Multimodal Transformers

### 7.5 Generative Models
       ├── Generative Adversarial Networks (GAN)
       │   ├── DCGAN
       │   ├── Conditional GAN
       │   ├── CycleGAN
       │   └── StyleGAN
       ├── Variational Autoencoders (VAE)
       ├── Diffusion Models
       ├── Autoregressive Generative Models
       ├── Normalizing Flows
       └── Energy-Based Models

### 7.6 Graph Neural Networks
       ├── Graph Convolutional Network (GCN)
       ├── Graph Attention Network (GAT)
       ├── GraphSAGE
       ├── Graph Isomorphism Network (GIN)
       └── Graph Neural Networks with Transformers

------------------------------------------------------------------------------------------------------------------------------------------------

## 8. Time Series Forecasting

### 8.1 Statistical Models
       ├── Naive Forecasting
       ├── Moving Average
       ├── Simple Exponential Smoothing
       ├── Holt's Linear Trend
       ├── Holt-Winters / Triple Exponential Smoothing
       ├── AR
       ├── MA
       ├── ARMA
       ├── ARIMA
       ├── Seasonal ARIMA (SARIMA)
       ├── SARIMAX
       ├── VAR
       ├── VARMAX
       ├── State-Space Models
       ├── Kalman Filter
       ├── Theta Method
       └── TBATS

### 8.2 Machine Learning Forecasting
       ├── Linear Regression with Lag Features
       ├── Random Forest Forecasting
       ├── Gradient Boosting Forecasting
       ├── XGBoost Forecasting
       ├── LightGBM Forecasting
       ├── CatBoost Forecasting
       └── Support Vector Regression

### 8.3 Deep Learning Forecasting
       ├── RNN / LSTM / GRU
       ├── N-BEATS
       ├── N-HiTS
       ├── DeepAR
       ├── Temporal Convolutional Network (TCN)
       ├── Temporal Fusion Transformer (TFT)
       ├── Informer
       ├── Autoformer
       ├── PatchTST
       └── Time Series Foundation Models

--------------------------------------------------------------------------------------------------------------------------

## 9. Anomaly Detection

### 9.1 Statistical Methods
       ├── Z-Score
       ├── Modified Z-Score
       ├── IQR Method
       └── Statistical Process Control

### 9.2 Machine Learning Methods
       ├── Isolation Forest
       ├── Local Outlier Factor (LOF)
       ├── One-Class SVM
       ├── Elliptic Envelope
       ├── DBSCAN-Based Detection
       └── HBOS (Histogram-Based Outlier Score)

### 9.3 Deep Learning Methods
       ├── Autoencoder-Based Detection
       ├── Variational Autoencoder
       ├── LSTM-Based Detection
       └── Deep SVDD

--------------------------------------------------------------------------------------------------------

## 10. Recommendation Systems

       ├── Popularity-Based Recommendation
       ├── Content-Based Filtering
       ├── Collaborative Filtering
       │   ├── User-Based
       │   └── Item-Based
       ├── Matrix Factorization
       │   ├── SVD
       │   ├── ALS
       │   └── NMF
       ├── Factorization Machines
       ├── Wide & Deep Models
       ├── Neural Collaborative Filtering
       ├── Two-Tower Models
       └── Hybrid Recommendation Systems

----------------------------------------------------------------------------------------

## 11. Specialized Machine Learning

### 11.1 Ranking and Learning to Rank
       ├── Pointwise Ranking
       ├── Pairwise Ranking
       ├── Listwise Ranking
       ├── RankNet
       ├── LambdaRank
       ├── LambdaMART
       └── CatBoostRanker

### 11.2 Survival Analysis
       ├── Kaplan-Meier Estimator
       ├── Cox Proportional Hazards Model
       ├── Accelerated Failure Time Models
       ├── Random Survival Forest
       └── Deep Survival Models

### 11.3 Causal Inference
       ├── Propensity Score Methods
       ├── Matching
       ├── Inverse Probability Weighting
       ├── Difference-in-Differences
       ├── Regression Discontinuity
       ├── Instrumental Variables
       ├── Double Machine Learning
       └── Causal Forests

### 11.4 Geospatial Machine Learning
       ├── Spatial Regression
       ├── Spatial Clustering
       ├── Geographically Weighted Regression
       └── Spatiotemporal Neural Networks

### 11.5 Computer Vision
       ├── Image Classification
       ├── Object Detection
       │   ├── YOLO
       │   ├── Faster R-CNN
       │   └── DETR
       ├── Image Segmentation
       │   ├── U-Net
       │   └── Mask R-CNN
       ├── Pose Estimation
       └── Vision-Language Models

### 11.6 Natural Language Processing (NLP)
       ├── Text Classification
       ├── Naive Bayes for Text
       ├── TF-IDF + Linear Models
       ├── Word2Vec
       ├── GloVe
       ├── FastText
       ├── RNN / LSTM / GRU
       ├── Transformers
       ├── BERT-Based Models
       └── Large Language Models (LLMs)

-----------------------------------------------------------------------------------------------------------------------------------

## 12. Model Selection and Optimization Techniques
*(These are methods used with models, not all standalone models.)*

       ├── Cross-Validation
       │   ├── K-Fold
       │   ├── Stratified K-Fold
       │   ├── Group K-Fold
       │   ├── Time Series Split
       │   └── Leave-One-Out
       ├── Hyperparameter Optimization
       │   ├── Grid Search
       │   ├── Randomized Search
       │   ├── Bayesian Optimization
       │   ├── Optuna
       │   └── Hyperband
       ├── Feature Selection
       │   ├── Filter Methods
       │   ├── Wrapper Methods
       │   ├── Embedded Methods
       │   └── Recursive Feature Elimination (RFE)
       ├── Regularization
       │   ├── L1
       │   ├── L2
       │   └── Elastic Net
       ├── Calibration
       │   ├── Platt Scaling
       │   └── Isotonic Regression
       ├── Imbalanced Classification
       │   ├── Class Weights
       │   ├── Random Over-Sampling
       │   ├── Random Under-Sampling
       │   ├── SMOTE
       │   └── SMOTE-Tomek
       └── Interpretability
           ├── Permutation Importance
           ├── SHAP
           ├── LIME
           └── Partial Dependence Plots
```
