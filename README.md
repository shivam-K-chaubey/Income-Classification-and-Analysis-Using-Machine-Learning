# Adult Income Prediction – Machine Learning Classification Project

### Short Description

Developed an end-to-end Machine Learning pipeline to predict whether an individual's annual income exceeds $50K using the UCI Adult Census dataset. The project covers data cleaning, exploratory data analysis, feature engineering, model training, evaluation, and model comparison across multiple classification algorithms.

---

## Business Objective

* Predict whether an individual's income is greater than $50,000 per year.
* Identify the demographic and socioeconomic factors influencing income levels.
* Compare multiple machine learning models to select the most effective classifier.
* Generate actionable insights from feature importance and model interpretation.

---

## Success Criteria

### Primary Metric

* ROC-AUC Score ≥ 0.90

### Secondary Metrics

* High Recall for >50K income class
* Strong Precision with minimal false positives
* Balanced F1-Score across classes

### Final Goal

Select the model with the best balance of predictive performance and interpretability.

---

## Dataset Overview

**Dataset:** UCI Adult Census Income Dataset

**Target Variable:**

* Income (>50K or ≤50K)

**Features Include:**

* Age
* Education
* Occupation
* Marital Status
* Relationship
* Race
* Sex
* Capital Gain
* Capital Loss
* Hours per Week
* Native Country

**Dataset Size:**

* Approximately 32,500 records
* 15 original features

---

## Project Workflow

### Phase 1: Data Cleaning

* Handled missing categorical values
* Removed unnecessary attributes
* Grouped high-cardinality country features
* Identified potential outliers using IQR analysis

### Phase 2: Exploratory Data Analysis

* Income distribution analysis
* Numerical feature exploration
* Outlier investigation
* Feature relationship analysis

### Phase 3: Feature Engineering

* One-Hot Encoding for categorical variables
* Feature scaling where required
* Train-test split with stratification

### Phase 4: Model Development

Implemented and evaluated:

1. Logistic Regression
2. K-Nearest Neighbors (KNN)
3. Naive Bayes
4. Decision Tree
5. Random Forest
6. XGBoost

### Phase 5: Model Evaluation

Models were compared using:

* Accuracy
* Precision
* Recall
* F1-Score
* ROC-AUC Score
* Confusion Matrix

### Phase 6: Model Interpretation

* Logistic Regression Coefficient Analysis
* Decision Tree Visualization
* Feature Importance Analysis
* Business Insight Generation

---

## Key Findings

* Ensemble models (Random Forest and XGBoost) achieved the strongest predictive performance.
* Marital status, education level, capital gain, and age were among the most influential predictors.
* ROC-AUC comparison revealed substantial improvement over baseline models.
* Feature engineering significantly improved classification performance.

---

## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Scikit-Learn
* XGBoost
* Jupyter Notebook
