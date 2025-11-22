# Walmart Sales Dataset Analysis - 2024

## Academic Context
This project was developed as part of the "Data Science Methodology" course (2024).

## Project Information
- **Student Name:** Hamza Omran
- **University ID:** 22011501
- **Section:** Wednesday, 5th Period

## Overview
This project analyzes the Walmart sales dataset containing data from 45 stores. The analysis focuses on exploring sales patterns, identifying outliers, and understanding the relationships between various factors affecting weekly sales.

## Dataset
- **Source:** walmart-sales-dataset-of-45stores.csv
- **Features:** Store, Date, Weekly_Sales, Holiday_Flag, Temperature, Fuel_Price, CPI, Unemployment

## Libraries Used
- pandas
- seaborn
- numpy
- scikit-learn
- matplotlib
- datetime

## Analysis Workflow

### 1. Data Exploration
- Loaded and examined dataset structure
- Converted Date column to datetime format
- Checked data types and basic statistics

### 2. Data Quality Assessment
- **Missing Values:** No null values found in the dataset
- **Duplicates:** No duplicate records identified
- **Data Types:** All columns have appropriate data types

### 3. Outlier Detection and Treatment
- Identified outliers in Weekly_Sales, CPI, and Unemployment using boxplots
- Applied Interquartile Range (IQR) method for outlier detection
- Replaced outliers with median values of respective columns
- Verified removal through updated boxplots

### 4. Statistical Analysis
- Generated descriptive statistics for all numeric variables
- Calculated correlation matrix between quantitative features
- Analyzed distributions using histograms and boxplots

## Key Findings

### Question 2(a): Store with Maximum Sales
- Store 20 has the highest total weekly sales

### Question 2(b): Store with Maximum Sales Variation
- Store 14 shows the highest standard deviation in weekly sales, indicating significant sales fluctuation

### Question 2(c): Holiday Impact Analysis
- Identified holidays with sales exceeding non-holiday mean
- Calculated total sales for major holidays:
  - Super Bowl
  - Labor Day
  - Thanksgiving
  - Christmas
- Some holidays negatively impact sales while others show positive effects

### Question 2(d): Temporal Sales Analysis

**Monthly Insights:**
- Most months show sales above 4x10^8
- Highest sales approach 7x10^8
- General average around 5.5x10^8
- Months 1 and 11 show notable deviations

**Semester Insights:**
- Overall semester sales are relatively balanced across three years
- 2010 and 2011: Second semester sales exceeded first semester
- 2012: First semester sales exceeded second semester

**Yearly Insights:**
- 2011 had the highest annual sales
- 2012 recorded the lowest annual sales

### Question 2(e): Relationship Analysis

**Temperature vs Weekly Sales:**
- Higher temperatures correlate with increased sales
- Most sales occur when temperature is between 40-100 degrees
- Peak sales observed at temperatures between 20-65 degrees

**Fuel Price vs Weekly Sales:**
- Lower sales when fuel prices are between $3.00-$3.50 and $4.00-$4.25
- Highest sales occur when fuel prices are between $3.50-$3.75

**CPI vs Weekly Sales:**
- Highest sales intensity when CPI is between 120-145
- Lower CPI generally leads to higher sales (more affordable prices)
- Lowest sales when CPI is between 180-200

**Unemployment vs Weekly Sales:**
- Lowest sales when unemployment is between 9-11%, especially above 10%
- Highest sales when unemployment is between 8-9%

## Visualizations
The project includes multiple visualization types:
- Boxplots for outlier detection and distribution analysis
- Histograms for frequency distribution
- Scatter plots for relationship analysis
- Bar charts for temporal analysis

## Methodology
1. Data loading and initial exploration
2. Data type conversion and validation
3. Missing value and duplicate checking
4. Outlier detection using IQR method
5. Outlier treatment with median replacement
6. Statistical analysis and correlation study
7. Visual analysis using various plot types
8. Temporal pattern analysis
9. Feature relationship exploration

## Conclusions
The analysis reveals that Walmart sales are influenced by multiple factors including temperature, fuel prices, CPI, unemployment rates, and seasonal patterns. Store performance varies significantly, with certain stores showing higher sales volumes and others displaying greater variability. Holiday impacts on sales are mixed, with some holidays boosting sales while others show negative effects.
