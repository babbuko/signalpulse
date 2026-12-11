# signalpulse
Plug-and-play anomaly detection and HITL triage engine in Google Colab for operational telemetry and custom CSVs.

# SignalPulse — Standalone Anomaly & Drift Triage Engine

**SignalPulse** is a standalone anomaly and drift triage engine built with Python, `pandas`, `NumPy`, and `scikit-learn` (`IsolationForest`). Following the **Data → Model → Decision → Action** workflow with **Human-in-the-Loop (HITL)** escalation thresholds, it evaluates numeric operational streams and returns structured triage actions.

## Problem Statement
Operational streams like cycle times, equipment vibration, and transit times show slow drift or sudden spikes that simple static limits miss before small issues turn into a bigger mess.

## Proposed Solution
Built a solo Python triage engine (`SignalPulseEngine`) that scores numeric telemetry and routes abnormal rows to Human-in-the-Loop (HITL) actions (`AUTO_CONTINUE`, `QUEUE_FOR_REVIEW`, `ESCALATE_AND_HOLD`) with cost-of-failure reasoning.

## Why I Chose This Project
Wanted a practical, standalone detector that plugs into different operational streams and connects Data → Model → Decision → Action to real cost and risk without flooding people with noise.

## Project Overview
Operational teams across logistics, manufacturing, and transportation monitor numeric streams where slow drift or sudden spikes signal bottlenecks, wear, or delays. **SignalPulse** provides a reusable `SignalPulseEngine` class that scores numeric metrics, calculates percentage deviation from the baseline mean, assigns triage statuses (`NORMAL`, `DRIFT_WARNING`, `CRITICAL_ANOMALY`), and sets `hitl_required` flags for human review.

## Key Features
- **Plug-and-Play Metric Evaluation:** Evaluates any CSV or DataFrame by specifying a numeric target column (`cycle_time_sec`, `vibration_mms`, `transit_time_min`, or custom columns).
- **Anomaly & Drift Scoring:** Uses `IsolationForest` to isolate outliers and compute a `0.0`–`1.0` `risk_score` plus `deviation_pct` against the baseline average.
- **HITL Triage Routing:** Maps results to `AUTO_CONTINUE`, `QUEUE_FOR_REVIEW`, or `ESCALATE_AND_HOLD` with `hitl_required` set to `True` or `False`.
- **Built-In Generator & Custom CSV Support:** Includes a sample dataset generator for warehouse, equipment, and delivery metrics, and supports custom CSV files with a valid numeric column.

## Technologies Used
- **Python 3** (developed and tested in Google Colab)
- **pandas** & **NumPy**
- **scikit-learn** (`IsolationForest`)

## Setup & Usage (Google Colab or Local Python)
1. Install dependencies if running locally (`pip install pandas numpy scikit-learn`). In Google Colab, these libraries are pre-installed.
2. **Generate sample data first:** Run the sample data generator cell/script to create `data/warehouse_cycle_times.csv`, `data/equipment_vibration.csv`, and `data/delivery_transit_times.csv` (40 rows each).
3. **Run the engine:** Run `SignalPulseEngine(contamination=0.1, hitlThreshold=0.58)` on your target CSV and metric column.
4. **Using the Custom / Add-On Cell:** If you run the custom CSV cell pointing to `"data/warehouse_cycle_times.csv"` without running the sample data generator first—and without uploading your own CSV—it will raise a `FileNotFoundError` because that file has not been created yet. To use your own data, upload your CSV, update `custom_csv` to your file path, and set `metric_column` to your numeric column name.

## Sample Output Summary (40 Rows per Dataset)
- **Warehouse (`cycle_time_sec`):** 4 HITL flags — `record_id` 36 flagged as `CRITICAL_ANOMALY` (`36.20`, risk `0.614`, `+135.6%`); rows 5, 13, and 28 flagged as `DRIFT_WARNING`.
- **Equipment (`vibration_mms`):** 4 HITL flags — `record_id` 28 flagged as `CRITICAL_ANOMALY` (`5.6`, risk `0.646`, `+121.0%`); rows 25–27 flagged as `DRIFT_WARNING`.
- **Delivery (`transit_time_min`):** 4 HITL flags — `record_id` 10 (`46.5`, risk `0.688`) and 32 (`51.0`, risk `0.704`) flagged as `CRITICAL_ANOMALY`; rows 30 and 39 flagged as `DRIFT_WARNING`.

## Screenshots
![Sample Data Generation Output (Cell 1)](screenshots/Sample%20Data%20Generation%20Output%20(Cell%201).jpeg)
![Code & Multi-Domain Triage Output (Cell 2)](screenshots/Code%20&%20Multi-Domain%20Triage%20Output%20(Cell%202).jpeg)
![Custom Add-On Cell Run (Cell 3)](screenshots/Custom%20%20Add-On%20Cell%20Run%20(Cell%203).jpeg)
