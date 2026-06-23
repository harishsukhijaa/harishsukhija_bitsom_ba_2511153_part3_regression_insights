# Model Comparison

## Model 1: Simple Regression (Marketing Spend)
* Dependent Variable: monthly_sales
* Independent Variable: marketing_spend
* R-squared: 0.157 (Explains 15.7% of variance)
* Business Usefulness: Weak. While statistically significant, marketing spend alone is a poor predictor of total sales.

## Model 2: Simple Regression (Footfall)
* Dependent Variable: monthly_sales
* Independent Variable: footfall
* R-squared: 0.735 (Explains 73.5% of variance)
* Business Usefulness: Strong. Footfall is a massive driver of revenue.

## Model 3: Multiple Regression (Final Model)
* Dependent Variable: monthly_sales
* Independent Variables: marketing_spend, footfall, inventory_availability_pct, store_type dummies.
* R-squared: 0.815 (Explains 81.5% of variance)
* Significant Variables: Footfall, Inventory, Marketing, Residential (all p < 0.05).
* Non-Significant Variables: Mall dummy (p = 0.254).
* Business Usefulness: Very Strong. This model captures the combined reality of operations. It proves that having inventory on the shelves when footfall is high is the ultimate formula for sales.
* Limitations: It does not capture macroeconomic factors or localized competitor promotions.