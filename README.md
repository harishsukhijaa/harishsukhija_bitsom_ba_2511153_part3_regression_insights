# Regression-Based Business Insights

## Business Problem Summary
The leadership team needs to understand the primary drivers of monthly sales performance across various store locations. The goal of this regression analysis is to identify which operational and marketing factors are most strongly associated with higher sales, allowing leadership to allocate resources effectively.

## Dataset Description
The dataset contains monthly performance logs for retail stores, including financial metrics, operational headcount, marketing spend, and store categorizations. 

## Variables Investigated
* Dependent Variable: monthly_sales
* Independent Variables: marketing_spend, footfall, inventory_availability_pct
* Categorical Variable: store_type

## Regression Approach
Two simple linear regression models were run to test individual variables (Marketing Spend and Footfall) against sales. Finally, a Multiple Linear Regression model was built combining continuous variables and dummy variables to find the combined effect.

## Dummy Variable Approach
The 'store_type' categorical variable was converted into dummy variables. 'Airport' was left out as the reference category to avoid perfect multicollinearity. The remaining categories (High Street, Mall, Residential) were included as binary 0 or 1 predictors.

## Final Model Selected
The Multiple Regression model was selected because it explains 81.5% of the variance in monthly sales, compared to just 73.5% for footfall alone and 15.7% for marketing spend alone. 

## Business Recommendation
Leadership should prioritize increasing Footfall and Inventory Availability. While Marketing Spend has a positive relationship with sales, Footfall is by far the strongest driver.