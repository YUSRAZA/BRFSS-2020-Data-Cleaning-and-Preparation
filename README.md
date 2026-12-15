# BRFSS 2020 | Healthcare Data Cleaning and Preparation

## Project Overview

This project focuses on cleaning and preparing public health
survey data from the CDC Behavioral Risk Factor Surveillance
System (BRFSS) 2020 dataset.

The objective is to prepare high-quality data for examining
the relationship between physical activity and depressive
disorder history.

## Academic Information

- Author: Yusra Zaid Aldhari
- University: National University
- Degree: Bachelor of Science in Data Science
- Course: ANA 330 – Data Preparation and Management

## Dataset Summary

| Description | Records |
|---|---:|
| Original Records | 401,958 |
| Complete-Case Records | 397,488 |
| Excluded Records | 4,470 |
| Exclusion Rate | 1.11% |
| Data Retention Rate | 98.89% |

## Research Objective

Investigate the association between exercise within the
past 30 days and a history of diagnosed depressive disorder,
while accounting for demographic factors.

## Variables Selected

| Variable | Description | Role |
|---|---|---|
| ADDEPEV3 | Depression History | Outcome |
| EXERANY2 | Physical Activity | Predictor |
| SEXVAR | Sex | Control |
| _AGE80 | Age | Control |
| EDUCA | Education Level | Control |
| MENTHLTH | Poor Mental Health Days | Descriptive |

## Data Cleaning Methodology

- Identified and handled missing values.
- Recoded binary and categorical variables.
- Validated acceptable numerical ranges.
- Preserved original variables for reproducibility.
- Applied complete-case selection criteria.
- Documented data transformations.
- Assessed data quality and completeness.

## Technical Skills Demonstrated

- Data Cleaning
- Data Preprocessing
- Healthcare Data Analytics
- Missing Value Management
- Data Transformation
- Feature Preparation
- Data Quality Assessment
- Statistical Data Preparation
- Data Documentation
- Reproducibility

## Key Results

- Processed 401,958 public health survey records.
- Retained 98.89% of records for the main analysis.
- Prepared six healthcare and demographic variables.
- Preserved original data for verification.
- Established a documented data preparation workflow.

## Project Files

- [Data Cleaning Documentation](BRFSS2020_cleaning_documentation.txt)

## Limitations

This project focuses on data preparation. Further statistical
analysis is required to evaluate associations between variables
and assess model assumptions. No causal conclusions are drawn.

## Data Source

Centers for Disease Control and Prevention (CDC)

[BRFSS 2020 Dataset](https://www.cdc.gov/brfss/annual_data/annual_2020.html)

## About Me

I am a Data Science student at National University with an
interest in healthcare analytics, predictive modeling,
database management, and data-driven decision-making.

I am actively seeking opportunities in data analytics,
data science, and healthcare technology.
