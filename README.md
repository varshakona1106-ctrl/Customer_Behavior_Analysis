# Customer Shopping Behavior Analysis
Analysed customer shopping behavior using Python, PostgreSQL, and Power BI

Built an end-to-end data analytics project using Python, PostgreSQL, and Power BI to understand how retail customers shop and presented the results in a report and a Gamma presentation.


**Overview**

A retail company wants to improve sales, customer satisfaction, and loyalty. Management has noticed changes in buying patterns across age groups, product categories, and shipping options, and wants to know which factors (discounts, reviews, seasons, subscriptions) drive purchases.
Business question: How can the company use shopping data to find trends, improve customer engagement, and improve its marketing and product strategy?
What this project covers:
•	Loading and exploring the dataset in Python
•	Cleaning the data and creating new features
•	Loading the clean data into PostgreSQL and answering 10 business questions with SQL
•	Building an interactive Power BI dashboard
•	Writing a project report and a presentation (made with Gamma)

**Dataset**

File - data/customer_shopping_behavior.csv

Rows - 3,900 customers

Columns - 18

Main columns: customer ID, age, gender, item purchased, category, purchase amount (USD), location, size, color, season, review rating, subscription status, shipping type, discount applied, promo code used, previous purchases, payment method, frequency of purchases.

**Tools**

Data loading, EDA and cleaning - Python (pandas), Jupyter Notebook

Database connection - SQLAlchemy, psycopg2

SQL analysis - PostgreSQL, pgAdmin

Dashboard	- Power BI Desktop

**Steps**

1.	Load the data: read the CSV into a pandas DataFrame.
2.	Explore (EDA): check shape, data types, summary statistics, and missing values.
3.	Clean the data:
o	Filled 37 missing review ratings with the median rating of each product category.
o	Renamed columns to lowercase with underscores.
o	Dropped promo_code_used, which was identical to discount_applied.
5.	Create features: added an age_group column (Young Adult, Adult, Middle-aged, Senior) from age.
6.	Load into PostgreSQL: wrote the clean DataFrame to a customer table using SQLAlchemy.
7.	Analyse with SQL: answered 10 business questions (see below).
8.	Build the dashboard: created an interactive Power BI dashboard connected to PostgreSQL.

**SQL questions answered**

1.	Total revenue by gender
2.	Customers who used a discount but still spent above the average
3.	Top 5 products by average review rating
4.	Average spend: Standard vs Express shipping
5.	Do subscribers spend more than non-subscribers?
6.	Top 5 products with the highest share of discounted purchases
7.	Customer segments: New, Returning, and Loyal
8.	Top 3 most purchased products in each category
9.	Do repeat buyers also subscribe?
10.	Revenue contribution of each age group
SQL techniques used: aggregations, CASE WHEN, subqueries, CTEs, and window functions (ROW_NUMBER).

**Dashboard**

The Power BI dashboard includes:

•	KPI cards: total revenue, number of customers, average purchase amount, average review rating

•	Charts: subscription split (donut), revenue and orders by category, revenue and sales by age group

•	Slicers: subscription status, gender, category and shipping type, so every chart can be filtered

Interactive demo: Watch the dashboard demo
Presentation: View the Gamma presentation

**Results**

Metric Values

Customers - 3,900

Total revenue - $233,081

Average purchase amount	- $59.76

Average review rating	- 3.75 / 5

Subscribed customers - 27%

Purchases with a discount	- 43%

**Key findings**

•	Categories: Clothing (44.7%) and Accessories (31.8%) bring in about 76% of revenue.

•	Gender: Male customers give 67.7% of revenue, but women spend about the same per purchase ($60.25 vs $59.54).

•	Subscription: Subscribers spend about the same as non-subscribers ($59.5 vs $59.9), so the subscription is not increasing spend.

•	Discounts: Discounted purchases do not show higher spend or better ratings than full-price purchases.

•	Age: Young Adults (18-31) give the most revenue (26.7%), but all age groups are close.

•	Loyalty: About 80% of customers have more than 10 previous purchases.

•	Season: Fall has the highest revenue.

**Recommendations**

•	Focus marketing and stock on Clothing and Accessories.

•	Improve subscription benefits and test giving fewer discounts.

•	Attract more female customers.

•	Plan campaigns around Fall.
