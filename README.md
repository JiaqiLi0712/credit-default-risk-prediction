# credit-default-risk-prediction
R-based machine learning project for credit card default risk prediction with comparative modeling (CART, Logistic Regression, LASSO, Ridge, GBM, Random Forest, Naive Bayes, Bayesian Network).
﻿
## Project Overview
This project implements a comprehensive machine learning pipeline to predict credit card default payments. It includes complete data preprocessing, model assumption testing, and comparative evaluation of 8 machine learning algorithms under 3 different sampling strategies. The dataset contains 30,000 client records with 23 features and 1 binary target variable indicating default status.
﻿
## Data Source
UCI Machine Learning Repository: Default of Credit Card Clients Dataset
https://archive.ics.uci.edu/ml/datasets/default+of+credit+card+clients
﻿
## Tech Stack
- **Programming Language**: R 4.5.3
- **Data Manipulation**: readxl, dplyr
- **Visualization**: ggplot2
- **Machine Learning**: caret, glmnet, e1071, MASS, gbm, bnlearn
- **Model Evaluation**: pROC, car

## Project Workflow
1. **Data Preprocessing**
- Raw data loading and column renaming
- Missing value inspection (0 missing values in this dataset)
- Variable type conversion (numeric/categorical)
- Outlier handling using Winsorization (5th/95th percentiles)
- Feature standardization (center and scale)
﻿
2. **Exploratory Data Analysis**
- Target variable distribution analysis (22.12% default rate)
- Pearson correlation analysis between numeric features
- Visualization of target distribution and correlation heatmap
﻿
3. **Model Assumption Testing**
- Multicollinearity test (VIF)
- Linearity assumption test (Box-Tidwell)
- Feature normality test (Shapiro-Wilk)
- Class imbalance validation
﻿
4. **Model Training & Evaluation**
- 5-fold cross-validation setup
- Three sampling strategies: Original, Down-sampled, Bootstrap
- Evaluation metrics: Accuracy, Precision, Recall, AUC, CPU Time
- Reproducibility ensured with fixed random seed (123)
﻿
## Models Compared
- Decision Tree (CART)
- Logistic Regression
- LASSO Regression
- Ridge Regression
- Gradient Boosting Machine (GBM)
- Random Forest
- Naive Bayes
- Bayesian Network (Hill-Climbing algorithm)
﻿
## Results
All model performance results are saved in `modelresult_final.csv`, including detailed metrics for each model under each sampling strategy.
