# Clustering Countries for HELP International – Unsupervised Learning Analysis

## Overview

This project uses unsupervised machine learning to cluster countries based on socio-economic and health indicators, helping HELP International — a humanitarian NGO — strategically allocate $10 million in aid to the countries most in need.

**Dataset:** [Unsupervised Learning on Country Data – Kaggle](https://www.kaggle.com/datasets/rohan0301/unsupervised-learning-on-country-data/data)

---

## Problem Statement

The CEO of HELP International must decide which countries to prioritize for aid. This analysis clusters countries by their development status to provide data-driven recommendations for resource allocation.

---

## Dataset

The dataset (`Country-data.csv`) contains 167 countries with the following features:

| Variable | Description |
|---|---|
| `child_mort` | Deaths of children under 5 per 1,000 live births |
| `exports` | Exports of goods and services as % of GDP per capita |
| `health` | Total health spending as % of GDP per capita |
| `imports` | Imports of goods and services as % of GDP per capita |
| `income` | Net income per person |
| `inflation` | Annual growth rate of total GDP |
| `life_expec` | Average life expectancy at birth |
| `total_fer` | Average number of children born per woman |
| `gdpp` | GDP per capita |

---

## Dependencies

The following R packages are required:

`dplyr`, `ggplot2`, `ggpubr`, `ggthemes`, `corrplot`, `cluster`, `rpart`, `purrr`

---

## Analysis Structure

### 1. Exploratory Data Analysis
Histograms and boxplots are used to examine the distribution of each variable. Most variables are right-skewed (e.g. income, GDP per capita, child mortality), while life expectancy is left-skewed. A correlation matrix reveals strong relationships between key variables — notably a strong positive correlation between income and GDP per capita, and a strong negative correlation between life expectancy and child mortality.

### 2. Data Preprocessing
All features are standardized using z-score scaling to ensure comparability across variables with different units and ranges.

### 3. K-Means Clustering
The elbow method is used to determine the optimal number of clusters, identifying **k = 3** as the ideal value. Countries are then assigned to one of three clusters reflecting their overall development status.

### 4. Hierarchical Clustering
Hierarchical clustering with Ward's D2 linkage is applied as a complementary method. Dendrograms using complete, single, and average linkage are compared. The average linkage method provides the most balanced interpretation. The dendrogram highlights countries such as Nigeria and Haiti as among those most in need of aid.

---

## Cluster Summary

| Cluster | Development Status | Key Characteristics |
|---|---|---|
| Cluster 1 | Most Developed | High income and GDP, long life expectancy, low child mortality |
| Cluster 2 | Developing / Mid-Developed | Moderate indicators across health and income, room for improvement |
| Cluster 3 | Least Developed | Low income, high child mortality, low life expectancy, high fertility |

Cluster 3 contains approximately 47 countries, predominantly in Sub-Saharan Africa and parts of Asia, and represents the most urgent priority for aid.

---

## Recommendations

1. **Prioritise Cluster 3 countries** for the majority of funding, as they face the most critical socio-economic challenges including extreme poverty, poor healthcare access, and high child mortality.

2. **Provide moderate support to Cluster 2 countries** to strengthen healthcare and education systems and prevent regression into deeper underdevelopment.

3. **Engage Cluster 1 countries as partners** for knowledge sharing, technical expertise, and training programmes rather than direct financial aid.

---

## How to Run

1. Place `Country-data.csv` in the same directory as the `.Rmd` file.
2. Open the file in RStudio and install any missing packages.
3. Knit to PDF or HTML, or run chunks individually.