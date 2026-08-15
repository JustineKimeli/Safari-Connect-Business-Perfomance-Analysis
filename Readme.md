## Safari Connect — DDL Setup, Cleaning & Analysis Guide

Safari Connect is a PostgreSQL data engineering and analytics project that transforms raw booking data into clean, structured, and BI-ready insights.

# Data Cleaning & Preparation

This project focuses on turning raw CSV data into a reliable production dataset.

# Key Tasks
Create the safari_connect schema and staging table.
Import and audit raw booking data.
Identify data-quality issues such as duplicates, invalid dates, inconsistent names, fares, phones, and ratings.
Clean and standardize the data.
Create the production bookings table with appropriate data types.
Create and test the v_clean_trips view containing completed trips and calculated analysis fields.

Outcome: Clean, validated, production-ready booking data for analysis.

# Business Analysis & BI

The cleaned data is used to answer six key business questions:

Route Performance — Which routes generate the most revenue?
Driver Performance — Which drivers perform best?
Revenue Trends — How is revenue changing over time?
Passenger Insights — Who are Safari Connect's passengers?
Cancellations — How much business is lost through cancellations and no-shows?
Operational Patterns — When are the busiest travel periods?
SQL Skills
Aggregations and GROUP BY
CASE WHEN
CTEs
Window functions: RANK, LAG, SUM OVER, NTILE
Date and time analysis
Revenue and percentage calculations
BI Deliverables

# Five analytical views are created for Power BI:

v_route_performance
v_driver_performance
v_monthly_revenue
v_cancellation_analysis
v_passenger_insights

Seven indexes are also added to improve query performance.

# Final Outcome

Safari Connect has a clean production database, reusable analytical views, optimized queries, and business insights ready for Power BI dashboards and decision-making.