# Wavely Live Concerts Capstone

A local PySpark pipeline that analyzes concert ticket sales. It answers:

1. How much revenue did each concert and artist generate?
2. How full are the venues?
3. How do ticket sales split by type, and how early do people buy?

## Run the notebook

1. Place `concerts.csv`, `venues.csv`, and `ticket_sales_messy.csv` in `capstone-data/`.
2. Open `capstone_B_concerts.ipynb` in VS Code or Jupyter.
3. Select a Python environment with Java available for Spark. The notebook installs PySpark if it is not already installed.
4. Run the notebook cells from top to bottom. The final **Answers** cell displays the Gold tables.

The notebook reads source files from `capstone-data/` and writes generated Parquet data to `capstone-lake/`.

## Pipeline

| Layer | Contents |
|---|---|
| Bronze | Ticket sales with `_source_file` and `_ingested_at` metadata |
| Silver | Cleaned and typed sales, including `DECIMAL(10,2)` prices |
| Quarantine | Invalid sales and duplicate extras, with a reason |
| Gold | Revenue and sell-through by concert, revenue by artist, and sales by ticket type |

Silver standardizes ticket types and country codes, parses dates and prices, validates required fields, quantities, ticket types, and concert references, and quarantines invalid records. Conflicting sale IDs are quarantined; exact duplicate sales are reduced to one record.

The quality checks verify unique Silver sale IDs, valid quantities/prices/ticket types, known concert IDs, and both row-count and revenue reconciliation. The pipeline raises an error if a check fails. `run_pipeline()` overwrites the layer outputs; running it twice on the same inputs returned the same revenue total.

## Results from the current input data

| Measure | Result |
|---|---:|
| Bronze sales | 5,150 |
| Silver sales | 3,344 |
| Quarantined sales | 1,806 |

Highlights from the Gold tables:

- **Highest-revenue concert:** Dua Lipa, C016 — **€30,085.70**.
- **Highest-revenue artist:** Ludovico Einaudi — **€74,632.70**.
- **Highest sell-through:** Dua Lipa, C014 — **36.88%**.
- Ticket-type results include tickets sold, revenue, and average days before the concert.