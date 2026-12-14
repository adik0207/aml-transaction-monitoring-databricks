# Data Model

All data is synthetic. Types are Spark types. "Nullable" shows which columns may be empty.

## 1. customers

| Column | Type | Nullable | Notes |
|---|---|---|---|
| `customer_id` | string | No | Primary key |
| `full_name` | string | No | Generated with Faker |
| `country` | string | No | ISO 2-letter country code |
| `customer_type` | string | No | `individual`, `business` |
| `risk_rating` | string | No | `low`, `medium`, `high` |
| `created_date` | date | No | |
| `cust_upd_date` | timestamp | No | Last update time, used for incremental loads |

## 2. accounts

| Column | Type | Nullable | Notes |
|---|---|---|---|
| `account_id` | string | No | Primary key |
| `customer_id` | string | No | Foreign key to customers |
| `account_type` | string | No | `savings`, `current` |
| `open_date` | date | No | |
| `status` | string | No | `active`, `dormant`, `closed` |
| `acc_upd_date` | timestamp | No | Last update time, used for incremental loads |

## 3. transactions

| Column | Type | Nullable | Notes |
|---|---|---|---|
| `transaction_id` | string | No | Primary key |
| `account_id` | string | No | Foreign key to accounts |
| `txn_timestamp` | timestamp | No | |
| `amount` | decimal(18,2) | No | Always positive |
| `currency` | string | No | One currency for the whole dataset |
| `txn_type` | string | No | `cash_deposit`, `cash_withdrawal`, `transfer_in`, `transfer_out` |
| `counterparty_account_id` | string | Yes | Null for cash transactions |
| `counterparty_country` | string | Yes | Null for cash transactions |
| `channel` | string | No | `branch`, `atm`, `online` |

## 4. high_risk_countries

| Column | Type | Nullable | Notes |
|---|---|---|---|
| `country_code` | string | No | Primary key |
| `country_name` | string | No | |
| `risk` | string | No | `high`. A made-up list for this project, not an official one |

## 5. injected_patterns (ground truth)

| Column | Type | Nullable | Notes |
|---|---|---|---|
| `account_id` | string | No | Account that received an injected pattern |
| `pattern_name` | string | No | `structuring`, `rapid_movement`, `high_risk_country` |

Used only to measure precision and recall after detection. The pipeline never reads this table.

## Layer-specific columns

- **Bronze:** the tables above, plus `ingestion_timestamp` and `source_file`.
- **Silver:** the same tables, cleaned and typed, plus `rejected_records` (original row, `reject_reason`, `rejected_at`).
- **Gold:** `customer_daily_summary`, `structuring_alerts`, `rapid_movement_alerts`, `high_risk_country_alerts`, `account_risk_scores`.
