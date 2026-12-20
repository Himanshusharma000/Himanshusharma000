# Project Status and CV Guidance

## Flagship portfolio

Primary target: **Data Analyst / BI Analyst**. Secondary direction: **Data Science**.

The three flagship projects have separate public repositories:

1. [E-commerce Business Intelligence & Revenue Analytics](https://github.com/Himanshusharma000/ecommerce-business-intelligence) — UCI Online Retail II historical transactions; Python, Pandas, SQLite/SQL, Streamlit, Plotly and Power BI guidance.
2. [Customer Churn Prediction & Retention Intelligence](https://github.com/Himanshusharma000/customer-churn-retention-intelligence) — IBM's published fictional Telco sample; leakage-aware preprocessing, model comparison, validation-based threshold selection, classification metrics, permutation importance and Streamlit.
3. [Retail Demand Forecasting & Inventory Planning](https://github.com/Himanshusharma000/retail-demand-forecasting) — M5 Walmart competition data; chronological evaluation, baseline comparison, gradient boosting, forecasting metrics and reorder planning with user-entered inventory assumptions.

The [GitHub profile README](https://github.com/Himanshusharma000) links to all three standalone repositories.

## Implementation and verification status

- **E-commerce:** Full CI run downloaded the UCI workbook, processed both yearly worksheets, validated the generated CSVs and SQLite database, and captured a screenshot from the running Streamlit dashboard. The run processed 1,067,371 source rows and retained 1,041,670 positive sales lines. Positive-sales transaction revenue before deducting returns/cancellations was £20,972,594.57; this is not net revenue after returns, profit or margin. [Successful run](https://github.com/Himanshusharma000/ecommerce-business-intelligence/actions/runs/50577944483) · [Dashboard screenshot](https://github.com/Himanshusharma000/ecommerce-business-intelligence/blob/main/docs/screenshots/dashboard.png) · [Published run summary](https://github.com/Himanshusharma000/ecommerce-business-intelligence/blob/main/docs/run_summary.json).
- **Customer churn:** Full CI run downloaded IBM's 7,043-row sample, trained and evaluated the models, validated the saved model and metrics, and captured the model-backed Streamlit dashboard. The selected model in that run was Logistic Regression; held-out test ROC-AUC was 0.8321, PR-AUC 0.6232, precision 0.5338, recall 0.7594 and F1 0.6269. These are results on the fictional IBM sample, not expected production performance. [Successful run](https://github.com/Himanshusharma000/customer-churn-retention-intelligence/actions/runs/50578268547) · [Dashboard screenshot](https://github.com/Himanshusharma000/customer-churn-retention-intelligence/blob/main/docs/screenshots/dashboard.png) · [Published model metrics](https://github.com/Himanshusharma000/customer-churn-retention-intelligence/blob/main/docs/model_metrics.json).
- **Retail forecasting:** The synthetic-data smoke test passes, including forecast generation and output/database checks. This does **not** validate performance on the real M5 dataset. A full M5 run still requires Kaggle account access, acceptance of the competition rules and Kaggle API credentials. [Successful synthetic smoke test](https://github.com/Himanshusharma000/retail-demand-forecasting/actions/runs/50578253863) · [Clearly labelled synthetic dashboard screenshot](https://github.com/Himanshusharma000/retail-demand-forecasting/blob/main/docs/screenshots/dashboard.png).

CI now goes beyond syntax checks for the e-commerce and churn projects: it downloads the public datasets, executes the pipelines, validates outputs and captures real application screenshots. Public aggregate metric summaries are committed in the e-commerce and churn project documentation. The screenshots are captured from the running applications, not mockups. Raw datasets, customer-level data and trained model binaries are not committed.

## Dataset transparency

- E-commerce: UCI Online Retail II, CC BY 4.0. No cost data is supplied, so report revenue—not profit or margin.
- Churn: IBM's public sample represents a fictional telecom provider; it is not live customer data.
- Forecasting: M5 competition data is subject to Kaggle rules. Inventory on-hand and supplier lead times are user-entered assumptions, not supplied fields.

## Other projects retained

- [LIBTrack](https://github.com/Himanshusharma000/Library-management-system): Python + SQLite CLI.
- [Health Awareness App](https://github.com/Himanshusharma000/health-awareness-app): React + Express/MongoDB educational app.
- [Smart Task Manager](https://github.com/Himanshusharma000/todo-app): browser-only localStorage app.
- [Pediatric Hospital Management UI](https://github.com/Himanshusharma000/hospital-management-system): frontend prototype.
- [Student Attendance Analyser](https://github.com/Himanshusharma000/student-attendace-analyser-).

## CV wording rule

Use the verified e-commerce and churn results only with their dataset context and limitations. List the forecasting project as a synthetic-smoke-tested implementation until it has been run on real M5 data. Never claim profit analysis from Online Retail II, actual Walmart inventory optimisation, real telecom customer records, production deployment or measured business impact without evidence.
