# 📊 Employee Data Analysis (EDA) Project

## 🚀 Project Overview

This project demonstrates a complete **Exploratory Data Analysis (EDA)** workflow using Python on an employee dataset containing real-world data quality issues such as missing values, duplicate records, inconsistent formatting, and incorrect data types.

The goal of this project is to clean the data, perform exploratory analysis, generate business insights, and practice the analytical thinking expected from a Data Analyst.

---

## 🎯 Objectives

- Clean and preprocess raw data
- Handle missing values and duplicates
- Standardize inconsistent entries
- Perform exploratory data analysis (EDA)
- Generate actionable business insights
- Strengthen Python and analytical skills

---

## 📁 Dataset Information

The dataset contains employee-related information such as:

| Column | Description |
|----------|------------|
| employee_id | Unique employee identifier |
| age | Employee age |
| gender | Gender of employee |
| department | Department name |
| experience_years | Years of experience |
| salary | Employee salary |
| performance_score | Performance rating |
| joining_date | Date of joining |
| city | Employee location |

---

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

---

## 🧹 Data Cleaning Steps

### 1. Removed Duplicate Records

```python
df_clean = df.drop_duplicates()
2. Handled Missing Values
df_clean['salary'] = df_clean['salary'].fillna(
    df_clean['salary'].median()
)
3. Converted Data Types
df_clean['salary'] = pd.to_numeric(
    df_clean['salary'],
    errors='coerce'
)
4. Standardized Categorical Values
Fixed department naming inconsistencies
Removed extra spaces
Standardized text formatting
📈 Exploratory Data Analysis
Salary Analysis
Average Salary by Department
df_clean.groupby('department')['salary'] \
        .mean() \
        .sort_values(ascending=False)
Highest Paid Employee
df_clean.loc[df_clean['salary'].idxmax()]
Performance Analysis
Average Performance by Department
df_clean.groupby('department')['performance_score'] \
        .mean()
Correlation Analysis
Correlation Matrix
df_clean[
    ['age',
     'experience_years',
     'salary',
     'performance_score']
].corr()
📊 Visualizations

The project includes:

Salary Distribution Histogram
Department-wise Salary Comparison
Performance Score Analysis
Correlation Heatmap
Experience Distribution
Boxplots for Outlier Detection
💡 Key Insights
Insight 1

Employees with more experience generally earn higher salaries.

Insight 2

Some departments consistently show higher average compensation than others.

Insight 3

Performance scores have a positive relationship with salary growth.

Insight 4

Data quality issues can significantly impact business reporting and decision-making.

📚 Skills Demonstrated
Data Cleaning
Data Wrangling
Exploratory Data Analysis
Data Visualization
Business Analysis
Statistical Thinking
Problem Solving
Insight Generation
📂 Project Structure
Employee-EDA-Project/
│
├── data/
│   └── employee_dataset.csv
│
├── notebooks/
│   └── employee_eda.ipynb
│
├── README.md
│
└── requirements.txt
▶️ How to Run
Clone the Repository
git clone https://github.com/yourusername/employee-eda-project.git
Install Dependencies
pip install -r requirements.txt
Launch Jupyter Notebook
jupyter notebook

Open:

employee_eda.ipynb
🔮 Future Improvements
Build an interactive Power BI dashboard
Create KPI tracking dashboards
Apply machine learning models
Automate data quality checks
Deploy insights using Streamlit
👨‍💻 Author

Abhishek Bansal

Aspiring Data Analyst focused on:

Python
SQL
Statistics
Power BI
Business Analytics
Connect With Me
LinkedIn: Add your profile link
GitHub: Add your GitHub profile link

⭐ If you found this project useful, consider giving it a star.
