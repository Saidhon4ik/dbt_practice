# dbt Practice — PostgreSQL + BigQuery Pipeline

Personal dbt project practicing staging/marts architecture, incremental models,
testing, and documentation — connected to both PostgreSQL (local) and BigQuery (GCP).

## What this project does

- Loads a 5000-row CSV as a dbt seed (raw employee/department data)
- Builds staging and marts model layers on top of it
- Runs on both PostgreSQL locally and BigQuery in the cloud via a GCP service account

## Models

| Model | Description |
|---|---|
| `avg_salary_by_dept` | Average salary aggregated by department |
| `dept_summary` | Department-level summary metrics |
| `high_earners` | Employees above a salary threshold |
| `top_earners_by_dept` | Top earners per department |
| `emp_daily_snapshot` | Incremental daily snapshot of employee data |

## Testing & Docs

- `not_null` and `unique` tests on key models
- Full lineage graph generated via `dbt docs generate`

## Stack

dbt, PostgreSQL, BigQuery, GCP, SQL

## Setup

```bash
dbt seed
dbt run
dbt test
dbt docs generate && dbt docs serve
```
