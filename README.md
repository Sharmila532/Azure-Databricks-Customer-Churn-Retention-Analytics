# Azure Databricks Customer Churn & Retention Analytics (SQL, Pandas, Matplotlib & Scikit-Learn)

An end-to-end **Data Analytics & Predictive Retention** project built in **Azure Databricks / Databricks Community Edition** using **Spark SQL**, **Pandas**, **Matplotlib**, and **Scikit-Learn**. Rather than relying on heavy distributed processing for aggregated analytical datasets, this project showcases Databricks as a collaborative SQL + Python analytical workbench—turning raw subscription records into segmented retention outreach lists.

## Business Problem & Key Findings

1. **Contract & Tenure Vulnerability (`01_sql_cohort_and_eda.ipynb`):**
   - Segmented 1,200 subscription accounts by contract type and tenure band using Spark SQL, identifying that **Month-to-Month contracts within their first 6 months** account for the highest concentration of lost Monthly Recurring Revenue (MRR).
2. **Behavioral Early-Warning Signals (`02_churn_modeling_and_visuals.ipynb`):**
   - Visualized churn inflection points with Matplotlib, showing that churn accelerates sharply once an account logs **3 or more support tickets in 90 days** or drops below 2 weekly logins.
3. **Interpretable Churn Risk Scoring (Scikit-Learn):**
   - Built a preprocessing + classification pipeline (`OneHotEncoder`, `StandardScaler`, `LogisticRegression`, and `RandomForestClassifier`) achieving strong ROC-AUC separation and transparent log-odds driver weights.
   - Scored active subscribers into `Low Risk`, `Medium Watch`, and `High Priority Outreach` tiers and persisted the outreach table (`gold_churn_risk_scores`) in Databricks for downstream CRM/BI action.

## Repository Structure

```text
databricks-churn-retention-analytics/
├── 01_sql_cohort_and_eda.ipynb          # Delta table setup, Spark SQL segmentations & Pandas EDA
├── 02_churn_modeling_and_visuals.ipynb  # Matplotlib insights, Scikit-Learn churn model & risk scoring
└── README.md                            # Project overview, methodology & findings

