# Titanic Survival Prediction using Logistic Regression

This project predicts the survival of passengers on the Titanic using a **Logistic Regression machine learning model**.  
The workflow includes **data cleaning, exploratory data analysis (EDA), feature engineering, model training, and evaluation**.

The model achieves **82% accuracy** on the test dataset.

---

## Project Overview

The Titanic dataset is a classic machine learning classification problem where the objective is to predict whether a passenger survived or not based on features such as age, gender, ticket class, fare, and family relations.

This project demonstrates a **complete ML workflow from raw data to model evaluation**.

---

## Dataset

Dataset used: **Titanic Dataset**
Features include:

- Passenger Class (Pclass)
- Sex
- Age
- SibSp (siblings/spouses aboard)
- Parch (parents/children aboard)
- Fare
- Embarked
- Survival (Target Variable)

---

## Project Workflow

### 1. Data Cleaning
- Handled missing values
- Removed unnecessary columns
- Converted categorical variables into numerical form

### 2. Exploratory Data Analysis (EDA)
Visual analysis was performed using:

- Histogram plots
- Frequency plots
- Survival distribution analysis
- Feature relationship exploration

Libraries used:
- Matplotlib
- Seaborn

---

### 3. Feature Engineering
- Encoded categorical variables
- Selected relevant features for model training

---

### 4. Model Training

Algorithm used:

**Logistic Regression**

Dataset split using:

```
train_test_split
```

Model trained using **Scikit-learn**.

---

### 5. Model Evaluation

Evaluation metrics used:

- Accuracy Score
- Confusion Matrix
- ROC Curve
- Classification performance analysis

**Model Accuracy:**  
```
82%
```

---

## Confusion Matrix

The confusion matrix helps visualize:

- True Positives
- True Negatives
- False Positives
- False Negatives

This allows better understanding of model performance.

---

## ROC Curve

The **ROC Curve (Receiver Operating Characteristic)** was used to evaluate the model's classification capability across different thresholds.

---

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

---

## Results

| Metric | Score |
|------|------|
| Accuracy | 82% |

The model successfully identifies survival patterns using passenger demographic and travel information.

---

## Future Improvements

- Try advanced models like:
  - Random Forest
  - XGBoost
  - Gradient Boosting
- Perform hyperparameter tuning
- Deploy the model as a web application

---

## Author

**Shiva Prasad**

Machine Learning & Data Science Enthusiast
