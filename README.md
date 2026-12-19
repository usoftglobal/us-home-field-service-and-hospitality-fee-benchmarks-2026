---
license: cc-by-4.0
language:
- en
task_categories:
- tabular-regression
- tabular-classification
pretty_name: "US Home Trade Wages, Field Service TCO & Short-Term Rental Fee Benchmarks (2026–2027)"
tags:
- open-data
- bls-oews
- home-repair-costs
- field-service-software
- short-term-rental
- hospitality-fees
configs:
- config_name: fieldcostcheck
  data_files:
  - split: train
    path: benchmarks/fieldcostcheck/fsm_vendors.csv
- config_name: homefaircost
  data_files:
  - split: train
    path: benchmarks/homefaircost/bls_trade_wages.csv
- config_name: stayfeemath
  data_files:
  - split: train
    path: benchmarks/stayfeemath/pms_vendors.csv
---

# US Home Trade Wages, Field Service TCO & Short-Term Rental Fee Benchmarks (2026–2027)

Open CC-BY-4.0 benchmark dataset aggregating verified **US BLS OEWS May 2025 state trade wage tables, Field Service Management (FSM) software pricing models, and short-term rental PMS & OTA commission rules** (`snapshot: 2026-12-19`).

## Included Open Benchmarks (3 Sources)

| Canonical Source | Directory | Domain Scope | Verified Coverage |
| :--- | :--- | :--- | :--- |
| [FieldCostCheck](https://fieldcostcheck.com/) | [`benchmarks/fieldcostcheck/`](./benchmarks/fieldcostcheck/README.md) | US Field Service Management Software TCO Benchmarks | 12 US FSM software platforms (billing models, seat rules & TCO tiers) |
| [HomeFairCost](https://homefaircost.com/) | [`benchmarks/homefaircost/`](./benchmarks/homefaircost/README.md) | US BLS OEWS Home Repair Trade Wages (51 Jurisdictions) | 356 BLS OEWS May 2025 wage cells across 7 trades & 51 US jurisdictions |
| [StayFeeMath](https://stayfeemath.com/) | [`benchmarks/stayfeemath/`](./benchmarks/stayfeemath/README.md) | Short-Term Rental PMS Pricing & OTA Commission Rules | 12 STR PMS platforms + 12 OTA fee rules + 7 VAT rules |

## Methodology & Data Integrity

1. **100% Verified Source Schedules:** Extracted directly from US BLS OEWS May 2025 official statistics and verified vendor rate schedules. Zero synthetic or fabricated values.
2. **Interactive Calculators:** Full multi-parameter project estimators, seasonal payout models, and state-specific calculators are available free on each canonical source website listed above.
3. **License:** `CC-BY-4.0`. Please cite the canonical source website when referencing these benchmarks.
