# Omni-Channel Customer Churn & CLV Engine

## Project Overview
Built an end-to-end analytics suite to predict customer churn and Lifetime Value (CLV) for a Brazilian E-commerce dataset (Olist).

## Business Impact
- **Identified $XX,XXX in Revenue at Risk** through predictive churn modeling.
- **Recovery Strategy:** Developed a prioritized "High Risk" list for marketing intervention, potentially saving 15% of at-risk revenue.

## Technical Stack
- **Data Engineering:** Used Polars for high-speed feature engineering and joining 100k+ rows of relational data.
- **Machine Learning:** Implemented XGBoost Classifier for churn and XGBoost Regressor for CLV prediction.
- **BI & Visualization:** Created an executive-facing Power BI dashboard for regional and segment-based analysis.

## Model Performance
- **Churn Model:** Balanced class weights to handle imbalanced data, achieving high Precision/Recall on churners.
- **Feature Importance:** Identified Recency and Review Score as the primary drivers of customer attrition.

## Dashboard

### Interactive Power BI Dashboard
- **File:** [LTV-Pulse Real-Time Revenue Retention & Customer Analytics.pbix](dashboard/LTV-Pulse%20Real-Time%20Revenue%20Retention%20&%20Customer%20Analytics.pbix)
- Open in Power BI Desktop to explore real-time metrics, customer segmentation, and predictive insights.

### Dashboard Screenshot
![Dashboard Preview](dashboard/Screenshot%202026-04-28%20111831.png)
