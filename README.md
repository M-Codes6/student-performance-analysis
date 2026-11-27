# 📊 Student Performance Analysis

## 📌 Project Overview

This project explores the relationship between students' academic performance and various demographic and socioeconomic factors using a dataset of 1,000 students.

The objective is to understand which factors are associated with differences in academic performance, identify groups that may be academically at risk, and explore how data-driven insights can support educational decision-making.

The project combines **Exploratory Data Analysis (EDA)** with **Machine Learning** to investigate student performance patterns and predict overall academic scores.

---

## 🎯 Problem Statement

Educational institutions often face challenges in identifying students who may struggle academically and understanding the factors contributing to their performance.

This project investigates the following questions:

- Which socioeconomic factors are associated with academic performance?
- Does completing a test preparation course relate to higher scores?
- How does parental education relate to students' academic outcomes?
- Which student groups may require additional academic support?
- Can demographic and socioeconomic features predict a student's overall performance?

---

## 🗂️ Dataset

The dataset contains information about **1,000 students**, including demographic characteristics, socioeconomic indicators, test preparation status, and academic scores.

### Features

| Feature | Description |
|---|---|
| Gender | Student's gender |
| Race/Ethnicity | Student's ethnic group |
| Parental Level of Education | Highest education level of parents |
| Lunch | Standard or free/reduced lunch |
| Test Preparation Course | Whether the student completed test preparation |
| Math Score | Mathematics test score |
| Reading Score | Reading test score |
| Writing Score | Writing test score |

### Feature Engineering

A new feature, `overall_score`, was created by calculating the average of the three subject scores.

\[
\text{Overall Score} = \frac{\text{Math}+\text{Reading}+\text{Writing}}{3}
\]

---

## 🔍 Exploratory Data Analysis

Exploratory Data Analysis (EDA) was performed to understand the distribution of scores and examine relationships between academic performance and student characteristics.

The analysis focused on:

- Academic performance across demographic groups
- The relationship between lunch type and scores
- The impact of test preparation
- Parental education and student performance
- Differences in performance across subjects

---

## 📈 Key Findings

- **Lunch type:** Students receiving free/reduced lunch had lower average scores, with a difference of approximately 8–9 points compared with students receiving standard lunch.
- **Test preparation:** Students who completed the test preparation course achieved approximately 7–8 points higher on average.
- **Parental education:** Higher parental education levels were generally associated with better academic performance.
- **Socioeconomic factors:** Socioeconomic characteristics showed meaningful associations with academic outcomes, although they do not fully explain individual student performance.

These findings represent associations observed in the dataset and should not be interpreted as proof of causation.

---

## 🤖 Machine Learning

The project uses supervised learning to predict students' overall academic scores.

### Target Variable

`overall_score`

### Features

- Lunch type
- Test preparation course
- Parental level of education
- Gender
- Race/Ethnicity

### Models Implemented

- Linear Regression
- Random Forest Regressor

### Model Evaluation

The Linear Regression model achieved the following performance:

| Metric | Score |
|---|---:|
| Mean Absolute Error (MAE) | 10.49 |
| R² Score | 0.16 |

**Interpretation:**

- The model's predictions differ from actual scores by approximately 10.49 marks on average.
- The model explains approximately 16% of the variation in overall student scores.

The relatively low R² indicates that the selected demographic and socioeconomic features alone are insufficient to accurately predict academic performance.

⚠️ Limitations

The dataset does not include several potentially important factors that could influence academic outcomes, such as:

Student attendance

Daily study hours

Learning habits

Access to educational resources

Motivation and engagement

Teacher or classroom-related factors

Additionally, the model uses a limited set of features and may not capture the complexity of student performance.

🚀 Future Work

Potential improvements and extensions include:

Incorporating attendance and study-hours data

Exploring behavioral and learning-related variables

Applying cross-validation for more reliable model evaluation

Performing hyperparameter tuning

Comparing additional regression models

Improving feature engineering

Investigating fairness and potential bias in predictive models

🛠️ Tech Stack

Python — Programming language

Pandas — Data manipulation and analysis

Matplotlib — Data visualization

Seaborn — Statistical visualization

Scikit-learn — Machine learning

Jupyter Notebook — Interactive analysis

📁 Project Structure

student-performance-analysis/
│
├── data/
│   └── StudentsPerformance.csv
│
├── student_analysis.ipynb
├── README.md
└── requirements.txt

👤 Author

Muzamil Naik

MSc Data Science Student
