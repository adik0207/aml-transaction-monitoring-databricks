# AML Detection Patterns

This document defines the exact rules the **Faker** script uses to generate synthetic data and the **Gold Layer** uses to detect patterns. All thresholds are configurable via `config.yaml`.

## Config Defaults

```yaml
reporting_threshold: 10000
structuring_window_hours: 48
structuring_min_deposits: 3
structuring_low_pct: 0.90
structuring_high_pct: 0.99
rapid_movement_window_hours: 24
rapid_movement_min_pct: 0.90
high_risk_transfer_min: 5000   
