# Pyspark_ChurnRate_Analysis
# Customer Churn & Revenue Risk Analysis

## Overview

This project analyzes customer churn using a telecom-style dataset and transforms raw customer, billing, and service data into business-ready retention insights. The goal was not only to measure churn, but also to identify high-risk customer groups, estimate revenue at risk, and prioritize retention efforts more effectively.

The solution was built in **Databricks using PySpark** and structured using a **Medallion Architecture** approach:

* **Bronze Layer**: raw ingested data
* **Silver Layer**: cleaned, standardized, and feature-engineered data
* **Gold Layer**: business-ready KPI and summary tables

The final Gold-layer outputs were connected to **Power BI** for dashboard creation and business storytelling.

## Problem Statement

Customer churn is a major challenge in subscription-based businesses because losing existing customers reduces recurring revenue and increases acquisition costs. Although companies often collect customer, service, and billing data, raw data alone does not explain why customers leave or where churn has the highest financial impact.

This project addresses that gap by building a structured churn analytics pipeline that helps answer:

* Which customer groups are churning the most?
* Which contract types, tenure bands, and payment methods are associated with churn?
* Where is revenue at risk?
* Which high-value customers should be prioritized for retention?

## Hypothesis

Customers are more likely to churn based on patterns in their contract type, tenure, payment method, and billing behavior. If these patterns are analyzed properly, the business can identify high-risk and high-value customers earlier and take more focused retention actions.

## Objectives

* Measure overall customer churn and revenue risk
* Analyze churn by contract type, tenure group, and payment method
* Create business-ready KPI tables for reporting
* Identify high-value at-risk customers
* Demonstrate how data engineering and data analysis can be combined in a practical business use case

## Architecture

### Bronze Layer

* Raw dataset ingested into Databricks
* Original structure preserved for traceability

### Silver Layer

* Column standardization
* Data type corrections
* Feature engineering
* Deduplication and business-friendly transformations

### Gold Layer

* Churn KPI summary
* Churn by contract
* Churn by tenure group
* Churn by payment method
* Revenue at risk by contract
* High-value at-risk customer table

## Approach

1. Ingested the source dataset into Databricks.
2. Built a Bronze layer to preserve the raw data.
3. Created a Silver layer using PySpark for cleaning, transformation, and feature engineering.
4. Created a Gold layer with business-ready aggregated tables.
5. Connected the Gold tables to Power BI for dashboarding.

## Key Transformations

Examples of fields created during the analysis:

* `is_churned`
* `tenure_group`
* `monthly_charge_band`
* `value_segment`
* service-related binary flags
* `monthly_revenue_at_risk`

## Key PySpark Functions Used

* `spark.table()`
* `spark.sql()`
* `withColumn()`
* `withColumnRenamed()`
* `dropDuplicates()`
* `groupBy()`
* `agg()`
* `sum()`
* `avg()`
* `countDistinct()`
* `when()` / `otherwise()`
* `filter()`
* `orderBy()`
* `cast()` / `try_cast()`
* `saveAsTable()`

## Business Value

This solution helps convert raw churn data into decision-ready insights. Instead of relying on assumptions, the business can:

* quantify churn clearly
* identify the most vulnerable customer segments
* estimate monthly revenue at risk
* prioritize retention efforts for high-value customers

## Dashboard Outputs

The Power BI dashboard includes:

* overall churn KPI cards
* churn rate by contract
* churn rate by tenure group
* churn rate by payment method
* revenue at risk by contract
* high-value at-risk customer detail table

## Tools & Technologies

* Databricks
* PySpark
* Spark SQL
* Power BI

## Skills Demonstrated

* Data cleaning and transformation
* Feature engineering
* Business KPI creation
* Medallion Architecture
* Customer churn analysis
* Revenue risk analysis
* Dashboard storytelling

## Repository Structure

* `bronze/` - raw ingestion logic
* `silver/` - cleaning and transformation logic
* `gold/` - KPI and business summary logic
* `dashboard/` - Power BI assets or screenshots
* `README.md` - project overview

## Outcome

This project demonstrates how structured data engineering and business analysis can be combined to solve a real-world retention problem. It goes beyond basic churn reporting by connecting churn behavior with customer value and revenue risk, making the analysis more practical and decision-oriented.
