# Part 3: Regression-Based Business Insights & Model Interpretation

## Business Problem Summary

The leadership team of a retail chain wants to understand which factors are most strongly associated with monthly sales performance across stores.

The objective of this analysis is to identify the business drivers of sales and provide recommendations regarding marketing investment, inventory planning, discount strategy, staffing decisions, and store prioritization.

Regression analysis was used to identify relationships between business variables and monthly sales.

---

## Dataset Description

The dataset contains monthly business performance information for retail stores.

The dataset includes variables related to:

- Monthly sales
- Marketing spend
- Customer footfall
- Discount percentage
- Inventory availability
- Customer ratings
- Region
- Store type
- Staffing information

Dataset file used:

business_regression_data.xlsx

---

## Dependent Variable

The dependent variable selected for regression analysis was:

- monthly_sales

This variable represents the business outcome that leadership wants to understand and improve.

---

## Independent Variables

The following independent variables were considered:

### Numerical Variables
- marketing_spend
- footfall
- avg_discount_pct
- inventory_availability_pct
- customer_rating
- staff_count

### Categorical Variables
- region
- store_type

---

## Regression Approach

The analysis included:

1. Data review and preparation.
2. Creation of dummy variables for categorical features.
3. Simple linear regression models.
4. Multiple linear regression model.
5. Prediction generation.
6. Residual analysis.
7. Model comparison.

---

## Dummy Variable Approach

Dummy variables were created for categorical variables including:

- region
- store_type

Reference categories were selected to avoid multicollinearity.

### Reference Categories
- Region Reference Category: West
- Store Type Reference Category: Online

The reference categories are represented by zero values in all dummy variable columns.

---

## Simple Regression Models

Two simple regression models were created.

### Model 1
Dependent Variable:
- monthly_sales

Independent Variable:
- marketing_spend

Purpose:
- Evaluate the relationship between marketing investment and sales performance.

### Model 2
Dependent Variable:
- monthly_sales

Independent Variable:
- footfall

Purpose:
- Evaluate the relationship between customer traffic and sales performance.

---

## Multiple Regression Model

The final multiple regression model included:

Dependent Variable:
- monthly_sales

Independent Variables:
- marketing_spend
- footfall
- inventory_availability_pct
- customer_rating
- region dummy variables
- store type dummy variables

The objective was to understand the combined impact of multiple business factors on sales performance.

---

## Model Comparison Summary

The simple regression models explained only part of the variation in sales.

The multiple regression model provided higher explanatory power and better business insights because it considered several business drivers simultaneously.

The final model was selected based on:

- Higher R-squared value
- Better business interpretability
- Inclusion of operational and customer-related variables

---

## Final Model Selected

The multiple regression model was selected as the preferred model because it provided the strongest explanation of monthly sales performance.

The model identified several important business drivers including:

- Marketing spend
- Customer footfall
- Inventory availability
- Customer ratings

---

## Business Recommendation

The analysis suggests that leadership should focus on:

- Increasing effective marketing investment.
- Improving inventory availability.
- Increasing customer footfall.
- Improving customer satisfaction and ratings.

Leadership should avoid making decisions based solely on discounting strategies without supporting evidence from other business variables.

---

## Assumptions

The analysis assumes:

- Linear relationships between variables.
- Accurate and complete business data.
- Stable business conditions during the observation period.
- No major external disruptions affecting sales.

---

## Limitations

Several limitations should be considered:

- Regression identifies association rather than causation.
- External factors such as competition and local market conditions were not included.
- Seasonal effects may not be fully captured.
- Customer behavior changes over time.

---

## Screenshots Included

The repository includes the following screenshots:

- simple_regression_output.png
- multiple_regression_output.png
- residuals_preview.png
- model_comparison_preview.png

---

## Repository Structure

part3_regression_insights/

├── data/
│   └── business_regression_data.xlsx

├── analysis/
│   ├── regression_workbook.xlsx
│   ├── model_comparison.md
│   └── residual_analysis.md

├── outputs/
│   ├── regression_summary.xlsx
│   ├── final_recommendation.md
│   └── model_equations.md

├── screenshots/
│   ├── simple_regression_output.png
│   ├── multiple_regression_output.png
│   ├── residuals_preview.png
│   └── model_comparison_preview.png

└── README.md