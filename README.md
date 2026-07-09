# 📉 Customer Churn Prediction

An end-to-end Machine Learning project that predicts whether a customer is likely to churn based on demographic information, subscription details, customer behavior, and payment history.

The project follows a complete production-style machine learning workflow including data preprocessing, exploratory data analysis (EDA), feature selection, model comparison, cross-validation, hyperparameter tuning, and final model evaluation.

---

## 📌 Problem Statement

Customer churn is one of the biggest challenges for subscription-based businesses. Losing existing customers is often more expensive than acquiring new ones.

The objective of this project is to build a machine learning model capable of predicting customer churn so businesses can proactively retain customers at risk of leaving.

---

## 📂 Dataset

The dataset contains customer information such as:

- Age
- Gender
- Tenure
- Usage Frequency
- Support Calls
- Payment Delay
- Subscription Type
- Total Spend
- Last Interaction
- Churn (Target Variable)

**Target Variable**

- **0** → Customer Stays
- **1** → Customer Churns

---

# 📊 Exploratory Data Analysis

EDA was performed to better understand the dataset before model development.

The analysis included:

- Dataset overview
- Missing value analysis
- Numerical feature distributions
- Categorical feature distributions
- Boxplots for outlier detection
- Target variable analysis
- Relationship between features and churn
- Correlation analysis
- Mutual Information analysis
- Feature importance analysis

---

## 📷 Visualizations

### Customer Churn Distribution

<p align="center">
<img src="outputs/figures/churn_distribution.png" width="700">
</p>

---

### Correlation with Churn

<p align="center">
<img src="outputs/figures/correlation_with_churn.png" width="700">
</p>

---

### Mutual Information Scores

<p align="center">
<img src="outputs/figures/mutual_information.png" width="700">
</p>

---

### Random Forest Feature Importance

<p align="center">
<img src="outputs/figures/feature_importance.png" width="700">
</p>

---

# ⚙️ Data Preprocessing

The preprocessing pipeline included:

- Train-Test Split
- Missing value handling
- One-Hot Encoding for categorical features
- Standard Scaling for numerical features
- ColumnTransformer
- Scikit-Learn Pipeline

---

# 🤖 Machine Learning Models

The following baseline models were trained and evaluated using **5-Fold Cross Validation**.

- Logistic Regression
- Decision Tree
- Random Forest
- Linear Support Vector Classifier (LinearSVC)

Evaluation metrics:

- Accuracy
- Precision
- Recall
- F1-Score
- ROC-AUC

---

# 📈 Model Comparison

| Model | Accuracy | Precision | Recall | F1 Score | ROC-AUC |
|--------|----------|-----------|--------|----------|----------|
| Logistic Regression | 0.8514 | 0.8811 | 0.8531 | 0.8669 | 0.9285 |
| Decision Tree | 0.9710 | 0.9702 | 0.9789 | 0.9745 | 0.9698 |
| Random Forest | **0.9874** | **1.0000** | **0.9777** | **0.9887** | **0.9892** |
| LinearSVC | 0.8518 | 0.8848 | 0.8493 | 0.8667 | 0.9285 |

Random Forest achieved the best overall performance and was selected for further tuning.

---

# 🔧 Hyperparameter Tuning

RandomizedSearchCV was used to perform lightweight hyperparameter tuning on the Random Forest model.

### Best Parameters

```python
{
    "n_estimators": 200,
    "max_depth": 20,
    "min_samples_leaf": 1
}
```

The tuned model achieved a ROC-AUC score comparable to the baseline, indicating that the default Random Forest configuration was already highly effective for this dataset.

---

# 📉 Final Model Evaluation

The final tuned Random Forest model was evaluated on the unseen test set.

### Evaluation Metrics

| Metric | Score |
|---------|------:|
| Accuracy | 0.9980 |
| Precision | 0.9999 |
| Recall | 0.9790 |
| F1 Score | 0.9893 |
| ROC-AUC | 0.9898 |

---

## Confusion Matrix

<p align="center">
<img src="outputs/figures/confusion_matrix.png" width="650">
</p>

---

## ROC Curve

<p align="center">
<img src="outputs/figures/roc_curve.png" width="650">
</p>

---

# 💡 Key Insights

- Support Calls was the most influential feature for predicting customer churn.
- Customers with lower Total Spend showed a higher likelihood of churning.
- Payment Delay was a strong indicator of customer attrition.
- Age contributed moderately to churn prediction.
- Subscription Type had minimal predictive importance in this dataset.

---

# 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-Learn
- Jupyter Notebook

---

# 🔮 Example Prediction

The trained model can predict whether a new customer is likely to churn based on their profile.

### Example Customer

| Feature | Value |
|---------|------|
| Age | 35 |
| Gender | Male |
| Tenure | 48 Months |
| Usage Frequency | 25 |
| Support Calls | 1 |
| Payment Delay | 0 Days |
| Subscription Type | Premium |
| Total Spend | ₹900 |
| Last Interaction | 5 Days |

### Prediction

```text
Prediction            : Customer is likely to Stay ✅
Churn Probability     : 3.17%
```

The low churn probability suggests that this customer exhibits strong retention characteristics, including long tenure, high spending, frequent product usage, minimal support requests, and no payment delays.

---


# 📬 Author

**Parth Sharma**

If you found this project useful, feel free to ⭐ the repository.