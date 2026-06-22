# Project Completion Predictor

A Machine Learning project that uses **Simple Linear Regression** to predict project completion percentage based on project work hours.

---

## Project Overview

This project demonstrates the complete machine learning workflow, including:

* Dataset Loading
* Exploratory Data Analysis (EDA)
* Data Preparation
* Train-Test Split
* Model Training
* Model Evaluation
* Regression Line Visualization
* Model Interpretation
* Custom Prediction

The goal is to understand how project work hours influence project completion percentage and build a predictive model using Simple Linear Regression.

---

## Problem Statement

Can we predict project completion percentage based on the number of hours spent working on a project?

This project answers that question by training a Simple Linear Regression model on a custom dataset containing project work hours and completion percentages.

---

## Dataset Information

| Feature               | Description                                |
| --------------------- | ------------------------------------------ |
| project_work_hours    | Number of hours spent working on a project |
| completion_percentage | Percentage of project completed            |

Dataset Size:

* Total Records: 60
* Missing Values: None
* Duplicate Records: None

---

## Exploratory Data Analysis (EDA)

The dataset was analyzed using:

* Statistical Summary
* Missing Value Analysis
* Duplicate Record Analysis
* Outlier Detection (Boxplots)
* Scatter Plot Analysis
* Correlation Matrix
* Heatmap Visualization

### Key Findings

* Strong positive relationship between project work hours and completion percentage.
* Correlation coefficient ≈ 0.96
* No significant outliers detected.
* No missing values found.

---

## Visualizations

### Scatter Plot

This scatter plot shows the relationship between project work hours and completion percentage.

![Scatter Plot](images/scatter_plot.png)

### Regression Line

The regression line illustrates the best-fit line learned by the Linear Regression model.

![Regression Line](images/regression_line.png)


## Machine Learning Workflow

Dataset Loading

↓

Exploratory Data Analysis (EDA)

↓

Data Preparation

↓

Train-Test Split

↓

Model Training

↓

Prediction

↓

Model Evaluation

↓

Regression Line Visualization

↓

Model Interpretation

↓

Custom Prediction

↓

Final Conclusion

---

## Model Training

Algorithm Used:

* Simple Linear Regression

Libraries Used:

* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-Learn

---

## Model Evaluation

Evaluation Metrics:

* Mean Absolute Error (MAE)
* Mean Squared Error (MSE)
* Root Mean Squared Error (RMSE)
* R² Score (Coefficient of Determination)

### Result

The model achieved an R² Score of approximately **0.92**, indicating a strong relationship between project work hours and completion percentage.

---

## Regression Equation

The trained model learned the following equation:

**Completion Percentage = 2.18 × Project Work Hours + 9.53**

Example:

For 30 project work hours:

**Predicted Completion Percentage ≈ 75%**

---

## Project Structure

```text
Project-Completion-Predictor/
│
├── data/
│   └── project_completion_dataset.csv
│
├── notebooks/
│   └── model_training.ipynb
│
├── images/
│   ├── scatter_plot.png
│   └── regression_line.png
│
├── README.md
├── requirements.txt
└── .gitignore
```

---

## Installation

```bash
pip install -r requirements.txt
```

---

## Run Notebook

```bash
jupyter notebook
```

Open:

```text
notebooks/model_training.ipynb
```

---

## Conclusion

This project successfully demonstrates how Simple Linear Regression can be used to predict project completion percentage from project work hours.

The strong correlation between the variables and the high R² score indicate that project work hours are a reliable predictor of project completion percentage.

---

## Author

**Mushahid Hussain**

Python Backend Developer | Machine Learning Practitioner

GitHub: https://github.com/mushahidhussainleel