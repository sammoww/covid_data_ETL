# COVID-19 Data ETL (pandas)

A data pipeline that extracts the Johns Hopkins COVID-19 global time-series data (confirmed, recovered and deaths), cleans and reshapes it, and computes daily changes per country.

## Pipeline

**1. Extract** (`part-01-Extract/extract.ipynb`)
- Loads the three JHU CSV time series (confirmed, recovered, deaths) into pandas DataFrames.

**2. Transform** (`part-02-Transform/clean.ipynb`)
- Drops columns that aren't needed (`Province/State`, `Lat`, `Long`) and selects the date window to analyse.
- Aggregates provinces into one row per country (`groupby().sum()`).
- Reshapes from wide (one column per date) to long (`country, date, value`) with `pd.melt`, and converts the dates to `datetime64`.
- Computes the **daily increase** per country with `diff()` (reset at each country boundary), alongside the running total.
- Checks that the three datasets line up on country before combining them.
- Renames columns to clean snake_case names, ready to be loaded into a database (SQLAlchemy is set up for this step).

## Tech stack

Python · pandas · NumPy · SQLAlchemy · Jupyter

## Running it

```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt jupyter
jupyter notebook
```

Then run `part-01-Extract/extract.ipynb` followed by `part-02-Transform/clean.ipynb`.

## Data source

[CSSE COVID-19 Data Repository, Johns Hopkins University](https://github.com/CSSEGISandData/COVID-19)
