# **Employee Data Insights: Exploratory Data Analysis (EDA)**

## **Project Overview**

This project performs a comprehensive Exploratory Data Analysis (EDA) on a synthetic employee dataset containing 1,000 records. The goal is to uncover hidden patterns regarding salary distribution, departmental trends, and the correlation between professional experience and compensation.

Using Python's data science ecosystem, this analysis provides actionable insights into corporate pay structures, city-wise income variations, and workforce demographics.

## **Key Business Insights**

_**The Experience-Salary Link**_: A near-perfect positive correlation (0.98) exists between Experience and Salary, confirming a strictly meritocratic and tenure-based pay structure.

_**Departmental Stability**_: The HR and IT departments boast the highest average experience (19+ years), suggesting high retention rates or senior-level hiring preferences.

_**Geographic Trends**_: Delhi emerged as the highest-income city with an average salary of ₹1.27M, slightly outpacing Bangalore and Mumbai.

_**Pay Uniformity**_: Boxplot analysis reveals no significant outliers across departments, indicating a highly standardized and stable organizational salary band.

## **Technical Stack**

_**Language**_: Python 3.x

_**Data Manipulation**_: Pandas, NumPy

_**Data Visualization**_: Seaborn, Matplotlib

_**Environment**_: Google Colab / Jupyter Notebook

## **Features & Implementation**

_**Data Cleaning**_: Handled missing value verification and data type consistency checks.

_**Descriptive Statistics**_: Generated central tendency measures (mean, median) and dispersion metrics (std dev, range) for salary and age.

_**Grouped Analysis**_: Multi-level grouping by City and Department to identify regional performance and staffing levels.

## **Advanced Visualization**:

_**Histograms**_: To visualize the frequency of salary brackets.

_**Boxplots**_: To analyze interquartile ranges (IQR) and identify potential outliers in departmental pay.

_**Scatter Plots**_: To map the relationship between tenure and financial growth.

_**Correlation Heatmaps**_: To mathematically determine the strength of relationships between numerical variables.


## **Dataset**

The dataset includes the following features:

_**EmployeeID**_: Unique identifier

_**Name**_: Employee name

_**Age**_: Current age

_**Department**_: IT, HR, Finance, Marketing, Operations

_**City**_: Tier-1 Indian Cities (Bangalore, Mumbai, Delhi, Chennai, Hyderabad)

_**Experience**_: Total years of experience

_**Salary (INR)**_: Annual compensation
