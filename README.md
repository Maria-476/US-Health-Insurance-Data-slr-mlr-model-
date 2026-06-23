# 📊 Linear Regression - US Health Insurance Dataset

Predicting medical charges using Simple and Multiple Linear Regression.

**Dataset:** [US Health Insurance Dataset - Kaggle](https://www.kaggle.com/datasets/teertha/ushealthinsurancedataset)

---

## 📁 Project Structure

```
├── data/
│   └── insurance.csv
├── us_health_insurance_linear_regression.ipynb
└── README.md
```

---

## 🎯 Objective

Predict insurance **charges** based on patient features like age, BMI, and smoking status.

---

## 🔄 Workflow

### 1. Data Preprocessing
- Checked for null values and duplicates
- Encoded categorical columns (`sex`, `smoker`, `region`) using `get_dummies()`

### 2. Simple Linear Regression
Trained with 3 different single features to understand feature importance:

| Feature | R² Score | Observation |
|--------|----------|-------------|
| smoker | — | Binary feature — wrong choice for SLR |
| bmi | 0.0 | BMI alone cannot predict charges |
| age | 0.11 | Weak relationship alone |

### 3. Multiple Linear Regression
Used `age + bmi + smoker_yes` together as features — significant improvement in R².

---

## 📈 Visualizations

- Best fit line plots for each single-feature model
- Actual vs Predicted scatter plot for the multi-feature model

---

## 🛠️ Tech Stack

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib

---

## 💡 Key Learnings

- A **binary feature** (0/1) is not suitable for linear regression visualization
- A **single feature** is rarely enough to explain a real-world target variable
- **Multiple features together** give a much more accurate model
- `R² score` tells how much variance in the target the model explains

jupyter notebook us_health_insurance_linear_regression.ipynb
```
