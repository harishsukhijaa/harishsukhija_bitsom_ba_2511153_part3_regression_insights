# Model Equations and Interpretations

## Reference Category
For the multiple regression model, 'Airport' was used as the reference category for the 'store_type' dummy variables. All store type coefficients are compared against the baseline of an Airport store.

## Simple Regression 1 (Marketing Spend)
* Equation: predicted_sales = 488200 + 2.05 * marketing_spend
* Explanation: For every $1 increase in marketing spend, monthly sales increase by approximately $2.05.

## Simple Regression 2 (Footfall)
* Equation: predicted_sales = 442600 + 35.64 * footfall
* Explanation: For every 1 additional person visiting the store (footfall), monthly sales increase by roughly $35.64.

## Selected Final Model: Multiple Regression
* Equation: predicted_sales = 163400 + 1.17*(marketing_spend) + 33.60*(footfall) + 2876.51*(inventory_availability) - 22750*(High_Street) - 11350*(Mall) - 37250*(Residential)

## Coefficient Breakdown
* Footfall: Highly significant (p < 0.001). Adding one visitor increases sales by $33.60 when controlling for other factors.
* Inventory Availability: Highly significant. A 1% increase in inventory availability adds $2876 to monthly sales.
* Store Types: Compared to Airport locations, Residential stores make $37,250 less per month on average.