Overall EDA Report – AI Impact on Jobs (2030 Dataset)

Total Records: 3000
Total Features: 18
Dataset Type: Mixed (Categorical + Numerical)

🔹 1. Dataset Overview

The dataset contains information about different job roles and how they may be impacted by AI by the year 2030.
It includes:

Job titles

Skills levels (10 skills scored numerically)

Salary & experience

AI Exposure Index

Automation probability

Education level

Risk categories

This helps us understand which jobs are more likely to be affected by AI.

🔹 2. Data Quality

No missing values in the dataset

All numeric columns are clean

Categorical columns include:

Job_Title

Education_Level

Risk_Category

Dataset is ready for analysis without cleaning.

🔹 3. Descriptive Statistics Summary
Numerical Data Insights

Average salary: ~$65,000

Average years of experience: ~8 years

AI Exposure Index ranges: 0.10 → 1.00

Automation Probability ranges: 0.05 → 0.95

Skill values are normally distributed around 0.4–0.7

🔹 4. Unique Job Titles

The dataset contains 50 unique job titles (non-repeating).
Examples include:

AI Engineer

Data Scientist

Mechanic

Teacher

Lawyer

Chef

Graphic Designer

Financial Analyst

Security Guard

Retail Worker
…and more.

🔹 5. Category Distribution (Your defined categories)

Jobs were categorized as:

Category	Count
Tech/AI	High impact, but fewer jobs
Creative	Moderate count
Traditional	Large portion
Other	Largest group

The “Other” category includes jobs like:
Lawyer, Financial Analyst, HR Specialist, Marketing Manager, etc.

🔹 6. Correlation Insights

Key relationships observed:

📌 High positive correlations

AI Exposure Index ↗ Automation Probability

AI Exposure Index ↗ Tech_Growth_Factor

This means higher AI impact → higher potential automation.

📌 Salary

Salary has weak correlation with AI risk
→ High salary ≠ low AI risk.

🔹 7. Outlier Analysis

Salary has few outliers (very high earners)

Experience also has some high-point values

AI Exposure & automation probability have no extreme outliers

🔹 8. Job Impact Analysis (Most affected by AI)

Sorted by AI_Exposure_Index (1.0 = highest possible impact):

✔ Jobs with maximum (1.0) AI impact:

Lawyer

Graphic Designer

Data Scientist

UX Researcher

Chef

Security Guard

Construction Worker

Marketing Manager

Mechanic

HR Specialist

✔ Jobs with very high (0.90–0.99) AI impact:

AI Engineer

Financial Analyst

Retail Worker

Customer Support Roles

Administrative Assistants

🔹 9. Category-Level Impact
🔥 Most AI-Affected Category → Tech/AI

AI Engineer, Data Scientist, etc.

🎨 Creative Jobs → High risk

Graphic designers & UX roles highly impacted due to generative AI.

🛠 Traditional Jobs → Mixed**

Some manual labor jobs show surprisingly high automation risk (based on dataset).

📚 Other Jobs → High Documentation/Analysis Automation**

Lawyer, HR Specialist, Marketing Manager.

🔹 10. Education Level Analysis

Jobs requiring lower education often show higher automation risk.

Jobs needing graduate-level education show mixed risk.


