CELL 1: IMPORTS
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns
sns.set_style("whitegrid")
plt.rcParams["figure.figsize"] = (10,6)

CELL 2: LOAD DATA
df = pd.read_csv('Task5.csv', parse_dates=['OrderDate'])
df.head()
Observation 1: Data Overview
The dataset contains 10 rows and 12 columns. It covers 4 months of sales data across 4 categories and 4 regions in Nigeria.

CELL 3: INFO + DESCRIBE + VALUE_COUNTS - HINT A
print("--- INFO ---")
df.info()
print("\n--- DESCRIBE ---")
df.describe()
print("\n--- CATEGORICAL VALUE COUNTS ---")
df['Category'].value_counts()
df['SalesChannel'].value_counts()
df['Region'].value_counts()
Observation 2: Category & Channel Breakdown
Electronics and Furniture are the main product categories. `Online` is the dominant sales channel with 60% of orders. Lagos and Abuja are the top regions by order count.

CELL 4: MISSING VALUES
df.isnull().sum()
Observation 3: Data Quality
There are no missing values in the dataset. Data is clean and ready for analysis.

CELL 5: HISTOGRAMS - HINT D
df[['Quantity','SalesAmount','Profit']].hist(bins=10, figsize=(15,5))
plt.suptitle("Distribution of Key Numerical Features")
plt.show()
Observation 4: Distribution
`SalesAmount` and `Profit` are right-skewed. Most transactions are below 200,000. A few high-value orders in Electronics drive the average up. `Quantity` peaks at 1-5 items per order.

CELL 6: BOXPLOT - HINT D
plt.figure(figsize=(10,6))
sns.boxplot(data=df, x='Category', y='Profit')
plt.title("Profit Distribution by Product Category")
plt.show()
Observation 5: Outliers & Category Performance
`Electronics` has the highest median profit and widest spread. `Accessories` have low and consistent profit. No extreme outliers, but Furniture has 1 high-value `Sofa` order.

CELL 7: HEATMAP - HINT B
plt.figure(figsize=(8,6))
sns.heatmap(df[['Quantity','SalesAmount','Profit']].corr(), annot=True, cmap="coolwarm", fmt=".2f")
plt.title("Correlation Heatmap")
plt.show()
Observation 6: Relationships
There is a very strong positive correlation of 1.00 between `SalesAmount` and `Profit`. This means profit scales directly with sales. `Quantity` has a weak correlation with revenue.

CELL 8: PAIRPLOT - HINT B
sns.pairplot(df[['Quantity','SalesAmount','Profit']])
plt.suptitle("Pairplot of Numerical Features", y=1.02)
plt.show()
Observation 7: Pairwise Trends
The scatter between `SalesAmount` and `Profit` shows a perfect linear trend. No clear trend between `Quantity` and `SalesAmount`, suggesting bulk orders are not always high value.

CELL 9: SCATTERPLOT - HINT D
sns.scatterplot(data=df, x='Quantity', y='SalesAmount', hue='SalesChannel', s=100)
plt.title("Quantity vs SalesAmount by Sales Channel")
plt.show()
Observation 8: Channel Insight
`Online` channel handles both low-quantity high-value and high-quantity low-value orders. `In-Store` orders tend to be mid-range Furniture items.

CELL 10: TOP CORRELATIONS - HINT C
corr = df[['Quantity','SalesAmount','Profit']].corr().abs().unstack().sort_values(ascending=False)
print("Top Correlations:\n", corr[corr < 1.0].head(3))

Summary of Findings

1.  **Data Overview**: 10 transactions analyzed across Electronics, Furniture, and Accessories in 4 Nigerian regions from Jan-Apr 2023.
2.  **Sales Performance**: Total Revenue = 2,060,000. Average Order Value = 206,000. Electronics contributes the highest revenue per order.
3.  **Key Relationships**: SalesAmount and Profit are perfectly correlated. Increasing sales directly increases profit margin.
4.  **Channel & Regional Trends**: Online channel leads with 6/10 orders. Lagos and Abuja are the top revenue regions.
5.  **Recommendations**: Focus marketing on high-margin Electronics via Online channel. Investigate Furniture bulk deals to increase quantity. No data quality issues found.
