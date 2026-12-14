# AML Transaction Monitoring Pipeline (Databricks)

A PySpark pipeline on Databricks that generates synthetic bank transactions and flags suspicious patterns using a bronze, silver, and gold architecture. All data is synthetic.

## Architecture

- **Bronze:** raw data as loaded
- **Silver:** cleaned, typed, deduplicated data, plus a rejected records table
- **Gold:** alerts and risk scores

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
