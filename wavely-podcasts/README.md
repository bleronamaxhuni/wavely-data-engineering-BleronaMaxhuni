# Wavely Podcasts Capstone

A local PySpark pipeline that analyzes podcast listening activity. It answers:

1. Which shows receive the most listening time?
2. Which categories have the highest average episode completion rate?
3. How do listening hours and listen counts vary by day and device?

## Run the notebook

1. Open `capstone_A_podcasts.ipynb` in VS Code or Jupyter.
2. Select a Python environment with Java available for Spark. The notebook installs PySpark if it is not already installed.
3. Run the notebook cells from top to bottom. The final **Answers** cell displays the Gold tables.

The setup cell locates the course data and, if necessary, clones the public course repository into `~/.cache/data-engineering-modul-1`. Git and internet access are therefore needed if that course data is not already available locally. Podcast CSV inputs for this project are stored in `capstone-data/`.

## Pipeline

| Layer | Contents |
|---|---|
| Bronze | Raw listen records, with `_source_file` and `_ingested_at` metadata |
| Silver | Typed, cleaned, deduplicated listens |
| Quarantine | Invalid listens and duplicate extras, with a reason |
| Gold | Aggregations for shows, category completion, and day/device |

`shows.csv` and `episodes.csv` are reference data used to validate and enrich listens; they are not copied into Bronze or Silver. The quality checks cover duplicate IDs, required fields and timestamps, valid durations, episode references, and the reconciliation `Bronze = Silver + Quarantine`. The pipeline raises an error if a check fails.

Generated Parquet data is written to `capstone-lake/`. `run_pipeline()` overwrites the layer outputs and compares the total listen count from two runs as an idempotency check.

## Results from the current input data

| Measure | Result |
|---|---:|
| Bronze listen rows | 10,715 |
| Silver listen rows | 10,539 |
| Quarantined rows | 176 |
| Quarantine breakdown | 74 invalid rows; 102 duplicate extras |

Highlights from the Gold tables:

- **Top show by listening time:** Startup Stories — about **569.91 hours** across **1,312 listens**.
- **Highest average completion rate:** Sports — about **52.02%** across **609 listens**.
- **Highest day/device listening time:** Mobile on 2026-09-06 — about **394.29 hours** across **930 listens**.