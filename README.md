<h1 align="center">🚖 My Uber Drives 2016</h1>
<p align="center"><b>Exploratory Data Analysis of 1,150 Uber trips</b><br>When, where, why and how far: answered with Python.</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/pandas-150458?style=for-the-badge&logo=pandas&logoColor=white" alt="pandas">
  <img src="https://img.shields.io/badge/Seaborn-0F766E?style=for-the-badge" alt="Seaborn">
  <img src="https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white" alt="Jupyter">
</p>

<p align="center">
  <img src="images/screenshot.png" alt="Uber Drives 2016 dashboard" width="900">
</p>

---

## 📌 Overview

This project explores one driver's Uber trip log for 2016. The raw file had a summary row, a duplicate and impossible zero-time trips, so the notebook first **cleans the data**, then adds new features (month, weekday, distance bucket, round trip, speed) and finally answers basic business questions with charts.

## 🎯 At a Glance

| 🚗 Trips | 🛣️ Total Miles | 📏 Mean / Median | 🏁 Longest Trip | 🔁 Round Trips |
| :---: | :---: | :---: | :---: | :---: |
| **1,150** | **12,119.8** | **10.54 / 6.0 mi** | **310.3 mi** | **284 (24.7%)** |

## 🔍 Key Findings

- 💼 **Business dominates:** 1,073 Business trips vs 77 Personal (93%).
- 🤝 **Top purposes:** Meeting (186), Meal/Entertain (160), Errand/Supplies (128), Customer Visit (101).
- 📍 **Cary is the hub:** 201 trips start there and 202 end there. About 13% of start places were never recorded (`Unknown Location`).
- 🛠️ **Karachi, fixed:** the raw file spelled it two ways (`Kar?chi` and `Karachi`), merged, so Karachi has 30 starts and 27 stops.
- 🛠️ **Rawalpindi, fixed:** the raw file spelled it two ways (`R?walpindi` and `Rawalpindi`), merged, so Rawalpindi has 16 starts and 18 stops.
- 📅 **December is the busiest month** (146 trips), **September the quietest** (34).
- 🗓️ **Friday is the busiest weekday** (205 trips); the busiest hour is **15:00** (97 trips).
- 📏 **Most trips are short:** 836 trips (72.7%) are under 10 miles, only 26 are above 50 miles.
- 🔁 **About 1 in 4 trips is a round trip** (same start and stop).

## 🧹 Data Cleaning

| # | Problem found | Fix |
| :---: | --- | --- |
| 1 | `Totals` summary row (12,204.7 miles) at the end of the file | Removed, it would have nearly doubled total distance |
| 2 | 1 duplicate trip (28 Jun 2016, Durham to Cary, 9.9 mi) | Removed |
| 3 | 4 trips with equal start and end time but non-zero distance | Removed by condition, not by row position |
| 4 | Karachi spelled two ways in the raw file (`Kar?chi` and `Karachi`) | Merged into `Karachi`, 30 starts and 27 stops in the cleaned data |
| 5 | Rawalpindi spelled two ways in the raw file (`R?walpindi` and `Rawalpindi`) | Merged into `Rawalpindi`, 16 starts and 18 stops in the cleaned data |

Column names were cleaned (`*` removed) and dates converted to datetime. `PURPOSE` is missing in 498 trips (43.3%); these were **kept** because the trip itself is real.

**Raw:** 1,156 rows × 7 columns → **Cleaned:** 1,150 rows × 15 columns

<details>
<summary><b>⚠️ Limitations (click to expand)</b></summary>

<br>

- **Speed** is reported but not used as a headline: a few very short trips show unrealistic speeds because duration was recorded in whole minutes.
- **Day / Night** uses `start hour >= 18` as night, so trips between 00:00 and 05:59 are counted as "Day Ride". Treat that split as a rough indicator.
- Missing `PURPOSE` and start places mean those findings describe recorded trips only.

</details>

<details>
<summary><b>📋 Dataset columns (click to expand)</b></summary>

<br>

| Column | Description |
| --- | --- |
| START_DATE / END_DATE | Trip start and end date-time |
| CATEGORY | Business or Personal |
| START / STOP | Start and stop place |
| MILES | Trip distance in miles |
| PURPOSE | Purpose of the trip |

Added in the cleaned file: `MONTH`, `MILES_BUCKET`, `DAY_NIGHT`, `DAY`, `ROUND_TRIP`, `DURATION_HRS`, `SPEED_KMH`, `HOUR`.

</details>

## 📂 Repository Structure

```
Uber-Drives-2016-EDA/
├── Uber_Drivers_EDA.ipynb           # full analysis: cleaning, charts, findings
├── My_Uber_Drives_-_2016.csv        # raw dataset as received
├── My_Uber_Drives_2016_Cleaned.csv  # cleaned dataset (1,150 trips)
├── images/
│   └── screenshot.png               # dashboard preview
├── requirements.txt
└── README.md
```

## ▶️ How to Run

```bash
git clone https://github.com/Mubarak-Sharif/Uber-Drives-2016-EDA.git
cd Uber-Drives-2016-EDA
pip install -r requirements.txt
jupyter notebook Uber_Drivers_EDA.ipynb
```

Then choose **Kernel → Restart & Run All**. The notebook reads the raw CSV and saves the cleaned one.

## 🛠️ Tools Used

Python · pandas · NumPy · Matplotlib · Seaborn · Jupyter Notebook

---

## 👤 Author

**Mubarak Sharif**  
Data Analyst | Power BI • SQL • Excel • Python

🔗 [LinkedIn](https://www.linkedin.com/in/mubarak-sharif) • 💻 [GitHub](https://github.com/Mubarak-Sharif)
