# Database Schema

## 1. Customers

| Column | Type |
|---|---|
| `customer_id` | string |
| `full_name` | string |
| `country` | string |
| `customer_type` | string |
| `risk_rating` | string |
| `created_date` | timestamp |
| `cust_upd_date` | timestamp |

## 2. Accounts

| Column | Type |
|---|---|
| `account_id` | string |
| `customer_id` | string |
| `account_type` | string |
| `open_date` | timestamp |
| `status` | string |
| `acc_upd_date` | timestamp |

## 3. Transactions

| Column | Type |
|---|---|
| `transaction_id` | string |
| `account_id` | string |
| `txn_timestamp` | timestamp |
| `amount` | decimal |
| `currency` | string |
| `txn_type` | string |
| `counterparty_account_id` | string |
| `counterparty_country` | string |
| `channel` | string |

## 4. High Risk Countries

| Column | Type |
|---|---|
| `country_code` | string |
| `country_name` | string |
| `risk` | string |   
