# Telecom Customer Churn Analysis

A data engineering project in Databricks that finds which telecom customers are most likely to leave.

## Data
IBM's public Telco Customer Churn sample dataset: 7,043 fictional customers.

## Tools
Databricks Free Edition, PySpark, Spark SQL

## What I built (Bronze, Silver, Gold)
- **Bronze:** the original data loaded as a table
- **Silver:** cleaned data, with duplicate rows removed, `TotalCharges` converted to a number and blanks set to 0
- **Gold:** summary tables showing churn by contract type and by monthly bill

## Findings
| Contract | Churn rate |
|---|---|
| Month-to-month | 42.7% |
| One year | 11.3% |
| Two year | 2.8% |

| Monthly bill | Churn rate |
|---|---|
| Under 35 | 10.9% |
| 35 to under 70 | 23.6% |
| 70 or more | 35.5% |

Customers on month-to-month contracts and with higher bills left most often.
These results show a link, not proof of what causes customers to leave.

## Files
- `Telecom_Churn_Project.ipynb`: the Databricks notebook with all the code
