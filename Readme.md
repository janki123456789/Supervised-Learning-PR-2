# 🏡 House Price Prediction using Machine Learning

# 📌 Project Overview

This project focuses on predicting **house prices** using different **Machine Learning Regression Models**. The project includes complete data preprocessing, feature engineering, regularization techniques, cross-validation strategies, tree-based regression models, and Support Vector Regression (SVR).

The main objective of this project is to compare multiple regression algorithms and identify the best-performing model for real estate price prediction.

---

# 🎯 Objectives

* Understand the concept of Regularization
* Apply Ridge and Lasso Regression
* Perform Cross-Validation techniques
* Build Tree-Based Regression Models
* Implement Support Vector Regression (SVR)
* Compare linear and non-linear regression models
* Evaluate model performance using regression metrics
* Identify overfitting and underfitting
* Generate business insights from the dataset

---

# 📂 Dataset Information

The dataset used in this project is a **Real Estate House Price Dataset** containing:

* Property size and area details
* Bedrooms and bathrooms
* Location-based features
* Property age
* Distance from city
* Nearby facilities
* Crime rate indicators
* Target variable: **House Price**

---

# 🔗 Dataset Link

- [Advanced_Regression_HousePrice_Dataset.csv](Advanced_Regression_HousePrice_Dataset.csv)


---

# 🛠️ Technologies Used

| Technology       | Purpose                 |
| ---------------- | ----------------------- |
| Python           | Programming Language    |
| Pandas           | Data Handling           |
| NumPy            | Numerical Operations    |
| Matplotlib       | Visualization           |
| Scikit-Learn     | Machine Learning Models |
| Jupyter Notebook | Development Environment |

---

# 📊 Machine Learning Models Implemented

## 🔹 Regularized Linear Models

* Ridge Regression (L2)
* Lasso Regression (L1)

---

## 🔹 Cross-Validation Techniques

* K-Fold Cross-Validation
* Stratified K-Fold Cross-Validation
* Leave-One-Out Cross-Validation (LOOCV)
* Time Series Split

---

## 🔹 Tree-Based Models

* Decision Tree Regression
* Random Forest Regression

---

## 🔹 Support Vector Regression

* Linear Kernel SVR
* RBF Kernel SVR

---

# ⚙️ Project Workflow

```text
Data Collection
        ↓
Data Preprocessing
        ↓
Feature Selection
        ↓
Train-Test Split
        ↓
Feature Scaling
        ↓
Model Training
        ↓
Hyperparameter Tuning
        ↓
Cross Validation
        ↓
Model Evaluation
        ↓
Final Comparison & Reporting
```

---

# 📈 Evaluation Metrics

The following regression metrics were used to evaluate all models:

| Metric   | Description                  |
| -------- | ---------------------------- |
| MSE      | Mean Squared Error           |
| MAE      | Mean Absolute Error          |
| RMSE     | Root Mean Squared Error      |
| R² Score | Accuracy of Regression Model |

---

# 📌 Key Findings

## ✅ Regularization Impact

* Ridge Regression reduced overfitting by shrinking coefficients.
* Lasso Regression performed feature selection by removing less important features.

---

## ✅ Cross-Validation Importance

Cross-validation improved model stability and provided reliable performance evaluation across different data splits.

---

## ✅ Tree-Based Models

* Decision Trees were easy to interpret but prone to overfitting.
* Random Forest provided better accuracy and generalization.

---

## ✅ Support Vector Regression

SVR performed well after feature scaling and hyperparameter tuning, especially with the RBF kernel.

---

# 🏆 Best Performing Model

## 🌟 Random Forest Regression

Random Forest Regression achieved the best overall performance because:

* Lower prediction errors
* Higher R² Score
* Better handling of nonlinear relationships
* Reduced overfitting compared to Decision Trees
* More stable predictions

---

# 📉 Overfitting & Underfitting Analysis

| Model            | Observation                   |
| ---------------- | ----------------------------- |
| Ridge Regression | Reduced overfitting           |
| Lasso Regression | Simplified model complexity   |
| Decision Tree    | High overfitting risk         |
| Random Forest    | Balanced performance          |
| SVR              | Sensitive to parameter tuning |

---

# 📌 Business Insights

This project can help:

* Real Estate Companies
* Property Investors
* Housing Agencies
* Banks & Loan Providers
* Customers & Buyers

### Key Business Interpretations:

* Better locations increase property prices.
* Houses near schools and metro stations are more valuable.
* Crime rates negatively affect house prices.
* Larger properties generally have higher market value.

# 📚 Learning Outcomes

By completing this project, the following concepts were understood:

* Regression Analysis
* Regularization Techniques
* Hyperparameter Tuning
* Cross-Validation
* Tree-Based Machine Learning Models
* Support Vector Regression
* Model Evaluation
* Overfitting & Underfitting Analysis

---

# 🧠 Final Conclusion

This project demonstrated how different regression models perform on real estate price prediction tasks. Linear models provided simplicity and interpretability, while non-linear models such as Random Forest and SVR captured complex patterns more effectively.

Among all models, **Random Forest Regression** achieved the best balance between accuracy, stability, and generalization performance.

Cross-validation and regularization techniques significantly improved model reliability and reduced overfitting.

---

# 👨‍💻 Author

Janki Dholariya

---