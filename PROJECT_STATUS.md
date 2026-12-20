# Project Status and CV Guidance

## Current flagship portfolio direction

Primary target: **Data Analyst / BI Analyst**. Secondary direction: **Data Science**.

The three replacement flagship projects are being built under the public portfolio repository [health-awareness-app](https://github.com/Himanshusharma000/health-awareness-app):

1. [E-commerce Business Intelligence & Revenue Analytics](https://github.com/HimanshuSharma000/health-awareness-app/tree/main/ecommerce-bi) — UCI Online Retail II real historical transactions; Python, Pandas, SQLite/SQL, Streamlit and Plotly.
2. [Customer Churn Prediction & Retention Intelligence](https://github.com/HimanshuSharma000/health-awareness-app/tree/main/churn-retention-intelligence) — IBM's published fictional Telco sample; preprocessing, model comparison, class imbalance, threshold selection, precision/recall/F1/ROC-AUC/PR-AUC, permutation importance, optional SHAP, SQLite/SQL and Streamlit.
3. [Demand Forecasting & Inventory Optimization](https://github.com/HimanshuSharma000/health-awareness-app/tree/main/demand-inventory-forecasting) — M5 Walmart retail forecasting data; chronological validation, baseline comparison, gradient boosting, 28-day forecasts and reorder planning.

## Dataset transparency

- E-commerce uses UCI Online Retail II (CC BY 4.0); raw workbook is downloaded locally.
- Churn uses IBM's public sample for a fictional telecom provider; it is not real current customer data.
- Forecasting uses M5 competition data subject to Kaggle competition rules; accept the rules and configure Kaggle API access before downloading.
- No raw dataset files are committed. Run each downloader and pipeline locally to generate outputs.
- No metrics or business impact are claimed here before a fresh run of the new pipelines.
- The forecasting dashboard's current stock, supplier lead time and service level are user-entered assumptions because the M5 files do not provide inventory on-hand or supplier lead times.

## Current implementation status

The three project folders contain documented source, data acquisition scripts, pipeline/app code and SQL examples. They have been committed to the public portfolio repository. They have **not yet been executed end-to-end against downloaded source datasets in this environment**, so treat the new pipelines as implementation-ready but not yet runtime-verified. Do not put numerical model results or a "deployed" claim on the CV until you run them and inspect the outputs.

## Existing projects retained separately

- [LIBTrack](https://github.com/Himanshusharma000/Library-management-system): Python + SQLite CLI; previous audit found six passing unit tests and a passing GitHub Actions run.
- [Health Awareness App](https://github.com/Himanshusharma000/health-awareness-app/tree/main/health-awareness-app): React + Express/MongoDB educational app; frontend lint/build and backend checks previously passed, but live MongoDB integration and Docker runtime were unverified.
- [Smart Task Manager](https://github.com/Himanshusharma000/todo-app): browser-only localStorage app.
- [Pediatric Hospital Management UI](https://github.com/Himanshusharma000/hospital-management-system): frontend prototype only.
- Earlier Sales Analytics and Customer Churn modules remain in the repository as historical demonstration projects using synthetic data. They are not the new flagship projects.
- Student Attendance Analyser remains separate: [repository](https://github.com/Himanshusharma000/student-attendace-analyser-).

## CV wording rule

Only list the three new projects after running them successfully, verifying the outputs and capturing genuine screenshots. Quote metrics only from the generated result files. Never claim profit analysis from Online Retail II (cost data is absent), actual Walmart inventory optimisation (inventory/lead-time data is absent), real telecom customer records, production deployment or measured business impact.
