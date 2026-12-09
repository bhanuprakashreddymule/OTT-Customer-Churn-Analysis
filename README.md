# OTT Customer Churn Analysis & Customer Intelligence

**Bhanu Prakash Reddy Mule** | Data Analytics Portfolio

A Python and SQL portfolio project exploring customer cancellations and retention in a small OTT educational dataset.

## Results

| KPI | Value |
|---|---:|
| Customers | 21 |
| Cancelled customers | 6 |
| Retained customers | 15 |
| Churn rate | 28.57% |
| Retention rate | 71.43% |
| Mean monthly charge | 18.85 |
| Cancelled monthly charges | 73.94 |
| Cancelled CLTV | 2,047 |

Monetary figures use source units; currency and scale are not verified.

![Churn by plan and contract](visualizations/churn_segments.png)

![Monthly cancellation trend](visualizations/monthly_churn.png)

## Insights
- Monthly contracts: 5/9 cancelled (55.6%); annual contracts: 1/12 (8.3%).
- Basic plan: 3/5 cancelled (60%).
- September 2024 had the highest recorded cancellation count (2).
- Test annual-plan incentives, investigate plan-level cancellation reasons and validate risk-score timing before targeting customers.

## Workflow
1. Extract three SQLite tables with SQL and Pandas.
2. Clean dates, categories and missing values.
3. Count all complaints before deduplicating and joining.
4. Calculate KPIs, segment churn and exploratory correlations.
5. Visualize and communicate findings.

## Reproduce
Install Python 3, then run from the repository root:

`python -m pip install -r requirements.txt`

Obtain the original training database through an authorized source, and place it at `data/customer_churn.db`. Start `jupyter notebook` and open `churn_analysis.ipynb`. Run all cells.

This public-ready package deliberately excludes the original raw database and row-level exports because redistribution permission and customer privacy have not been established. Aggregate CSVs and charts are included for reviewing results without the database. The notebook has been revised and its code executed against the supplied database.

## Limitations
Educational sample of 21 customers; descriptive analysis only. Recorded churn is not a fixed-period churn rate. High-risk scores are associated with churn, but their timing must be validated before any predictive use.

## Author & data source
Project analysis and reporting: Bhanu Prakash Reddy Mule. The educational dataset and learning materials are external resources and are not redistributed.
