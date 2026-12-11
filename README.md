## Exploratory Data Analysis (EDA) – Project Workflow

**1. Basic Summary and Dataset Understanding**

- Use Pandas to understand the dataset's structure and characteristics.
- Analyse the dataset's shape, columns, data types, and general statistical information.
- Identify the numerical and categorical columns present in the dataset.

**2. Missing Values and Duplicate Handling**

- Identify and handle missing values in the dataset.
- Remove duplicate rows to maintain data consistency.
- Handle missing values using:
  - **Categorical columns:** Replace missing values with the mode.
  - **Numerical columns:** Replace missing values with the mean or median, depending on the data distribution.

**3. Outlier Detection**

- Detect outliers using the Interquartile Range (IQR) method.
- Used box plots from the Seaborn library to visually identify potential outliers.
- No need to remove/clip outliers for this business requirement

**4. Feature Selection and Analysis**

- Identify the important features that influence business profit.
- Analyse features such as product, category, sales channel, date, and other relevant attributes.
- Examine how individual features contribute to overall profitability.

**5. Data Visualization**

- Visualize the dataset using various graphical techniques.
- Use bar plots and histograms with Seaborn and Matplotlib to understand distributions, patterns, and relationships between different variables.

**6. Time-Series Analysis**

- Analyse profit trends based on different time-related features:
  - Day of the week.
  - Day of the month.
  - Month of the year.
- Identify which days and months generate the highest profit.
- Derive business suggestions based on these temporal patterns.


**7. Insight Generation and Business Recommendations**

- Analyse the major features and their interrelationships using visualizations, data selection, and other analytical techniques.
- Identify meaningful patterns, trends, and factors affecting business performance.
- Derive actionable suggestions to maximize profit, improve business strategies, and gain a better understanding of the business.
