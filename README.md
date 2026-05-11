Employee Data Insights: Exploratory Data Analysis (EDA) 
Project Overview
This project performs a comprehensive Exploratory Data Analysis (EDA) on a synthetic employee dataset containing 1,000 records. The goal is to uncover hidden patterns regarding salary distribution, departmental trends, and the correlation between professional experience and compensation.

Using Python's data science ecosystem, this analysis provides actionable insights into corporate pay structures, city-wise income variations, and workforce demographics.

Key Business Insights
The Experience-Salary Link: A near-perfect positive correlation (0.98) exists between Experience and Salary, confirming a strictly meritocratic and tenure-based pay structure.

Departmental Stability: The HR and IT departments boast the highest average experience (19+ years), suggesting high retention rates or senior-level hiring preferences.

Geographic Trends: Delhi emerged as the highest-income city with an average salary of ₹1.27M, slightly outpacing Bangalore and Mumbai.

Pay Uniformity: Boxplot analysis reveals no significant outliers across departments, indicating a highly standardized and stable organizational salary band.

Technical Stack
Language: Python 3.x

Data Manipulation: Pandas, NumPy

Data Visualization: Seaborn, Matplotlib

Environment: Google Colab / Jupyter Notebook

Features & Implementation
Data Cleaning: Handled missing value verification and data type consistency checks.

Descriptive Statistics: Generated central tendency measures (mean, median) and dispersion metrics (std dev, range) for salary and age.

Grouped Analysis: Multi-level grouping by City and Department to identify regional performance and staffing levels.

Advanced Visualization:

Histograms: To visualize the frequency of salary brackets.

Boxplots: To analyze interquartile ranges (IQR) and identify potential outliers in departmental pay.

Scatter Plots: To map the relationship between tenure and financial growth.

Correlation Heatmaps: To mathematically determine the strength of relationships between numerical variables.


Dataset
The dataset includes the following features:

EmployeeID: Unique identifier

Name: Employee name

Age: Current age

Department: IT, HR, Finance, Marketing, Operations

City: Tier-1 Indian Cities (Bangalore, Mumbai, Delhi, Chennai, Hyderabad)

Experience: Total years of experience

Salary (INR): Annual compensation
