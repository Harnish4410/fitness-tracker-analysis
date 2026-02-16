# FitnessTrackerAnalysis (Fitabase)

This repository loads the Fitabase CSV files (daily + minute/hourly/seconds), aggregates high-frequency data to daily summaries, merges everything into a single daily dataset, produces EDA plots, and offers a Streamlit dashboard.

## Project structure

- `data/` : Put your Fitabase CSVs here (the files you listed)
- `scripts/merge_and_analyze.py` : main merging + EDA + simple ML
- `app/dashboard.py` : Streamlit dashboard (reads `data/merged_daily.csv`)
- `requirements.txt`

## Usage

1. Install dependencies:
```bash
pip install -r requirements.txt
# fitness-tracker-analysis
