# Data Jobs Salary Calculator – Excel Analytics Dashboard

![data_jobs_and_salary_calculator](https://github.com/user-attachments/assets/52c95892-7d03-4749-8cac-265b4f10a86a)


An interactive Excel dashboard built to analyze global data job market trends and dynamically calculate median salaries using multi-condition formula logic.

---

## Project Objective

Develop a fully dynamic salary analysis dashboard that enables users to filter job market data by role, country, and employment type, and instantly compute relevant salary metrics.

---

## Technical Skills Demonstrated

- Advanced Excel formulas (MEDIAN, IF, ISNUMBER, SEARCH)
- Array-based multi-condition filtering
- Structured Table references
- Dynamic dropdown controls (Data Validation)
- KPI metric calculations
- Conditional formatting
- Data cleaning and preprocessing
- Dashboard layout and visualization design

---

## Core Calculation Logic

Median salary is calculated dynamically using simultaneous conditions:

- Selected Job Title  
- Selected Country  
- Selected Employment Type  
- Exclusion of zero / invalid salary values  

The filtering logic replicates SQL-style WHERE conditions directly inside Excel formulas.

Example logic structure:

MEDIAN(
  IF(
    (Job_Title = Selected_Title) *
    (Country = Selected_Country) *
    (Salary <> 0) *
    (ISNUMBER(SEARCH(Selected_Type, Employment_Type))),
    Salary
  )
)

---

## Dashboard Features

- Dynamic Median Salary Calculator
- Jobs Available KPI Counter
- Job Title Salary Comparison Chart
- Employment Type Salary Breakdown
- Country-Level Salary Visualization
- Fully Interactive Filtering Controls

---

## Data Processing

- Removed zero or invalid salary records
- Standardized employment type values
- Converted raw dataset into structured Excel tables
- Optimized formula references for scalability


<img width="1477" height="554" alt="salary_calculator" src="https://github.com/user-attachments/assets/1ec44c0e-54fc-4737-a3f6-4d1564a8ec20" />


---

## Dataset Fields

- Job Title
- Salary (Yearly Average)
- Job Country
- Employment Type
- Job Schedule Type
- Job Platform
- Posting Volume

---

## Skills Demonstrated

This project reflects strong capability in:

- Implementing conditional statistical calculations
- Translating business filters into formula logic
- Designing interactive analytical tools in Excel
- Structuring raw data for analysis
