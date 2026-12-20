
# E-Commerce Sales & Customer Analytics

An end-to-end data analytics project built with **Python**, **SQL**, and **Power BI** to clean raw transactional data, run analytical queries, and surface actionable business KPIs.

## Dashboard Preview
![Power BI Dashboard](assets/dashboard_preview.png)
*(Note: A PDF export of the full dashboard is also included in this repository so it can be viewed without opening the `.pbix` file.)*

## Project Overview
- **Goal:** Transform raw transactional data into a structured analytical dataset and an interactive BI dashboard covering revenue, customer behavior, and category performance.
- **Tech Stack:** Python (Pandas), SQL (PostgreSQL / MySQL), Power BI
- **Dataset:** [Dataset Name & Source Link]

## Workflow
1. **Data Cleaning (Python):** Handled missing values, standardized data types and date formats, removed duplicates, and engineered derived columns.
2. **Data Analysis (SQL):** Loaded the cleaned tables into SQL to run aggregations, cohort/retention analysis, top-performing categories, and regional breakdowns.
3. **Visualization (Power BI):** Built an interactive dashboard featuring KPI cards, trend lines, category filters, and regional comparisons.

## Key Insights
- **Revenue & Growth:** [e.g., Top category/region drove X% of total revenue.]
- **Customer Behavior:** [e.g., Repeat buyers accounted for X% of orders.]
- **Custom Twist / Data Catch:** [Add the one custom metric, filter, or cleaning issue you caught beyond the base tutorial.]

## Repository Structure
```text
├── data/                   # Cleaned sample dataset (or link to raw source)
├── notebooks/              # Python data cleaning & EDA script
├── sql/                    # Analytical SQL queries
├── dashboard/              # Power BI (.pbix) file & PDF export
├── assets/                 # Dashboard screenshots for this README
└── README.md
