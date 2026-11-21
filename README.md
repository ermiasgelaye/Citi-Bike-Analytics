# Citi Bike Analytics

![Python](https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?logo=pandas&logoColor=white)
![Tableau](https://img.shields.io/badge/Tableau-E97627?logo=tableau&logoColor=white)
![Last commit](https://img.shields.io/github/last-commit/ermiasgelaye/Citi-Bike-Analytics)

Data preparation for a Tableau analysis of **Citi Bike Jersey City** ridership: who rides, when, from which stations, and for how long.

## Overview

Citi Bike publishes monthly trip history logs on its [System Data](https://citibikenyc.com/system-data) page. Each month is a separate CSV, and the column names and formats change over time. This project merges a full year of those logs into one clean, analysis-ready dataset that Tableau can load directly.

| | |
|---|---|
| **Period** | September 2019 – August 2020 (12 months) |
| **Trips** | 361,936 |
| **Stations** | 52 (Jersey City) |

## What the cleaning does

1. Loads and concatenates the 12 monthly trip files.
2. Renames columns to consistent `snake_case` (`tripduration` → `trip_duration`, `start station id` → `start_station_id`, …).
3. Casts station and bike IDs to strings so Tableau treats them as dimensions, not measures.
4. Maps gender codes `0 / 1 / 2` to `Unknown / Male / Female`.
5. Derives rider `age` from `birth_year`.
6. Writes the result to `data_cleaning/output/2019-2020_trip_data.csv`.

## Questions explored in Tableau

- Peak riding hours in summer vs. winter
- Most and least popular start and end stations
- Gender breakdown of riders and how it changed over time
- Trip duration by age group
- Bikes most likely due for inspection, based on usage

## Project structure

```
Citi-Bike-Analytics/
├── data_cleaning/
│   ├── clean_2019_2020_trip_data.ipynb   # main pipeline (Sep 2019 – Aug 2020)
│   ├── clean_2018_trip_data.ipynb        # earlier version using 2018 NYC data
│   └── output/
│       └── 2019-2020_trip_data.csv       # cleaned dataset for Tableau
└── README.md
```

## Getting started

```bash
git clone https://github.com/ermiasgelaye/Citi-Bike-Analytics.git
cd Citi-Bike-Analytics/data_cleaning
pip install pandas numpy matplotlib jupyter
```

1. Download the `JC-201909` to `JC-202008` trip files from the [Citi Bike trip data bucket](https://s3.amazonaws.com/tripdata/index.html) into `data_cleaning/raw_data/`.
2. Run `clean_2019_2020_trip_data.ipynb` with `jupyter notebook`.
3. Open `output/2019-2020_trip_data.csv` in Tableau.

The raw monthly files are not committed because of their size. The cleaned output is included, so you can go straight to step 3.

## Tech stack

Python · Pandas · NumPy · Jupyter · Tableau

## Author

**Ermias Gelaye** · [Portfolio](https://ermiasgelaye.github.io) · [GitHub](https://github.com/ermiasgelaye)
