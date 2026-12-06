EDA on Retail Sales Data

Oasis Infobyte SIP | Data Analytics | Level 1 - Task 1 Intern: Vijayashree

Objective

Perform an Exploratory Data Analysis (EDA) on a retail sales dataset to find sales trends, customer behaviour patterns and give actionable business recommendations.

Dataset

Retail Sales Dataset (Kaggle) with 1000 transactions and 9 columns: Transaction ID, Date, Customer ID, Gender, Age, Product Category, Quantity, Price per Unit, Total Amount.

Tools Used

Python, pandas, numpy, matplotlib, seaborn, Jupyter Notebook

What Was Done
Data inspection: shape, data types, null values, duplicates
Descriptive statistics: mean, median, mode, standard deviation
Time series analysis: monthly and quarterly sales trends
Customer demographics: age groups and gender breakdown
Product analysis: revenue and units sold by category
Correlation heatmap of numerical variables
Extra insights: revenue by age group vs category, sales by day of week
Conclusion with business recommendations
Key Findings
No null values and no duplicate rows in the dataset.
Average order value is about 456, but the median is 135, so a few high-value orders pull the average up.
Highest sales month: May 2023. Lowest: September 2023. Q4 2023 is the best quarter.
Electronics, Clothing and Beauty bring similar revenue, with Beauty slightly lower.
Male and female customers spend almost the same per order.
Price per Unit has a strong correlation with Total Amount (0.85); Age has almost none.
Saturday has the highest sales and Thursday the lowest.
Business Recommendations
Increase stock and marketing before peak months and run offers in low months like September.
Target specific age groups with the categories they prefer, and promote Beauty to the 56+ group.
Focus promotions on weekends and run flash sales on weak days like Thursday.
Reward top-spending customers with a loyalty programme.
Note

The dataset has only product categories (no individual product names), so the "Top 10" analysis is done on the top 10 customers by total spend.

Files
EDA_Retail_Sales.ipynb - main notebook with code, charts and observations
retail_sales_dataset.csv - dataset used
screenshots/ - chart screenshots
README.md - project description
