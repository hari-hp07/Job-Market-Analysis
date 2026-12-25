
# 📊 Job Market Analysis – Data Science Job Market Trends

## 📌 Project Overview

This project focuses on analyzing Data Science-related job market trends to understand hiring patterns, salary distributions, in-demand technical skills, job roles, and industry-wise recruitment.

The project uses **Python, Pandas, and NumPy** for data cleaning, preprocessing, and exploratory data analysis (EDA), followed by **Microsoft Power BI** for interactive dashboard development and visualization.

The objective is to identify important job market patterns and provide meaningful insights into the skills, salaries, job roles, and locations preferred by employers.

## 🎯 Project Objectives

- Analyze Data Science-related job market trends.
- Identify states with the highest number of job openings.
- Compare salary distributions across states and job roles.
- Identify the most demanded technical skills.
- Analyze industry-wise hiring trends.
- Understand the relationship between education levels and salaries.
- Develop an interactive Power BI dashboard to visualize insights.

## 📂 Dataset Information

The dataset was collected from a SQL database and converted into CSV format for analysis.

| Dataset Details | Information |
|---|---|
| Original Dataset | 742 Rows × 41 Columns |
| Cleaned Dataset | 742 Rows × 42 Columns |
| Domain | Data Science Job Market |
| Format | CSV |
| Source | SQL Database |

### Important Attributes

- Job Title
- Salary Estimate
- Company Name
- Location
- Industry
- Sector
- Revenue
- Technical Skills
- Degree Requirements
- Average Salary

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Data processing and analysis |
| Pandas | Data cleaning and manipulation |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |
| Jupyter Notebook | Analysis environment |
| Microsoft Power BI | Interactive dashboard |
| GitHub | Project documentation and version control |

## 🔄 Project Workflow

### 1. Library Imports
Imported the required Python libraries for data manipulation, numerical operations, and visualization.

### 2. Data Loading
Imported the original CSV dataset into Python using Pandas.

### 3. Initial Data Inspection
- Examined dataset dimensions.
- Checked column names and data types.
- Generated descriptive statistics.
- Inspected numerical and categorical attributes.

### 4. Missing Values and Invalid Values
- Identified missing values.
- Checked invalid entries.
- Examined `-1` placeholder values.

### 5. Data Cleaning
- Removed duplicate records.
- Standardized column names and text values.
- Handled missing-value markers.
- Prepared data for further analysis.

### 6. Salary Preprocessing
- Processed salary-related columns.
- Created `min_salary`, `max_salary`, and `avg_salary`.
- Calculated missing average salary values where possible.

### 7. Feature Extraction
- Extracted state information from job locations.
- Prepared job role and company attributes.
- Identified technical skill indicator columns.

### 8. Exploratory Data Analysis (EDA)
Analyzed:
- Job openings by state.
- Most demanded job roles.
- Industry-wise hiring.
- Average salary by job role.
- Technical skill requirements.
- Education and salary relationships.

### 9. Data Visualization
Created visualizations to understand:
- State-wise job distribution.
- Job role demand.
- Most required technical skills.
- Average salary comparisons.
- Industry-wise job distribution.

### 10. Exporting the Cleaned Dataset
Exported the processed dataset into CSV format for further analysis and Power BI dashboard development.

## 📊 Power BI Dashboard

Developed an interactive dashboard using Microsoft Power BI.

### Dashboard Components

- Total Jobs
- Average Salary
- Total Companies
- Jobs by State
- Most Demanded Job Roles
- Most Required Skills
- Average Salary by Job Role
- Industry-wise Hiring Analysis
- State Filter / Slicer

## 📸 Dashboard Preview

![Job Market Analysis Dashboard](Dashboard%20Visualization.webp)

## 🔍 Key Insights

1. **Most Demanded Job Role:** Data Scientist leads with 313 job postings.
2. **Top Hiring State:** California (CA) has the highest number of job openings, with 152 postings.
3. **Most Required Skills:** Python leads with 392 postings, followed by Excel (388) and SQL (380).
4. **Salary Trends:** Director and Machine Learning Engineer roles have higher average salaries among the analyzed roles.
5. **Industry Demand:** Multiple industries actively recruit Data Science professionals.
6. **Education and Salary:** Higher education levels are associated with better average salary packages in the dataset.

## 📈 Dashboard KPIs

| KPI | Value |
|---|---:|
| Total Jobs
