# 📊 Job Market Analysis | Data Science Job Market Trends

## 📌 Overview

This project focuses on analyzing Data Science-related job market trends to identify hiring patterns, salary distributions, in-demand technical skills, job roles, and industry-wise recruitment.

The project involves data cleaning and preprocessing using Python and Pandas, followed by data analysis and visualization using Microsoft Power BI.

An interactive dashboard was developed to present meaningful insights into the Data Science job market and help understand the skills, qualifications, salaries, and locations preferred by employers.

## 🎯 Project Objectives

- Analyze Data Science-related job market trends.
- Identify states with the highest number of job openings.
- Compare salary distributions across states and job roles.
- Identify the most demanded technical skills.
- Analyze industry-wise hiring trends.
- Understand the relationship between education levels and salaries.
- Build an interactive Power BI dashboard to visualize insights.

## 📂 Dataset Information

The dataset was collected from a SQL database and converted into CSV format for analysis.

| Description | Details |
|---|---|
| Domain | Data Science Job Market |
| Original Records | 742 |
| Original Columns | 41 |
| Cleaned Records | 742 |
| Cleaned Columns | 42 |
| Data Format | CSV |
| Data Source | SQL Database |

### Important Dataset Attributes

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

- **Python** – Data processing and analysis.
- **Pandas** – Data cleaning and manipulation.
- **NumPy** – Numerical operations.
- **Jupyter Notebook** – Development and analysis environment.
- **Microsoft Power BI** – Dashboard development and visualization.
- **GitHub** – Project documentation and version control.

## 🔄 Project Workflow

### 1. Data Collection
- Imported the original job market dataset in CSV format.
- Examined the dataset structure, attributes, and data types.

### 2. Data Cleaning and Preprocessing

Performed data cleaning and preprocessing using Python and Pandas.

Operations included:

- Identifying missing and invalid values.
- Handling `-1` values in multiple columns.
- Cleaning salary-related columns.
- Creating new salary attributes:
  - `min_salary`
  - `max_salary`
  - `avg_salary`
- Extracting state information from the location column.
- Processing job titles and technical skill attributes.
- Exporting the cleaned dataset as `cleaned_jobs.csv`.

### 3. Exploratory Data Analysis

Analyzed the dataset to understand:

- Job openings across different states.
- Average salary comparisons across states.
- Most demanded job roles.
- Most required technical skills.
- Industry-wise hiring trends.
- Salary comparisons across job roles.
- Relationship between education levels and salaries.

### 4. Power BI Dashboard

Imported the cleaned dataset into Microsoft Power BI and developed an interactive dashboard.

The dashboard contains:

- Total Jobs
- Average Salary
- Total Companies
- Jobs by State
- Most Demanded Job Roles
- Most Required Skills
- Average Salary by Job Roles
- Industry-wise Hiring Analysis
- State Filter / Slicer

## 📊 Dashboard Preview

![Job Market Analysis Dashboard](Dashboard%20Visualization.webp)

The dashboard provides an interactive overview of job openings, salary trends, technical skills, job roles, and industry-wise hiring patterns.

## 🔍 Key Insights

**1. Most Demanded Job Role**

Data Scientist is the most demanded job role, with 313 job openings.

**2. Top Hiring State**

California (CA) has the highest number of job openings, with 152 postings.

**3. Most Required Technical Skills**

Python is the most required skill, followed by Excel and SQL.

| Technical Skill | Job Postings |
|---|---:|
| Python | 392 |
| Excel | 388 |
| SQL | 380 |
| AWS | 176 |

**4. Salary Trends**

Director and Machine Learning Engineer roles have higher average salaries among the job roles analyzed.

**5. Industry-wise Hiring**

Multiple industries are actively hiring Data Science professionals, with IT and Software industries showing significant hiring activity.

**6. Education and Salary**

Higher education levels are associated with better average salary packages in the analyzed dataset.

## 📈 Dashboard KPIs

| KPI | Value |
|---|---:|
| Total Jobs | 742 |
| Average Salary | 101.48K |
| Total Companies | 343 |
| Highest Hiring State | California |
| Most Demanded Role | Data Scientist |

## 📁 Repository Structure

```text
Job-Market-Analysis/
│
├── README.md
│
├── Dataset/
│   ├── job_market_analysis.csv
│   └── cleaned_jobs.csv
│
├── PowerBI/
│   └── Job_Market_Analysis.pbix
│
├── Dashboard/
│   └── Dashboard Visualization.webp
│
└── Report/
    └── Report.pdf
```

## 🏁 Conclusion

This project provides an analysis of Data Science-related job market trends through data cleaning, preprocessing, exploratory analysis, and interactive visualization.

By combining Python and Power BI, the project identifies important hiring patterns, salary distributions, in-demand technical skills, and industry-wise recruitment trends.

The interactive dashboard presents these findings in an easy-to-understand format, providing useful insights for job seekers and organizations.

---

**Project Domain:** Data Analytics / Data Science

**Tools:** Python | Pandas | NumPy | Jupyter Notebook | Power BI

⭐ If you find this project useful, feel free to explore the repository and share your feedback!
