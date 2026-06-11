# Sales Prediction using Python

## 📌 Project Overview

This project focuses on predicting product sales based on advertising expenditures across different media platforms such as TV, Radio, and Newspaper.

The objective is to analyze the relationship between advertising investments and sales performance and build machine learning models capable of accurately forecasting future sales.

The project demonstrates the practical application of data analytics and machine learning in marketing and business decision-making.

---

## 🎯 Objectives

- Analyze advertising expenditure data.
- Explore relationships between advertising channels and sales.
- Identify the most influential advertising medium.
- Build machine learning models to predict sales.
- Evaluate model performance using regression metrics.
- Generate business insights for marketing optimization.

---

## 📊 Dataset Information

The dataset contains advertising budgets allocated across various media channels and the corresponding sales generated.

### Features

| Feature | Description |
|----------|-------------|
| TV | Advertising budget spent on TV |
| Radio | Advertising budget spent on Radio |
| Newspaper | Advertising budget spent on Newspaper |
| Sales | Product Sales (Target Variable) |

### Dataset Summary

- Records: 200
- Features: 4
- Target Variable: Sales

---

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

---

## 🧹 Data Preprocessing

The following preprocessing steps were performed:

- Loaded and inspected the dataset.
- Checked for missing values.
- Removed unnecessary index column (`Unnamed: 0`).
- Verified data types.
- Prepared data for machine learning modeling.

---

## 📈 Exploratory Data Analysis (EDA)

The following analyses were conducted:

### 1. Correlation Analysis
- Investigated relationships between advertising channels and sales.

### 2. TV Advertising vs Sales
- Examined the impact of TV advertising on sales.

### 3. Radio Advertising vs Sales
- Analyzed the influence of radio advertising on sales.

### 4. Newspaper Advertising vs Sales
- Evaluated the effectiveness of newspaper advertising.

---

## 📊 Visualizations

The project includes:

- Correlation Heatmap
- TV Advertising vs Sales Scatter Plot
- Radio Advertising vs Sales Scatter Plot
- Newspaper Advertising vs Sales Scatter Plot
- Actual vs Predicted Sales Plot
- Feature Importance Chart

---

## 🤖 Machine Learning Models

### 1. Linear Regression

Linear Regression was used as a baseline model to predict sales.

### Performance

| Metric | Value |
|----------|---------|
| MAE | 1.46 |
| RMSE | 1.78 |
| R² Score | 0.899 |

---

### 2. Random Forest Regressor

Random Forest Regressor was used to improve prediction accuracy by capturing complex relationships within the data.

### Performance

| Metric | Value |
|----------|---------|
| MAE | 0.62 |
| RMSE | 0.77 |
| R² Score | 0.981 |

---

## 🏆 Best Model

**Random Forest Regressor**

Reason:
- Lowest prediction error.
- Highest R² Score.
- Better generalization compared to Linear Regression.

---

## 🔍 Key Findings

- TV advertising has the strongest impact on sales.
- Radio advertising also contributes significantly to sales growth.
- Newspaper advertising has the least influence on sales performance.
- Increased advertising expenditure generally leads to higher sales.
- Random Forest Regressor achieved excellent prediction accuracy.

---

## 📈 Feature Importance

Feature importance analysis revealed:

1. TV Advertising
2. Radio Advertising
3. Newspaper Advertising

TV advertising was identified as the most influential factor in driving sales.

---

## 📊 Model Evaluation

The Actual vs Predicted Sales plot shows that predicted values closely align with actual sales values, indicating strong model performance and reliability.

---

## ✅ Conclusion

This project analyzed the impact of advertising expenditure on product sales using machine learning techniques.

The results demonstrated that TV and Radio advertising significantly influence sales, while Newspaper advertising contributes less. Among the models tested, Random Forest Regressor achieved the highest accuracy with an R² score of 98.13%, making it highly effective for sales prediction and marketing decision-making.

Businesses can leverage these insights to allocate advertising budgets more efficiently and maximize return on investment.

---

## 🚀 Future Improvements

- Hyperparameter tuning using GridSearchCV.
- Deploy the model using Flask or Streamlit.
- Include additional marketing variables.
- Build a real-time sales forecasting dashboard.
- Compare advanced regression algorithms such as XGBoost and Gradient Boosting.

---

## 📂 Project Structure

```text
CodeAlpha_SalesPrediction
│
├── Advertising.csv
├── Sales_Prediction.ipynb
├── README.md
└── images/
```

---

## 🎓 Internship Task

**CodeAlpha Data Science Internship**

Task 4: Sales Prediction using Python

---

## 👨‍💻 Author

**Akula Surya Tej**

B.Tech – Computer Science and Engineering (Data Science)

Vardhaman College of Engineering

GitHub: https://github.com/SuryaaAkula
