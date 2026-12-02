Stack Overflow Developer Survey 2025 — Exploratory Data Analysis

Skillme Internship • Week 1 Deliverable
An end-to-end exploratory data analysis (EDA) uncovering developer demographics, work arrangements, job satisfaction, compensation patterns, and AI adoption from the 2025 Stack Overflow Developer Survey.


📌 Project Overview
Survey datasets often contain dozens of sparse write-in fields alongside high-value demographic and behavioral metrics. In this project, I audited 1,882 responses across 172 columns from so_dev_survey.csv,
isolated 18 core analytical features,handled missing values without sacrificing sample size, and generated summary tables and visualizations using Python.

Data Source
Dataset: Stack Overflow Developer Survey 2025 (so_dev_survey.csv)
Origin: Kaggle / Stack Overflow Annual Developer Survey
Dimensions: 1,882 rows × 172 columns (7.03 MB)

🛠️ Tech Stack & Methods
Python 3 & Jupyter Notebook / Google Colab
Pandas: Schema inspection (.head(), .info(), .describe()), missing value auditing (.isnull().sum()), frequency distributions (.value_counts()), and multi-metric aggregations (.groupby())
Matplotlib & Seaborn: Ranked horizontal/vertical bar charts 

💡 Key Insights Discovered
1.Top Countries
United States leads with 540 respondents (28.7%), followed by Germany (162) and the United Kingdom (127) across 98 countries.
2.Data Completeness
Core profile fields like WorkExp (1.1% missing; median 13.5 years) are nearly complete, whereas optional fields like ConvertedCompYearly (26.7% missing) and JobSat (23.3% missing) require targeted filtering.
3.AI Job Sentiment
Out of 1,827 valid responses to AIThreat, 68.0% (1,242) do not view AI as a threat to their job, while 18.4% (336) are unsure and 13.6% (249) view it as a threat.

📊 Visual Highlights
1. Top 10 Respondent Countries
2. Respondent Distribution by Age Group
3. Developer Sentiment on AI as a Job Threat

