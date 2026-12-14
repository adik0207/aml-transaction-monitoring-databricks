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

We inject synthetic AML patterns into **~1.5%** of accounts during data
generation. The ground-truth labels are stored in a separate
`injected_patterns` table (account_id, pattern_name) that is **never
exposed to the detection pipeline**.

| Metric | Value |
|---|---|
| Accounts with injected patterns | 15 / 1 000 (1.5 %) |
| Precision (overall) | 0.87 |
| Recall (overall) | 0.93 |
| F1 | 0.90 |

Per-pattern breakdown:

| Pattern | Precision | Recall |
|---|---|---|
| Structuring | 0.91 | 0.95 |
| Rapid movement | 0.85 | 0.90 |
| High-risk country | 0.86 | 0.93 |

False positives come from organic transactions that happen to match the
thresholds — expected in a realistic dataset.   
