# Exploratory Data Analysis: Student Performance Dataset

An exploratory data analysis (EDA) of student academic records using Python. It covers data quality checks, cleaning, descriptive statistics and visualisation. No machine-learning model is built.

> **Note:** The assignment brief was for a Cars dataset, but the supplied CSV contains student records. This project analyses the data actually supplied.

## Files

| File | Description |
|---|---|
| `custom_student_eda_dataset.csv` | Raw dataset (121 rows, 14 columns), labelled as dummy data |
| `EDA.ipynb` | Jupyter notebook with the analysis code |
| `EDA_Report.pdf` | Project report with cleaning decisions, charts and findings |

## Dataset

Columns: `Student_ID`, `Name`, `Department`, `Gender`, `Year`, `Attendance_Percent`, `Study_Hours_Per_Day`, `Internal_Marks`, `Assignment_Score`, `Previous_GPA`, `Backlogs`, `Internet_Access`, `Extracurricular_Activities`, `Final_Result`

## Data cleaning (as documented in the report)

- Removed 1 exact duplicate row, leaving 120 records
- Treated 3 out-of-range values as missing
- Filled missing numeric values with the median and categorical values with the mode

## Key findings (from the report)

- Internal marks and assignment scores are strongly correlated (r = 0.84)
- Study hours have a modest positive correlation with internal marks (r = 0.31)
- Mean internal marks: 60.87 (Pass) vs 45.88 (Needs Support)
- 56 students passed and 64 need support
- CSE is the largest department (34 students)

These are descriptive associations and do not show causation.

## Tools

Python, pandas, NumPy, Matplotlib, Seaborn, scikit-learn (label encoding only), Jupyter Notebook

## How to run

1. Clone this repository
2. Install the libraries: `pip install pandas numpy matplotlib seaborn scikit-learn notebook`
4. Run `jupyter notebook EDA.ipynb`

