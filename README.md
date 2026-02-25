📊 Student Performance Analysis
📌 Project Overview

This project analyzes factors influencing student academic performance using demographic and socioeconomic data.

The goal is to identify:
Why some students underperform
Which groups are academically at risk
What actionable interventions schools can implement

🎯 Business Problem
A school administration wants to understand:
Why are some students performing poorly?
Which socioeconomic factors impact performance?
Which student groups require targeted intervention?

🗂 Dataset Information

The dataset contains information for 1000 students including:
Gender
Race/Ethnicity
Parental level of education
Lunch type
Test preparation course
Math, Reading, Writing scores

A new feature overall_score was created as:
overall_score = (math + reading + writing) / 3

🔍 Key Insights
Students with free/reduced lunch score ~8–9 points lower on average.
Completing test preparation improves performance by ~7–8 points.
Parental education level positively correlates with student performance.
Socioeconomic factors influence performance more than subject difficulty.


🤖 Predictive Modeling

Target Variable: overall_score

Features Used:
Lunch type
Test preparation
Parental education
Gender
Race/Ethnicity

Models Used:
Linear Regression
Random Forest Regressor

Model Performance (Linear Regression):
   MAE ≈ 10.49 (average prediction error in marks)
   R² ≈ 0.16 (model explains ~16% of variance)


⚠ Limitations

No attendance data
No study hours information
No psychological/behavioral features
Model explains limited variance


🚀 Future Improvements

Include attendance and study hours
Add behavioral/psychological factors
Apply cross-validation
Perform hyperparameter tuning


🛠 Technologies Used

Python
Pandas
Matplotlib
Seaborn
Scikit-learn
Jupyter Notebook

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
Muzamil
BSc Computer Science Student
Aspiring Data Analyst / Data Scientist