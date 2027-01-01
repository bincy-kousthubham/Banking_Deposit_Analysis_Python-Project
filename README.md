# Analysis of Banking Deposits Across Districts and Population Groups in India (2023–2026)

Python-based analysis of RBI banking deposit data (2023–2026), exploring deposit trends, regional variations and population group-wise distribution using Pandas, Matplotlib and Seaborn.

## Project Overview

This project focuses on analysing banking deposits across different states, districts, regions, and population groups in India using data published by the **Reserve Bank of India (RBI)**.

The analysis explores the distribution of banking offices, deposit accounts, and deposit amounts across Rural, Semi-Urban, Urban, and Metropolitan areas during the period 2023–2026.

Python is used for data cleaning, preprocessing, exploratory data analysis (EDA), statistical analysis, and data visualisation to identify meaningful patterns and trends in the Indian banking sector.

## Project Objectives

- Analyse the distribution of banking offices, deposit accounts, and deposit amounts across India.
- Understand year-wise deposit trends from 2023 to 2026.
- Compare banking activities across different states, districts, and regions.
- Examine deposit distribution across different population groups.
- Identify patterns and relationships between banking offices, accounts, and deposit amounts.
- Derive meaningful insights from the analysis.

## Dataset Description

| Description | Details |
|---|---|
| Data Source | Reserve Bank of India (RBI) |
| Dataset | Population Group-wise Deposits – Scheduled Commercial Banks |
| Original Records | 7,484 |
| Records After Cleaning | 7,378 |
| Time Period | 2023–2026 |
| Geographical Coverage | Indian States and Union Territories |
| File Format | CSV |
| Deposit Unit | ₹ Crores |
| Account Unit | Thousands |

### Key Variables

- Year
- State Name
- District Name
- Banking Region
- Population Group
- Number of Offices
- Number of Accounts
- Deposit Amount

## Tools and Technologies Used

- **Python** – Programming language
- **Pandas** – Data loading, cleaning, manipulation, and aggregation
- **Matplotlib** – Data visualisation
- **Seaborn** – Statistical visualisation
- **Jupyter Notebook** – Development and analysis environment

## Project Workflow

### 1. Data Loading and Initial Overview
- Imported the dataset using Pandas.
- Examined dataset dimensions, data types, and statistical summaries.
- Identified missing values and understood the dataset structure.

### 2. Data Cleaning and Preprocessing
- Identified and handled 106 incomplete records.
- Checked and removed missing records where banking information was unavailable.
- Checked for duplicate records.
- Reviewed text formatting and corrected data types where required.
- Checked potential outliers using the Interquartile Range (IQR) method.

### 3. Exploratory Data Analysis (EDA)

Performed univariate, bivariate, and multivariate analysis using 11 visualisations.

The analysis includes:
- Distribution of banking variables.
- Comparison of deposits across population groups.
- State-wise and region-wise banking distribution.
- Year-wise deposit trends.
- Correlation analysis between banking variables.

Each visualisation is followed by an explanation and key insights.

### 4. GroupBy and Pivot Table Analysis

Performed data aggregation and comparison using Pandas GroupBy and Pivot Tables to analyse:

- Total deposits by population group.
- Year-wise banking offices by state.
- Year-wise deposits by population group.

## Key Findings and Insights

- Metropolitan areas recorded the highest total deposits, followed by Urban, Semi-Urban, and Rural areas.
- Total deposits increased by approximately **39.25% from 2023 to 2026**.
- Uttar Pradesh recorded the highest number of banking offices among the states and union territories analysed.
- The Southern Region accounted for the highest share of banking offices at 27.9%.
- Rural and Semi-Urban areas accounted for a larger proportion of banking records, while Metropolitan areas contributed the highest share of deposits.
- Correlation analysis revealed positive relationships between banking offices, deposit accounts, and deposit amounts.

## Conclusion

The project provides an overview of banking infrastructure and deposit distribution across different geographical regions and population groups in India.

The analysis highlights differences in banking activities across states and population groups, along with an overall increase in deposit amounts during 2023–2026.

These findings help in understanding regional banking patterns and identifying areas for further analysis.

## Recommendations

- Explore state-wise and district-wise deposit growth in greater detail.
- Examine regional differences in banking infrastructure.
- Analyse the relationship between banking accessibility and deposit distribution.
