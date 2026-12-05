# E-Commerce-Customer-Churn-Analysis

**Project Overview**

This project focuses on analyzing customer churn in an e-commerce business using MySQL. The objective is to understand customer attrition patterns, identify factors associated with churn, and generate meaningful insights that can help businesses improve customer retention and satisfaction.
The project involves data cleaning, data transformation, exploratory data analysis, aggregate functions, subqueries, and table joins using SQL.

**Problem Statement**

E-commerce businesses face challenges in retaining customers and maintaining long-term customer relationships. Understanding customer behavior, satisfaction levels, payment preferences, purchase patterns, and complaints can help businesses identify potential reasons for customer churn.
This project analyzes historical customer data to identify churn patterns and provide insights that can support better customer retention strategies.

**Dataset Description**

The project uses an e-commerce customer churn dataset. A separate `customer_returns` table was also created as part of the assignment. It contains customer-related information such as:

- Customer ID

- Gender

- Tenure

- Preferred Login Device

- City Tier

- Warehouse-to-Home Distance

- Preferred Payment Mode

- Preferred Order Category

- Satisfaction Score

- Number of Orders

- Cashback Amount

- Coupon Usage

- Customer Complaints

- Churn Status

**Project Workflow**

**1. Data Cleaning**

- Handled missing numerical values using mean imputation.

- Handled missing categorical/numeric values using mode imputation.

- Removed outliers where `WarehouseToHome` values were greater than 100.

- Standardized inconsistent values in login device, order category, and payment mode columns.

**2. Data Transformation**

- Renamed `PreferedOrderCat` to `PreferredOrderCat`.

- Renamed `HourSpendOnApp` to `HoursSpentOnApp`.

- Created a `ComplaintReceived` column with Yes/No values.

- Created a `ChurnStatus` column with Churned/Active values.

- Dropped the original `Churn` and `Complain` columns after creating the new columns.

**3. Data Exploration & Analysis**

1. Count of churned and active customers.

2. Average tenure and total cashback amount of churned customers.

3. Percentage of churned customers who complained.

4. City tier with the highest number of churned customers in the Laptop & Accessory category.

5. Most preferred payment mode among active customers.

6. Total order amount hike for single customers preferring mobile phones.

7. Average number of registered devices among UPI users.

8. City tier with the highest number of customers.

9. Gender with the highest coupon usage.

10. Customer count and maximum app usage hours by order category.

11. Total orders placed by credit card users with the maximum satisfaction score.

12. Average satisfaction score of customers who complained.

13. Preferred order categories among customers using more than five coupons.

14. Top three order categories with the highest average cashback.

15. Preferred payment modes based on average tenure and total order count conditions.

16. Customer churn breakdown by warehouse-to-home distance categories.

17. Order details of married customers living in City Tier-1 with above-average order counts.

**4. Customer Returns Analysis**

Created a separate `customer_returns` table and inserted eight return records.
Used an `INNER JOIN` to combine customer and return information and retrieve customers who had both churned and submitted complaints.

**Key Business Objectives**

- Understand customer churn patterns.

- Identify customer groups with higher churn.

- Examine the relationship between complaints and churn.

- Understand customer payment preferences.

- Analyze customer purchase and coupon usage behavior.

- Evaluate satisfaction levels.

- Support data-driven customer retention strategies.

**Conclusion**

This project provided practical experience in using MySQL to clean, transform, and analyze e-commerce customer data. By applying SQL queries and analytical techniques, the project explored customer churn patterns, payment preferences, customer satisfaction, complaints, and purchasing behavior.
The analysis demonstrates how SQL can be used to extract meaningful information from customer databases and support business decisions related to customer retention and improved customer experience.
