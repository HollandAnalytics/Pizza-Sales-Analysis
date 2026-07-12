# Pizza-Sales-Analysis
End-to-end exploratory data analysis of pizza sales using Python, Pandas, Matplotlib, and Seaborn to uncover sales trends, customer purchasing patterns, and product performance.

# 🍕 Pizza Sales Analysis with Python

# Overview

This project explores the sales performance of a pizza restaurant using Python. The analysis focuses on transforming raw transactional data into actionable business insights through data cleaning, feature engineering, exploratory data analysis (EDA), and visualization.

Four related datasets were combined into a single analytical dataset to evaluate sales performance, customer purchasing patterns, and product performance. The project demonstrates the use of Python for solving practical business problems and communicating findings through clear visualizations.

# Project Objectives

The analysis was conducted to answer the following business questions:

What is the total revenue/sales?

Find the total quantity sold.

Find the total orders.

How many pizza types do they sell?

Find the average price of the pizzas.

What are the peak hours of sales?

Find the total sales made on each day of the week. Which day of the week is when sales are made the most?

Find the top 5 bestselling pizzas.

Find the sales made in each month. Any trend noticeable?

Are there pizza types that are not doing well on the menu?

# Dataset Description
The project uses four relational datasets:

- [orders.csv](data/orders.csv)
  
- [order_details.csv](data/order_details.csv)
  
- [pizzas.csv](data/pizzas.csv)
  
- [pizza_types.csv](data/pizza_types.csv)

These datasets were merged into a single DataFrame using common keys to support the analysis.

# Data Preparation

The dataset was prepared using the following preprocessing steps:

Merged all four datasets using pandas.merge()

Converted the created_at column to DateTime format

Created additional analytical features including:
Revenue

Hour of Order

Day of Week

Month

Verified data types

Checked for missing values

Prepared the dataset for visualization and analysis

# Tools and Libraries used for the Analysis
- Python
  
- Jupyter Notebook
  
- Pandas
  
- NumPy
  
- Matplotlib
  
- Seaborn

# Analysis Performed
Sales Performance

Total Revenue

Total Orders

Total Quantity Sold

Average Pizza Price

Time-Based Analysis

Revenue by Hour

Revenue by Day of the Week

Revenue by Month

Product Performance

Top 5 Best-Selling Pizza

Lowest Performing Pizza Types

Number of Pizza Types Offered

# Analysis Visualizations

To communicate findings effectively, the project includes several visualizations created with Matplotlib and Seaborn, including:

- Bar charts
  
- Line charts
  
- Time-series trend analysis
  
- Product performance comparisons
  
# Key Findings From the analysis Performed

Key Findings & Business Impact

## 1. Weekly Sales Performance

Monday generated the highest revenue among all weekdays, contributing $144175.50 in sales.

This suggests that customer demand is strongest at the beginning of the week and may justify increased staffing, inventory allocation, or promotional efforts on Mondays.

## 2. Monthly Sales Trend

Revenue showed a steady upward trend from January to a peak in September.

Sales declined significantly during the final quarter (October–December), indicating possible seasonality, reduced customer demand, or changing purchasing patterns.

Understanding this trend can help management plan marketing campaigns and inventory more effectively during slower periods.

## 3. Peak Operating Hours

The restaurant experienced its highest sales volume during the 11:00 AM – 2:00 PM period.

This indicates that lunch hours are the most critical revenue-generating period for the business.

Staffing and operational resources should be optimized during these hours to maximize customer service and revenue generation.

## 4. Product Performance

The Top 5 best-selling pizzas which are The Classic Deluxe Pizza, The Barbecue Chicken Pizza, The Hawaiian Pizza, The Pepperoni Pizza,The Thai Chicken Pizza, accounted for a substantial portion of total sales, demonstrating that customer demand is concentrated around a few high-performing menu items.

These products represent the restaurant's strongest revenue drivers and should remain a focus of promotional and operational strategies.

## 5. Underperforming Menu Items

Several pizza varieties consistently recorded the lowest sales volumes throughout the analysis period.

These products may require menu redesign, targeted promotions, recipe improvements, or potential removal from the menu to improve overall profitability and operational efficiency.

# Executive Summary

Total Revenue: $817860.05

Total Orders: 21350

Total Pizzas Sold: 49574

Number of Pizza Types: 32

Highest Revenue Day: Monday

Peak Sales Hour: 11am-2pm

Best-Selling Pizza:  The Classic Deluxe Pizza, The Barbecue Chicken Pizza, The Hawaiian Pizza, The Pepperoni Pizza,The Thai Chicken Pizza

Highest Revenue Month: September

Lowest Performing Pizza: The Brie Carre Pizza, The Mediterranean Pizza, The Calabrese Pizza, The Spinach Supreme Pizza, The Soppressata Pizza 

# This project highlights practical experience in:

Data Cleaning

Data Wrangling

Exploratory Data Analysis (EDA)

Feature Engineering

Business Analytics

Data Visualization

Business Insight Generation

Python Programming
