📌 Project Overview

This project performs an advanced Exploratory Data Analysis (EDA) on a real-world car crash dataset to identify behavioral and regional factors influencing road accident severity.
The analysis goes beyond basic visualization by incorporating feature engineering, statistical hypothesis testing, and risk-based insights.

🎯 Objective

Identify key driving behaviors contributing to high accident rates

Engineer a composite risk metric for accident-prone regions

Validate insights using statistical testing

Provide data-driven recommendations for traffic safety policies

📊 Dataset Description

The dataset contains state-wise car crash statistics, including:

Total number of crashes

Alcohol involvement

Speeding involvement

Lack of previous driving experience

Other contributing factors

Each row represents aggregated crash data for a U.S. state.

🛠️ Tools & Technologies

Python

Pandas – data manipulation

NumPy – numerical computation

Matplotlib & Seaborn – data visualization

SciPy – hypothesis testing

🔎 Analysis Workflow
1️⃣ Data Understanding & Cleaning

Inspected data structure, types, and distributions

Handled missing values using statistical methods

Removed duplicate records

Filtered numerical features for correlation analysis

2️⃣ Feature Engineering (Advanced)

Created a Composite Risk Score by combining multiple risky driving behaviors:

Risk Score = Speeding + Alcohol + No Previous Experience


This metric helps quantify overall driving risk per state.

3️⃣ Univariate & Bivariate Analysis

Distribution analysis of individual risk factors

Relationship analysis between risk score and total crashes

Identification of outliers and high-risk regions

4️⃣ Group-wise Analysis

Compared average crash counts across states

Identified top high-risk states based on aggregated metrics

Visualized regional risk patterns

5️⃣ Correlation Analysis

Performed correlation analysis on numerical features only

Identified strong positive relationships between:

Alcohol involvement and total crashes

Speeding behavior and accident severity

Composite risk score and crash frequency

6️⃣ Hypothesis Testing (Statistical Validation)

Hypothesis:
States with high alcohol involvement experience significantly more crashes.

Applied Independent T-Test

Significance level: α = 0.05

Result: Statistically significant difference, confirming alcohol as a major risk factor

📈 Key Insights

Alcohol and speeding are the strongest contributors to accident severity

States with higher composite risk scores show disproportionately higher crash counts

Risk-based metrics can help prioritize regions for traffic interventions

🧠 Business & Policy Recommendations

Strengthen alcohol-related traffic law enforcement

Target high-risk states for awareness campaigns

Use composite risk scoring for preventive safety planning

🏁 Conclusion

This advanced EDA demonstrates how feature engineering and statistical validation can transform raw accident data into actionable insights.
The findings can support data-driven decision-making for improving road safety and reducing fatalities.