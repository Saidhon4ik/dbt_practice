# dbt Practice — PostgreSQL and BigQuery

A hands-on dbt project for practising analytics engineering workflows with SQL. It uses employee and department data to build reusable staging and mart models, and explores running dbt against PostgreSQL locally and BigQuery.

## Project workflow

```text
CSV seed
   |
   v
Staging models
   |
   v
Mart models
   |
   v
Tests and generated documentation
```

## What is implemented

- Loads a 5,000-row employee dataset through a dbt seed.
- Builds staging models to standardize and filter source data.
- Creates department-level summaries and salary analysis models.
- Uses window functions to identify the top earners in each department.
- Includes an incremental model for practising incremental processing.
- Includes a macro for reusable department labelling logic.
- Defines data tests and supports dbt documentation generation.

## Example models

| Model | Purpose |
|---|---|
| `stg_employees` | Standardizes employee fields and filters invalid records |
| `avg_salary_by_dept` | Calculates average salary by department |
| `dept_summary` | Produces department-level summary metrics |
| `high_earners` | Selects employees above a salary threshold |
| `top_earners_by_dept` | Uses `row_number()` to select the top earners per department |
| `emp_daily_snapshot` | Practises incremental model logic |
| `dept_labels` | Demonstrates a reusable department-label macro |

## Technology

- dbt Core
- SQL
- PostgreSQL
- Google BigQuery
- Python
- Git and GitHub

## Run the project

After configuring the relevant dbt profile and connection:

```bash
dbt seed
dbt run
dbt test
dbt docs generate
dbt docs serve
```

The commands above assume the project dependencies and target connection are configured for the environment being used.

## Scope

This is a personal practice project, not a production deployment. Its purpose is to demonstrate dbt modelling concepts, SQL transformations, tests, incremental logic, and documentation.
