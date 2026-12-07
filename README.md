# My Uber Drives 2016: Exploratory Data Analysis

An exploratory data analysis of **1,150 Uber trips** recorded during 2016, built with Python, pandas and Seaborn. The project covers data cleaning, feature engineering and a set of charts that answer basic business questions: when, where, why and how far.

![Dashboard](images/screenshot.png)

## Highlights

| Metric | Value |
| --- | --- |
| Trips (after cleaning) | **1,150** |
| Total distance | **12,119.8 miles** |
| Mean / median trip | 10.54 / 6.0 miles |
| Longest trip | 310.3 miles |
| Round trips | 284 (24.7%) |

## Key Findings

1. **Business dominates.** 1,073 Business trips against 77 Personal (93%).
2. **Meetings and meals lead.** Meeting (186), Meal/Entertain (160), Errand/Supplies (128), Customer Visit (101).
3. **Cary is the hub.** 201 trips start there and 202 end there. `Unknown Location` is second (146 starts), so about 13% of start places were never recorded.
4. **December is the busiest month** (146 trips), September the quietest (34).
5. **Friday is the busiest weekday** (205 trips). The busiest hour is 15:00 (97 trips).
6. **Most trips are short.** 836 trips (72.7%) are under 10 miles and only 26 are above 50 miles.
7. **About one in four trips is a round trip** (start and stop are the same place).

## Data Cleaning

Three problems were found in the raw file and fixed in the notebook:

1. **Totals row removed.** The last row (`START_DATE = Totals`, `MILES = 12,204.7`) is a summary, not a trip. Keeping it would have nearly doubled the total distance.
2. **1 duplicate removed.** 28 June 2016, Durham to Cary, 9.9 miles, Meeting.
3. **4 zero-time trips removed.** Start and end times were identical while the distance was not zero (for example 69.1 miles in 0 minutes). They were removed by condition, not by row position.

Column names were cleaned (the `*` suffix removed) and date columns converted to datetime. `PURPOSE` is missing in 498 trips (43.3%). Those rows were kept because the trip is real and only the purpose is unknown.

Raw file: 1,156 rows, 7 columns. Cleaned file: 1,150 rows, 15 columns.

## Limitations

- **Speed** is reported but not used as a headline. A few very short trips show unrealistic speeds because duration was recorded in whole minutes.
- **Day / Night** split uses `start hour >= 18` as night, so trips between 00:00 and 05:59 fall under "Day Ride". Treat that split as a rough indicator.
- `PURPOSE` and some start places are missing, so purpose and location findings describe recorded trips only.

## Dataset

| Column | Description |
| --- | --- |
| START_DATE | Trip start date and time |
| END_DATE | Trip end date and time |
| CATEGORY | Business or Personal |
| START | Start place |
| STOP | Stop place |
| MILES | Trip distance in miles |
| PURPOSE | Purpose of the trip |

The cleaned file adds: `MONTH`, `MILES_BUCKET`, `DAY_NIGHT`, `DAY`, `ROUND_TRIP`, `DURATION_HRS`, `SPEED_KMH`, `HOUR`.

## Repository Structure

```
Uber-Drives-2016-EDA/
├── Uber_Drivers_EDA.ipynb          # full analysis: cleaning, charts, findings
├── My_Uber_Drives_-_2016.csv       # raw dataset as received
├── My_Uber_Drives_2016_Cleaned.csv # cleaned dataset (1,150 trips)
├── images/
│   └── screenshot.png              # dashboard preview
├── requirements.txt
└── README.md
```

## How to Run

```bash
pip install -r requirements.txt
jupyter notebook Uber_Drivers_EDA.ipynb
```

Choose **Kernel > Restart & Run All**. The notebook reads `My_Uber_Drives_-_2016.csv` from the same folder and saves `My_Uber_Drives_2016_Cleaned.csv`.

## Tools

Python · pandas · NumPy · Matplotlib · Seaborn · Jupyter Notebook

## Author

**Mubarak Sharif**, Data Analyst
