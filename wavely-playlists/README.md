# Wavely Playlists Capstone

A local PySpark pipeline that analyzes daily playlist snapshots. It answers:

1. Which tracks are added to and removed from playlists most often?
2. How do playlist sizes change from day to day?
3. Which genres are most common in public playlists, and how do owners' and collaborators' additions differ?

## Run the notebook

1. Open `capstone_C_playlists.ipynb` in VS Code or Jupyter.
2. Select a Python environment with Java available for Spark. The notebook installs PySpark if it is not already installed.
3. Run the notebook cells from top to bottom. The final **Answers** cell displays the results.

The setup cell locates the course reference data and, if necessary, clones the public course repository into `~/.cache/data-engineering-modul-1`. Git and internet access are therefore needed if that data is not already available locally. Playlist JSONL inputs are stored in `capstone-data/`.

## Pipeline

| Layer | Contents |
|---|---|
| Bronze | Nested playlist snapshots, with `_source_file` and `_ingested_at` metadata |
| Silver | Flattened playlist-track rows, parsed dates, reference validation, and deduplication |
| Quarantine | Invalid rows and conflicting duplicate playlist-track keys, with a reason |
| Gold | Track changes, daily playlist sizes, and public-playlist genres by owner/collaborator role |

`tracks.csv` is used to validate track IDs and add genres. Quality checks cover valid change types, duplicate changes, non-negative and unique daily playlist sizes, valid genre results, and the daily size reconciliation. `run_pipeline()` rebuilds the full-refresh layers twice; the notebook checks that both runs return the same track-change row count.

## Incremental stretch

The notebook also implements the Session 09 incremental pattern in a separate `run_incremental()` workflow:

1. A JSON state file records which snapshot filenames have already been processed.
2. Each call ingests at most one new snapshot and appends it to the incremental Bronze layer.
3. Silver rewrites only the affected `snapshot_date` partition.
4. Gold is rebuilt from the accumulated Silver data, then the quality checks run.

The full-refresh workflow continues to use `capstone-lake/`; the incremental workflow uses `capstone-lake-incremental/` and stores its state at `capstone-lake-incremental/state/processed_playlist_snapshots.json`. The notebook demonstrates both workflows: the full refresh returns the same row count twice, and the incremental loop processes all seven available snapshots one at a time before reporting that there is nothing new to ingest.

Generated Parquet data is written to `capstone-lake/` and `capstone-lake-incremental/`. These generated outputs are ignored by Git.

## Results from the current input data

There are 150 playlist snapshots per day across seven dates. The daily totals below count playlist-track rows, not distinct tracks:

| Snapshot date | Playlists | Tracks across playlists | Change from previous day |
|---|---:|---:|---:|
| 2026-09-01 | 150 | 3,466 | — |
| 2026-09-02 | 150 | 3,557 | +91 |
| 2026-09-03 | 150 | 3,698 | +141 |
| 2026-09-04 | 150 | 3,800 | +102 |
| 2026-09-05 | 150 | 3,920 | +120 |
| 2026-09-06 | 150 | 4,005 | +85 |
| 2026-09-07 | 150 | 4,103 | +98 |

Highlights from the Answers cell:

- **Changes across the six consecutive-day comparisons:** 1,274 additions and 637 removals.
- **Most frequently added track:** Silent Lights — 16 changes.
- **Most frequently removed track:** Velvet Garden — 10 changes.
- **Top genre for owners:** Pop — 5,039 owner-attributed playlist-track rows (30.3% of the owner total).
- **Top genre for collaborators:** Pop — 68 collaborator-attributed playlist-track rows (34.3% of the collaborator total).
- Collaborator-attributed rows have higher shares of electronic and Latin than owner-attributed rows: 21.2% vs. 15.1% for electronic, and 15.7% vs. 10.6% for Latin.
- The current notebook run reports `Twice refresh idempotent: True`; incremental quality checks pass for each snapshot.

Genre totals are observations across public playlists and all snapshots, not counts of unique tracks. Track changes compare only dates that have both a current and a preceding snapshot, so the first day's inventory is not counted as additions and the last day's inventory is not counted as removals.