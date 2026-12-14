# AML Detection Patterns

This document defines the exact rules the Faker script uses to generate each pattern and the gold layer uses to detect it. All thresholds are kept in one config (`config.py`) so the generator and the detector always use the same values.

## Config defaults

```python
CONFIG = {
    "reporting_threshold": 10000,
    "structuring_window_hours": 48,
    "structuring_min_deposits": 3,
    "structuring_low_pct": 0.90,
    "structuring_high_pct": 0.99,
    "rapid_movement_window_hours": 24,
    "rapid_movement_min_pct": 0.90,
    "rapid_movement_min_amount": 5000,
    "high_risk_transfer_min": 5000,
    "injection_rate": 0.015,
}
```

## Injection

About 1.5% of accounts (`injection_rate`) get exactly one pattern, spread roughly evenly across the three patterns. Each injected account is recorded in `injected_patterns`. All other accounts get ordinary transactions. Ordinary transactions may match a rule by chance, which produces some false positives and is expected.

## 1. Structuring

Splitting cash deposits into amounts just under the reporting threshold to avoid triggering a report.

- **Generate:** 3 to 6 `cash_deposit` transactions on the account within 48 hours, each with an amount between 90% and 99% of `reporting_threshold`.
- **Detect:** for each account, take `cash_deposit` rows with an amount in the range [`reporting_threshold` x `structuring_low_pct`, `reporting_threshold` x `structuring_high_pct`]. Flag the account if any rolling 48-hour window contains at least `structuring_min_deposits` of them.
- **Output:** `structuring_alerts` (account_id, window_start, window_end, deposit_count, total_amount).

## 2. Rapid in/out movement

Money moved in and then straight out again.

- **Generate:** 1 to 3 `transfer_in` transactions totalling between 20,000 and 200,000, followed within 24 hours by `transfer_out` transactions totalling 90% to 100% of the incoming amount.
- **Detect:** for each `transfer_in` at time t, let `in_sum` be the sum of `transfer_in` in [t, t + 24h], and `out_sum` the sum of `transfer_out` in (t, t + 24h]. Flag the account if `in_sum` >= `rapid_movement_min_amount` and `out_sum` >= `rapid_movement_min_pct` x `in_sum`.
- **Output:** `rapid_movement_alerts` (account_id, first_in_time, in_sum, out_sum).

## 3. High-risk country transfers

Large transfers to or from countries on a high-risk list.

- **Generate:** 2 to 5 transfers (`transfer_in` or `transfer_out`) with `counterparty_country` in `high_risk_countries` and an amount of at least `high_risk_transfer_min`.
- **Detect:** join `transactions` to `high_risk_countries` on `counterparty_country = country_code` and keep rows with an amount >= `high_risk_transfer_min`. Flag the account.
- **Output:** `high_risk_country_alerts` (account_id, transaction_id, counterparty_country, amount).

## Risk score

`account_risk_scores` combines the three flags into one score per account. The weights are defined in Gold part 4.
