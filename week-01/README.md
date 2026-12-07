# Week 1 — Assignment 1: Your First Delta Table and Unity Catalog

## Overview
This project ingests one month of NYC Yellow Taxi trip data (January 2016, `10,867` rows) from `samples.nyctaxi.trips` into a managed Unity Catalog Delta table (`workspace.launchpad_w1.taxi_trips`), runs 5 analytical SQL queries, and demonstrates Delta Lake Time Travel recovery using `RESTORE TABLE`.

## Files Included
- `assignment_1_delta_unity_catalog.ipynb` — Databricks notebook containing data ingestion, 5 analytical SQL queries, and Delta Time Travel recovery
- `delta_time_travel_restore.png` — Screenshot of `DESCRIBE HISTORY` showing `CREATE OR REPLACE` (v0), intentional bad `UPDATE` (v1), and `RESTORE` (v2)
- `README.md` — Summary of query findings and recovery process

---

## SQL Query Findings

### 1. Busiest Pickup Hour
- **Finding:** Evening rush and dinner hours (18:00–20:00) generate the highest pickup volume across NYC, while early morning hours (03:00–05:00) record the lowest demand.
- **Takeaway:** Taxi demand follows daily commuter and evening activity peaks.

### 2. Average Fare by Pickup Area (`pickup_zip`)
- **Finding:** Airport and outer-borough pickup ZIP codes (such as `11371` / LaGuardia and `11430` / JFK) yield significantly higher average fares than short intra-Manhattan pickups.
- **Takeaway:** Pickup location strongly correlates with trip length and total fare.

### 3. Top 10 Longest Trips
- **Finding:** The longest trips span cross-borough and airport corridors, generating the highest individual fares in the dataset.
- **Takeaway:** Long-haul routes represent a small fraction of total rides but contribute disproportionately to high-ticket fares.

### 4. Fare & Efficiency Across Trip Distance Tiers
- **Finding:** Short trips (`0 - <2 miles`) make up the largest share of ride volume, while longer trips (`10+ miles`) generate higher total revenue per ride with a lower average rate per mile once the initial base fare is amortized.
- **Takeaway:** High-frequency short trips drive overall utilization, whereas long-distance rides maximize per-trip fare value.

### 5. Daily Trip Count
- **Finding:** Daily trip counts remain steady across regular weekdays (~350 sampled trips per day) with noticeable drops during severe winter weather events in late January 2016.
- **Takeaway:** Both weekday schedules and weather conditions directly impact daily ridership volume.

---

## Delta Lake Time Travel & Recovery
1. **Initial Table (`Version 0`):** Created `workspace.launchpad_w1.taxi_trips` with `10,867` records (`CREATE OR REPLACE TABLE AS SELECT`).
2. **Intentional Bad Update (`Version 1`):** Executed `UPDATE workspace.launchpad_w1.taxi_trips SET fare_amount = 0;` without a `WHERE` clause, corrupting all `10,867` rows.
3. **Recovery (`Version 2`):** Inspected the transaction log via `DESCRIBE HISTORY` and restored the table cleanly using:
   ```sql
   RESTORE TABLE workspace.launchpad_w1.taxi_trips TO VERSION AS OF 0;
