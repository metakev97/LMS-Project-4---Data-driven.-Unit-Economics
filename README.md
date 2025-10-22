# Data driven. Unit Economics calculation

This notebook performs an analysis of key business metrics including Customer Acquisition Cost (CAC), Average Revenue Per User (ARPU), Cost of Goods Sold (COGS), Gross Margin, Customer Lifetime Value (LTV), and the LTV/CAC ratio.

**The analysis is based on the following data sources:**

The company is called "TechStream Solutions", and the product is a Software as a Service (SaaS) platform named "Streamline Pro". This platform provides comprehensive project management and collaboration tools for businesses of all sizes.

TechStream Solutions has been operating for several years and has gathered significant data on their costs and revenues. They are now looking to analyze their unit economics to understand the profitability of Streamline Pro on a per-customer basis.

-   `customer_lifespan.xlsx`: Contains customer start and churn dates.
-   `daily_marketing_spending.xlsx`: Details daily marketing expenditures by channel.
-   `monthly_expense.xlsx`: Provides monthly operational expenses by category and item.
-   `payroll.xlsx`: Contains monthly payroll data by department and employee.
-   `receipts_history.xlsx`: Includes customer transaction history with receipt amounts and new customer flags.

## Analysis Steps:

1.  **Customer Acquisition Cost (CAC):** Calculates the cost of acquiring a new customer based on sales and marketing expenses and the number of new customers in the last month.
2.  **Average Revenue Per User (ARPU):** Determines the average revenue generated per user in the last month.
3.  **Cost of Goods Sold (COGS):** Calculates the direct costs associated with providing the service, including server costs, software licenses (partially allocated), and the production team's salary for the last month.
4.  **Gross Margin:** Computes the percentage of revenue remaining after deducting COGS.
5.  **Customer Lifetime Value (LTV):** Estimates the total revenue a customer is expected to generate over their relationship with the business, using ARPU, average customer lifespan, and gross margin.
6.  **LTV/CAC Ratio:** Evaluates the profitability of customer acquisition by comparing the lifetime value of a customer to the cost of acquiring them.

## Conclusion:

The notebook concludes with a summary and interpretation of the calculated metrics, providing insights into the business's performance in terms of customer acquisition efficiency, profitability, and long-term customer value.
