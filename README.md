## Walmart Sales Analysis (2024)
An exploratory data analysis project examining weekly sales patterns across 45 Walmart stores to understand the impact of economic indicators, seasonal trends, and external factors on retail performance.

**Context:** Data Science Methodology course project (2024)

---

## Overview

This project analyzes historical Walmart sales data to investigate how internal store behavior and external economic conditions influence weekly sales performance.

The analysis focuses on identifying high-performing stores, detecting sales variability, evaluating holiday effects, and examining relationships between weekly sales and macroeconomic indicators such as temperature, fuel prices, CPI, and unemployment rates.

The goal is to derive interpretable insights from structured retail data using statistical analysis and visualization rather than predictive modeling.

---

## Dataset

The dataset contains weekly sales records for **45 Walmart stores** and includes:

- Store identifier  
- Date  
- Weekly sales  
- Holiday indicator  
- Temperature  
- Fuel price  
- Consumer Price Index (CPI)  
- Unemployment rate  

All records were validated to ensure completeness and consistency prior to analysis.

---

## Methodology

The analysis followed a structured exploratory workflow:

- Initial data inspection and type validation  
- Date conversion and temporal feature handling  
- Missing value and duplicate verification  
- Outlier detection using the **Interquartile Range (IQR)** method  
- Median-based outlier replacement to preserve distribution stability  
- Descriptive statistical analysis  
- Correlation and relationship exploration  
- Temporal aggregation by month, semester, and year  

Visual analysis was used extensively to support statistical findings.

---

## Technical Highlights

Outliers were detected in key numerical variables including weekly sales, CPI, and unemployment.  
Rather than removing records, outliers were replaced with median values to maintain dataset size while reducing skew.

Correlation analysis was used to identify linear relationships between sales and economic indicators, supported by scatter plots and distribution visualizations.

Temporal analysis was performed to compare monthly, semester-based, and yearly sales trends across multiple years.

---

## Key Findings

Store-level analysis shows that sales performance varies significantly across locations.  
One store exhibits the highest overall sales volume, while another demonstrates the greatest variability, indicating unstable demand patterns.

Holiday impact on sales is mixed. Certain holidays correspond with increased sales compared to non-holiday averages, while others show neutral or negative effects, suggesting that not all holidays drive consumer spending equally.

Temporal analysis reveals relatively stable sales across semesters, with noticeable shifts between years. One year shows peak performance, while another records comparatively lower total sales.

---

## Economic Factor Relationships

Sales demonstrate sensitivity to multiple external variables:

- Higher sales volumes are observed within moderate temperature ranges  
- Fuel price fluctuations show non-linear effects on weekly sales  
- CPI exhibits an inverse relationship with sales at higher values  
- Elevated unemployment rates correspond with reduced sales activity  

These relationships highlight the interaction between consumer purchasing power, economic pressure, and retail demand.

---

## Visual Analysis

The project includes:

- Boxplots for outlier detection and distribution analysis  
- Histograms for numeric feature distributions  
- Scatter plots for feature-to-sales relationships  
- Bar charts for temporal aggregation and comparison  

All visualizations are designed to support interpretability and trend identification.

---

## Tech Stack

Python, pandas, NumPy, matplotlib, seaborn, scikit-learn, datetime

---

## How to Run

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
