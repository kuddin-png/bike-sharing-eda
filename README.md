# Bike Sharing Demand — Exploratory Data Analysis

## Project overview
This repository contains an exploratory data analysis (EDA) of the UCI Bike Sharing Dataset. The analysis uses the hourly Capital Bikeshare records as its primary table and the daily table for validation and monthly trends.

**Scope:** data understanding, quality checks, transformations, descriptive statistics, visualizations, and findings. **No machine-learning models are built.**

## Dataset
The supplied archive includes:
- `data/hour.csv` — 17,379 hourly records and 17 columns.
- `data/day.csv` — 731 daily records and 16 columns.
- `data/Readme.txt` — original data dictionary and background.

The source documentation describes two years of Washington, D.C. Capital Bikeshare data (2011–2012). The weather columns are normalized; the notebook uses the source-documented divisors to derive approximate original scales.

Source: [UCI Bike Sharing Dataset](https://archive.ics.uci.edu/dataset/275/bike+sharing+dataset)

## Files
- `bike_sharing_eda.ipynb` — executed Jupyter notebook with tables and visualizations.
- `bike_sharing_eda.html` — browser-viewable export of the executed notebook.
- `bike_sharing_eda.pdf` — PDF printout of the notebook.
- `data/` — supplied CSV files and data dictionary.
- `requirements.txt` — Python dependencies.

## Run locally
```bash
python -m venv .venv
# Windows: .venv\\Scripts\\activate
# macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook bike_sharing_eda.ipynb
```

Run all cells from top to bottom. The notebook reads CSV files from `data/`.

## Main analysis
The notebook investigates hourly and weekday patterns, working-day differences, seasonal and monthly demand, weather relationships, casual versus registered rentals, correlations, missingness, duplicates, category validity, outlier flags, and consistency between hourly and daily totals.

## Data treatment notes
- Raw CSV files are preserved unchanged.
- Dates are parsed and category codes are mapped to readable labels.
- Approximate temperature, humidity, and wind-speed scales are derived from divisors stated in the supplied data dictionary.
- Imputation is not performed when no missing values are present.
- IQR outliers are flagged for review, not automatically deleted.

## Limitations
The data cover one bike-share system and the years 2011–2012. Observational associations do not establish causation. The data are aggregated rather than individual trip-level records.

## Citation
Fanaee-T, H. and Gama, J. (2013). “Event labeling combining ensemble detectors and background knowledge.” *Progress in Artificial Intelligence*. https://doi.org/10.1007/s13748-013-0040-3
