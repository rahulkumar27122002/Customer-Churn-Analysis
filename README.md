# Customer Churn Analysis

## Project overview

This project uses SQL and Power BI to explore churn among 5,000 synthetic subscription customers. Monthly customers had the highest churn rate at 53.42%, compared with about 30% for both annual and two-year contracts.

## Business problem and objectives

Where should a retention team investigate customer losses first? The analysis compares churn across contracts and plans, examines satisfaction and support activity, and identifies which customer segments account for the most revenue.

## Tools and technologies

- **MySQL 8.0 and MySQL Workbench** for data import and SQL analysis.
- **Power BI Desktop and DAX** for the interactive report and measures.
- **Python and Jupyter Notebook** for synthetic data generation and quality checks.

## Dataset

[`datasets/customers.csv`](datasets/customers.csv) contains 15 columns and one row per customer. It covers demographics, tenure, subscription terms, charges, support tickets, satisfaction and churn status.

| Metric | Value |
| --- | ---: |
| Customers | 5,000 |
| Customers who churned | 2,077 |
| Churn rate | 41.54% |
| Total charges | ₹141,717,519 |
| Total charges for customers who churned | ₹54,823,449 |

## Project structure

```text
Customer-Churn-Analytics-Dashboard/
├── Customer_churn_Analytics.pbix
├── dataset_generation/
│   └── Customer-Churn-Creation.ipynb
├── datasets/
│   └── customers.csv
├── Screenshots/
│   ├── Page1_Executive_Overview.png
│   ├── Page2_Churn_Intelligence.png
│   ├── Page3_Customer_Segmentation.png
│   └── Page4_Advanced_Churn_Intelligence.png
├── sql_queries/
│   ├── database_setup.sql
│   ├── executive_overview.sql
│   ├── churn_analytics.sql
│   ├── customer_segmentation.sql
│   └── advance_churn_intelligence.sql
└── README.md
```

## Analysis workflow

Import the supplied CSV into MySQL and calculate churn as the percentage of customers marked `Yes` in the `churn` column. Compare groups by contract, plan and service experience. For revenue analysis, the SQL groups customers by total charges into Regular (below ₹30,000), High Value (₹30,000 to under ₹80,000) and VIP (₹80,000 or more).

The Power BI report contains a saved data model and can be viewed independently of the SQL setup.

## Getting started on Windows

### Open the dashboard

Install Power BI Desktop and open [`Customer_churn_Analytics.pbix`](Customer_churn_Analytics.pbix) using **File > Open**. Use the page tabs to explore the report. Before refreshing, check **Home > Transform data > Data source settings** and update the connection details if needed.

### Set up MySQL

1. Install MySQL Server 8.0 and MySQL Workbench. Start the server and connect to it in Workbench.
2. For a new setup, run [`sql_queries/database_setup.sql`](sql_queries/database_setup.sql) to create `customer_churn_db` and its empty `customers` table. Skip this step if both already exist.
3. Refresh **Schemas** and expand **customer_churn_db > Tables**. Right-click **customers** and select **Table Data Import Wizard**.
4. Import `datasets/customers.csv` into the empty table. Check that the first row supplies the column names and all 15 columns are mapped.
5. Set `customer_churn_db` as the default schema. Verify that the following query returns 5,000.

```sql
SELECT COUNT(*) FROM customers;
```

### Generate a new dataset (optional)

The included CSV is ready to use. To generate another sample, install Python 3 with pip and the Windows Python launcher. From the project root, run these commands in PowerShell to install Jupyter Notebook, pandas, NumPy and Faker.

```powershell
cd .\dataset_generation
py -m pip install notebook pandas numpy Faker
py -m notebook
```

Open [`Customer-Churn-Creation.ipynb`](dataset_generation/Customer-Churn-Creation.ipynb) and run the cells in order with a Python 3 kernel. The notebook exports `customers.csv` and checks data types, summary statistics and missing values. It overwrites any file with that name in the working directory. Keep the working directory set to `dataset_generation/` to preserve the supplied CSV.

## SQL analysis

Run these independent, read-only scripts in Workbench in the suggested order.

| Script | What it examines |
| --- | --- |
| [`executive_overview.sql`](sql_queries/executive_overview.sql) | Customer counts, churn rate, charges and satisfaction |
| [`churn_analytics.sql`](sql_queries/churn_analytics.sql) | Churn by contract, plan and payment method, plus support activity by churn status |
| [`customer_segmentation.sql`](sql_queries/customer_segmentation.sql) | Segment revenue and churn, average tenure by churn status and churn by age group |
| [`advance_churn_intelligence.sql`](sql_queries/advance_churn_intelligence.sql) | City rankings, customer revenue quartiles and churn by satisfaction and ticket volume |

## Power BI dashboard

### Executive Overview

Review headline metrics, the split between retained and churned customers, and revenue by plan and city.

![Executive overview with churn and revenue metrics](Screenshots/Page1_Executive_Overview.png)

### Churn Intelligence

Compare churn by contract, plan and payment method alongside satisfaction and support activity.

![Churn comparisons by subscription and service characteristics](Screenshots/Page2_Churn_Intelligence.png)

### Customer Segmentation & Revenue Analysis

Compare segment size, revenue contribution and churn rates, then explore cities and top customers.

![Customer segments, revenue share and top customers](Screenshots/Page3_Customer_Segmentation.png)

### Advanced Churn Intelligence

Explore churn by age and satisfaction, and review charges associated with churned customers by plan and city.

![Churn by age and satisfaction with revenue at risk by plan and city](Screenshots/Page4_Advanced_Churn_Intelligence.png)

## Key findings

- Monthly contracts accounted for 1,313 of the 2,077 customers who churned.
- High Value customers contributed 49.92% of total charges, the largest share of the three segments.

## Limitations

The notebook uses contract type, satisfaction, support tickets and tenure to set churn probabilities. These patterns reflect the simulation and cannot establish what causes real customers to leave.

“Revenue at risk” sums past charges for customers who already churned. The SQL calculation labeled “customer lifetime value” averages total charges per customer. Neither measure forecasts future revenue.
