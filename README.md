# AML Transaction Monitoring Pipeline (Databricks)

A PySpark pipeline on Databricks that generates synthetic bank transactions, hides suspicious AML patterns in a small share of accounts, and detects them with a bronze, silver, and gold architecture. Because the hidden patterns are recorded separately, detection quality is measured with precision and recall.

**All data is synthetic. The thresholds and the high-risk country list are made up for this project and are not official figures.**

## What it does

1. **Generates** 8,000 customers, 10,359 accounts, and about 1.3 million transactions with Python and Faker.
2. **Injects** three suspicious patterns into 155 accounts (1.5% of all accounts), and records them in a separate ground-truth table.
3. **Processes** the data through bronze, silver, and gold Delta tables.
4. **Detects** the three patterns in the gold layer and combines them into an account risk score.
5. **Evaluates** the detections against the ground truth.

## Architecture

- **Bronze:** raw CSV data exactly as loaded (all columns as strings), plus `ingestion_timestamp` and `source_file`.
- **Silver:** typed and validated tables. Duplicates are removed, dates and amounts are cast to real types, and rows that fail validation go to `rejected_records` with a reason.
- **Gold:** `customer_daily_summary`, `structuring_alerts`, `rapid_movement_alerts`, `high_risk_country_alerts`, and `account_risk_scores`.

Silver validation rules: amount is above 0, `txn_type` is one of four allowed values, the account exists, and the transaction is not dated before the account's open date. The generated data is clean, so `rejected_records` is empty in these runs.

## Data model

See [docs/data_model.md](docs/data_model.md).

## Suspicious patterns

1. **Structuring:** at least 3 cash deposits, each between 90% and 99% of a reporting threshold, within 48 hours.
2. **Rapid in/out movement:** incoming transfers followed within 24 hours by outgoing transfers of at least 90% of the incoming amount.
3. **High-risk country transfers:** transfers of at least 5,000 to or from a country on a (fictional) high-risk list.

Exact definitions and settings are in [docs/patterns.md](docs/patterns.md). All settings live in one notebook, `00_config`, so the generator and the detection rules always use the same values.

**Risk score:** each account gets 40 points for structuring, 40 for rapid movement, and 20 for high-risk country transfers. The weights are a judgement call, chosen because the first two describe behaviour over several transactions, while the third can be triggered by a single transfer.

## Tech stack

- Databricks Free Edition (serverless compute, Unity Catalog, Volumes)
- PySpark, Delta Lake
- Python (Faker for data generation)

## Repository layout

```
data_generation/   00_config, 01_customers_accounts, 02_transactions
notebooks/         03_bronze, 04_silver, 05_gold, 06_evaluation
docs/              data_model.md, patterns.md
```

The notebooks are saved as `.ipynb` files with their outputs from the final run.

## How to run

1. In a Databricks workspace, create the schema `workspace.aml` and a Volume called `raw_data` inside it.
2. Import the notebooks into one folder, and run them in this order: `01_customers_accounts`, `02_transactions`, `03_bronze`, `04_silver`, `05_gold`, `06_evaluation`. Every notebook starts by running `00_config` with `%run ./00_config`.
3. The random seeds are fixed, so the generated data is reproducible.

`06_evaluation` is the only notebook that reads the ground-truth table. The detection pipeline (bronze, silver, gold) never reads it.

<!-- TODO: add the Databricks Job (bronze -> silver -> gold) screenshot and run time here once the Job has run -->

## Evaluation

The ground truth is the `injected_patterns` table (account_id, pattern_name). For each pattern, an account counts as a true positive only if it was injected with that same pattern.

- **Precision:** of the accounts flagged, the share that really
