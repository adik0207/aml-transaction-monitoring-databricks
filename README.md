# AML Transaction Monitoring Pipeline (Databricks)

A PySpark pipeline on Databricks that generates synthetic bank transactions and flags suspicious patterns using a bronze, silver, and gold architecture. All data is synthetic.

## Architecture

- **Bronze:** raw tables exactly as loaded, plus ingestion_timestamp and source_file.
- **Silver:** cleaned and typed tables, duplicates removed, null handling applied, and a rejected_records table for rows that fail validation.
- **Gold:** customer_daily_summary, structuring_alerts, rapid_movement_alerts, high_risk_country_alerts, and account_risk_scores.

## Data model

See [docs/data_model.md](docs/data_model.md).

## Suspicious patterns

1. Structuring
2. Rapid in/out movement
3. High-risk country transfers

See [docs/patterns.md](docs/patterns.md) for the exact definitions.

## Tech stack

- Databricks Free Edition
- PySpark, Delta Lake
- Python (Faker for data generation)

## How to run

1. Run the data generation script in `data_generation/`.
2. Run the notebooks in `notebooks/` in order.

## Evaluation

About 1.5% of accounts get injected AML patterns during data generation. The ground-truth labels are stored in a separate `injected_patterns` table (account_id, pattern_name) that the detection pipeline never reads. After the gold layer is built, precision and recall per pattern will be calculated against it.

Results: to be added once the pipeline is complete.
