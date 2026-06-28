# Model Equations
## Simple Regression - Marketing Spend
monthly_sales = 560777.35 + 2.129575 * marketing_spend
## Simple Regression - Footfall
monthly_sales = 446410.58 + 35.68 * footfall
## Multiple Regression
monthly_sales = 131460.31 + (1.185914)*marketing_spend + (33.870421)*footfall + (2818.206779)*inventory_availability_pct + (10547.379633)*region_North + (21940.488281)*region_South + (17491.371573)*region_West
* region_East is reference category; region_North/region_South/region_West are 1 if that region, else 0
* Final model: multiple regression with the above variables