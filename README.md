Cafe Sales: Data Cleaning & Analysis ☕📊
Project Overview

This project focuses on the end-to-end data cleaning and exploratory data analysis (EDA) of a "dirty" cafe sales dataset. The goal was to transform a raw dataset containing over 10,000 transactions—riddled with missing values, structural inconsistencies, and calculation errors—into a reliable source for business intelligence.
The Challenge

The initial dataset (dirty_cafe_sales.csv) was unfit for analysis due to:

    Inconsistent Naming: Column names contained spaces and mixed casing.

    Data Type Mismatches: Numeric columns like quantity and price_per_unit were stored as objects/strings.

    Dirty Values: Entries like "ERROR" and "UNKNOWN" were scattered across categorical and numerical fields.

    Missing Information: Significant gaps in location, payment_method, and price_per_unit.

The Solution (Data Wrangling Workflow)

I implemented a robust cleaning pipeline using Python and Pandas:

    Structural Integrity: Standardized all column headers to snake_case for easier coding and removed duplicate entries.

    Type Conversion: Coerced dates into proper datetime objects and forced numeric columns into floats/integers.

    Advanced Imputation:

        Replaced "ERROR" and "UNKNOWN" with a consistent "Unknown" category for non-numeric fields.

        Used grouped medians to fill missing price_per_unit based on the specific item type.

        Handled missing total_spent by recalculating the product of quantity and price_per_unit.

    Date Completion: Imputed missing transaction dates using the most frequent occurrence (mode) to maintain dataset size.

Key Insights & Visualizations

After cleaning, I used Matplotlib to uncover several business trends:

    Item Popularity: Juice and Coffee are the highest-selling items by transaction count.

    Revenue Leaders: While coffee is high volume, items like Sandwiches contribute significantly to total revenue.

    Customer Behavior: Digital Wallets have emerged as a leading payment method, suggesting a tech-savvy customer base.

    Trend Analysis: Daily revenue peaks were identified, providing a baseline for future seasonal forecasting.

Tech Stack

    Language: Python 3.12

    Libraries: Pandas, Matplotlib

    Tool: Jupyter Notebook
