# Assignment 2: E-Commerce Logistics & Delivery Performance (MongoDB)

**Task:** Investigate two distinct business problems using MongoDB aggregation pipelines, verify totals via reconciliation, and deliver insights separate from assumptions.

## Dataset & Cleaning Audit
- **Domain:** E-Commerce Logistics & Delivery Performance (`logistics_cleaned`)
- **Time Period:** July 2025 – June 2026
- **Raw Records:** 8,512 (`ecommerce_logistics_raw.csv`)
- **Duplicates Removed:** 12
- **Blank `order_value` Removed:** 18
- **Cleaned Records:** 8,482 (`ecommerce_logistics_cleaned.csv`)

## Reconciliation Summary
- **Total Orders:** 8,482
- **Late Orders:** 2,067 (24.37%)
- **Returned Orders:** 1,172 (13.82%)
- **Total GMV:** $1,161,175.69
- **Returned GMV:** $157,786.00 (13.59%)

## Files Included
- `ecommerce_logistics_raw.csv` — Raw dataset with intentional duplicates and blank `order_value` rows
- `ecommerce_logistics_cleaned.csv` — Cleaned dataset ready for MongoDB import
- `assignment2_logistics_queries.json` — Runnable MongoDB aggregation pipelines + reconciliation query
- `chart1_late_delivery_by_region_mode.png` — Problem 1 visualization
- `chart2_return_rate_by_category_lateness.png` — Problem 2 visualization
- `README.md` — Project documentation
