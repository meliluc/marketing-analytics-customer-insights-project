
![Marketing Analytics & Customer Intelligence](assets/marketing_cover.webp)


# Marketing Analytics & Customer Intelligence

### Case Study 03 | End-to-End Marketing Analytics

![Python](https://img.shields.io/badge/Python-Analytics-16857D)
![Pandas](https://img.shields.io/badge/Pandas-Data_Processing-126477)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-Machine_Learning-16857D)
![Power BI](https://img.shields.io/badge/Power_BI-Data_Modeling-64748B)

An end-to-end marketing analytics case study combining campaign performance analysis, simulated customer segmentation, predictive modeling and business intelligence data preparation.

Developed to demonstrate how analytical techniques can support marketing strategy, customer intelligence and evidence-based decision-making.

---

## Project Overview

| Metric | Result |
|---|---:|
| Campaign records | 200,000 |
| Advertising channels | 6 |
| Weighted CTR | 9.98% |
| Synthetic customer profiles | 50,000 |
| Customer clusters | 2 |
| Classification models evaluated | 3 |
| BI analytical tables | 9 |

**Analysis period:** January–December 2021

> Educational case study based on synthetic campaign data. Customer identities and inactivity outcomes are simulated.

---

## Business Objectives

- Evaluate campaign performance across advertising channels.
- Validate marketing KPIs and data quality.
- Explore customer segmentation using RFM-inspired features.
- Evaluate machine learning models for simulated inactivity.
- Translate analytical findings into marketing hypotheses.
- Develop a structured dimensional model for business intelligence.

---

## 01. Marketing Performance Analysis

![Channel Performance](visualizations/channel_performance.webp)

Exploratory data analysis focuses on campaign engagement, data quality and reliable KPI calculation.

### Key findings

- 200,000 campaign records retained.
- No missing input values or exact duplicates identified.
- Overall weighted CTR of approximately 9.98%.
- Channel CTR ranges from 9.91% to 10.02%.
- Differences between channels are too small to justify budget reallocation based on CTR alone.

### Monthly Performance

![Monthly Trends](visualizations/monthly_trends.webp)

Monthly analysis provides a descriptive overview of campaign engagement throughout 2021.

Financial metrics are treated cautiously because the original definitions of acquisition cost and reported returns remain unverified.

[Explore the EDA notebook](01_EDA.ipynb)

---

## 02. Customer Segmentation

![Customer Segmentation](visualizations/customer_segmentation.webp)

A reproducible synthetic customer mapping was developed to demonstrate RFM-inspired segmentation and unsupervised machine learning.

### Methodology

- Synthetic customer identification.
- Recency and frequency feature engineering.
- Accumulated acquisition cost as a monetary proxy.
- Log transformation and feature standardization.
- K-Means clustering.
- Elbow method and silhouette evaluation.

### Segmentation Results

| Segment | Customers | Share | Median Recency | Median Frequency |
|---|---:|---:|---:|---:|
| More recent and frequent | 30,500 | 61% | 42 days | 5 |
| Less recent and frequent | 19,500 | 39% | 113 days | 2 |

**Selected model:** K-Means with 2 clusters.

**Silhouette Score:** 0.385, evaluated on a reproducible sample of 2,000 synthetic customers.

### Illustrative Marketing Applications

| Segment | Potential Strategy |
|---|---|
| More recent and frequent | Loyalty, cross-selling and personalized communication |
| Less recent and frequent | Reactivation, remarketing and retention campaigns |

These strategies illustrate potential applications rather than validated commercial recommendations.

[Explore the segmentation notebook](02_RFM.ipynb)

---

## 03. Churn Modeling

![Model Evaluation](visualizations/model_evaluation.webp)

A supervised machine learning experiment designed to evaluate the predictability of simulated customer inactivity.

### Predictive Methodology

- Observation window: January–September 2021.
- Outcome window: October–December 2021.
- Stratified 80/20 customer-level train-test split.
- Temporal feature engineering.
- Baseline comparison.
- Held-out model evaluation.
- Data leakage prevention.

### Model Performance

| Model | Accuracy | Recall | F1 Score | ROC-AUC |
|---|---:|---:|---:|---:|
| Dummy Classifier | 63.84% | 0.00% | 0.000 | 0.500 |
| Logistic Regression | 63.94% | 0.65% | 0.013 | 0.553 |
| Random Forest | 63.89% | 0.37% | 0.007 | 0.549 |

### Key Finding

The models demonstrate limited predictive performance, with ROC-AUC values close to the random baseline.

The low recall highlights why accuracy alone is insufficient for evaluating classification models.

These results reflect the limitations of synthetic customer assignments and do not support operational churn prediction or commercial targeting.

[Explore the machine learning notebook](03_Churn.ipynb)

---

## 04. Business Intelligence & Data Modeling

![BI Data Model](visualizations/bi_data_model.webp)

The analytical outputs are integrated into a dimensional data model designed for future implementation in Power BI.

### Data Architecture

| Dimension Tables | Fact & Evaluation Tables |
|---|---|
| dim_date | fact_marketing |
| dim_campaign | fact_rfm |
| dim_customer | fact_inactivity |
| dim_model | fact_predictions |
| | model_metrics |

### Technical Features

- Primary key validation.
- Referential integrity checks.
- Consistent customer identifiers.
- Campaign-level and customer-level data separation.
- Reconciliation of clicks and impressions.
- CSV exports for BI integration.
- Relationship documentation.
- Suggested DAX measures.

**Power BI status:** Data model prepared in Python. Interactive dashboard implementation is pending.

[Explore the BI preparation notebook](04_BI_Prep.ipynb)

---

## Analytical Workflow

1. Data quality assessment and KPI validation.
2. Exploratory campaign performance analysis.
3. Synthetic customer mapping.
4. RFM-inspired feature engineering.
5. K-Means clustering and segmentation.
6. Temporal feature engineering.
7. Classification model evaluation.
8. Dimensional modeling and BI preparation.

---

## Tools & Technologies

| Area | Technologies |
|---|---|
| Programming | Python |
| Data Processing | Pandas, NumPy |
| Data Visualization | Matplotlib |
| Machine Learning | Scikit-learn |
| Unsupervised Learning | K-Means |
| Supervised Learning | Logistic Regression, Random Forest |
| Model Evaluation | ROC-AUC, Precision, Recall, F1, Average Precision |
| Business Intelligence | Dimensional Modeling, Power BI preparation, DAX |
| Development | Jupyter Notebook, Google Colab |
| Version Control | GitHub |

---

## Repository Structure

    marketing-analytics-customer-insights-project/
    |
    |-- 01_EDA.ipynb
    |-- 02_RFM.ipynb
    |-- 03_Churn.ipynb
    |-- 04_BI_Prep.ipynb
    |-- marketing_clean.csv
    |-- requirements.txt
    |-- README.md
    |
    |-- visualizations/
        |-- channel_performance.webp
        |-- monthly_trends.webp
        |-- customer_segmentation.webp
        |-- model_evaluation.webp
        |-- bi_data_model.webp

---

## Reproducibility

Install the required Python dependencies:

    pip install -r requirements.txt

Run the notebooks in numerical order from the repository root.

The analytical CSV files and BI tables are generated automatically in the `outputs/` directory.

---

## Data Source & Limitations

- The available dataset is a previously processed synthetic marketing dataset.
- Original raw data, source attribution and license verification are pending.
- Customer identifiers and inactivity outcomes are simulated.
- The monetary feature is a cost proxy, not observed customer revenue.
- Financial KPI definitions require independent verification.
- Cluster stability and external validity have not been established.
- Predictive models have not been validated on independent future periods.
- Results are descriptive and educational, not evidence of causal marketing effects.
- Power BI dashboard implementation remains pending.

This academic portfolio project was revised with AI assistance to improve methodology, reproducibility and documentation.


- Original source: [Marketing Campaign Performance Dataset — Kaggle](https://www.kaggle.com/datasets/manishabhatt22/marketing-campaign-performance-dataset), by manishabhatt22.
- Full dataset matching and redistribution permissions remain unverified.

---

## Executive Summary

[Download the Executive Summary (PDF)](reports/marketing_analytics_executive_summary.pdf)

--- 

## Author

**Melina Lucero Antonietti**

Digital Marketing & Analytics Specialist

Marketing Analytics | Business Intelligence | Customer Insights | Digital Strategy

[LinkedIn](https://www.linkedin.com/in/melina-lucero/) · [GitHub](https://github.com/meliluc)
