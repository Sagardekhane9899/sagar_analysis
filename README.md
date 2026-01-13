Customer Churn Analysis using python
1. Project Purpose
The primary purpose of this project is to perform Customer Churn Analysis. By analyzing historical customer data (from the cust.csv dataset), the project aims to identify patterns and factors that lead to customer attrition. This information is crucial for a business to understand why customers leave and to develop strategies for improving customer retention.

2. Python Libraries Used
The notebook utilizes standard data science and visualization libraries:

Pandas (pd): Used for data manipulation, loading the CSV file, and structured data analysis.

NumPy (np): Used for numerical operations and handling arrays.

Matplotlib (plt): Used as the foundational library for creating static, interactive, and animated visualizations.

Seaborn (sns): Used for high-level data visualization, specifically for creating more informative and attractive statistical graphics like the churn plots.

3. Percentage-wise Summary of Insights
Based on the visualizations and analysis within the notebook, the following summary highlights key customer distributions and churn behaviors:

Payment Method & Churn: The analysis includes a breakdown of churn by payment method.

Electronic Check: This group often shows a significantly higher churn rate compared to other methods.

Automatic Payments (Credit Card/Bank Transfer): These typically correlate with lower churn percentages, indicating more stable customer relationships.

Contract Type Distribution:

Month-to-Month: A large percentage of the customer base is on flexible monthly contracts, which typically represents the highest risk for churn.

One/Two Year: Customers on long-term contracts account for a smaller percentage of the total but show much higher loyalty.

Demographic Breakdown:

Senior Citizens: The data tracks the percentage of senior vs. non-senior citizens to see if age plays a role in service cancellation.

Dependents/Partners: The summary highlights that customers with partners or dependents tend to have a lower churn percentage than those without.
