# UK Train Rides — Power BI Analytics Project

An end-to-end analytics project on **31,653 UK railway ticket transactions** (journeys 1 Jan – 30 Apr 2024): data cleaning, a star-schema data model with DAX measures, a 4-page Power BI dashboard, and a **May 2024 demand and revenue forecast**.

> **Business goal:** help the operator's decision makers understand revenue, ticket demand and punctuality, and plan for next month.

## Key findings

| | |
|---|---|
| **Revenue / tickets** | £741,921 from 31,653 tickets · average ticket £23.44 |
| **Ticket class** | First Class is 9.7% of tickets but **20.1% of revenue** |
| **Top station** | London Kings Cross earns 26.9% of revenue (£199,650) |
| **Punctuality** | 86.8% on time · 7.2% delayed · 5.9% cancelled |
| **Problem spot** | Liverpool Lime Street has only 75.1% on-time trips; the Liverpool Lime Street → London Euston route is **80% disrupted** (1,097 tickets) |
| **Main delay cause** | Weather (40% of delays), then Technical Issue and Signal Failure |
| **Refunds** | 1,118 refund requests = £38,702 (5.2% of revenue) |
| **May 2024 forecast** | **≈ 8,112 rides · ≈ £190,134 revenue** (Standard ≈ 7,324 rides, First Class ≈ 788 rides) |

All 17 analysis questions with their answers are in [`analysis/analysis_questions.md`](analysis/analysis_questions.md).

## Dashboard (Power BI)

Four pages — **Home**, **Executive Overview**, **Operations Analytics**, **Station Insights** — with slicers for year, ticket class, purchase type, journey status and stations.
Details: [`dashboard/README.md`](dashboard/README.md) · Data model and DAX measures: [`docs/data_model.md`](docs/data_model.md).

| Home | Executive Overview |
|---|---|
| ![Home](dashboard/screenshots/01_home.png) | ![Executive Overview](dashboard/screenshots/02_executive_overview.png) |
| **Operations Analytics** | **Station Insights** |
| ![Operations Analytics](dashboard/screenshots/03_operations_analytics.png) | ![Station Insights](dashboard/screenshots/04_station_insights.png) |

## Forecast (Week 2 task)

Predicts **rides per day, revenue per day and demand per ticket class for May 2024**.
Method: weekday averages on normal days plus an explicit treatment of the low 1st/2nd-of-month values seen in the data. It was **back-tested** by training on Jan–Mar and predicting April: the monthly total was within **1.1%** and the average daily error was 19 rides (a flat-average benchmark: 26).
Output: [`data/forecast_may_2024.csv`](data/forecast_may_2024.csv). Limitations (only 4 months of history, no yearly seasonality) are listed at the end of the notebook.

## Repository structure

```
UK-Train-Rides/
├── README.md                          project documentation (this file)
├── proposal/                          project proposal (.md and .docx)
├── presentation/                      final PowerPoint presentation
├── dashboard/
│   ├── railway.pbix                   Power BI report (model + DAX + 4 pages)
│   ├── README.md                      page-by-page description
│   └── screenshots/                   dashboard page images
├── data/
│   ├── railway.csv                    raw dataset
│   ├── railway_cleaned.csv            cleaned dataset (output of notebook 01)
│   └── forecast_may_2024.csv          daily forecast for May 2024 (output of notebook 02)
├── analysis/
│   ├── 01_data_preprocessing.ipynb    Week 1 · cleaning notebook
│   ├── 02_forecast_may_2024.ipynb     Week 2 · forecast notebook
│   ├── analysis_questions.md          Week 2 · analysis questions and answers
│   ├── figures/                       charts exported from the notebooks
│   └── src/                           .py sources of the notebooks
└── docs/data_model.md                 star schema and measures
```

## Dataset

| Column group | Columns |
|---|---|
| Purchase | Transaction ID, Date / Time of Purchase, Purchase Type (Online / Station), Payment Method, Railcard, Ticket Class, Ticket Type, Price (£) |
| Journey | Departure Station, Arrival Destination, Date of Journey, Departure Time, Arrival Time, Actual Arrival Time |
| Outcome | Journey Status (On Time / Delayed / Cancelled), Reason for Delay, Refund Request |

## Data cleaning summary

* No duplicate rows or transaction IDs; no invalid prices or impossible journeys.
* **Reason for Delay** had 8 spellings of 5 causes (e.g. *Signal failure* / *Signal Failure*, *Staff Shortage* / *Staffing*, *Weather Conditions* / *Weather*) → standardised.
* Structural blanks given explicit labels: Railcard → `None`, Reason for Delay → `No Delay`; Actual Arrival Time stays empty for cancelled trips.
* Derived columns: delay minutes, journey month, day name, route, purchase lead days.

Full steps and validation checks: [`analysis/01_data_preprocessing.ipynb`](analysis/01_data_preprocessing.ipynb).

## How to run

1. **Dashboard:** open `dashboard/railway.pbix` in Power BI Desktop.
2. **Notebooks:** `pip install pandas numpy matplotlib jupyter`, then open the notebooks from the `analysis/` folder (they read `../data/`). Run 01 first, then 02.

## Tools

Power BI Desktop (Power Query, DAX, data model) · Python (pandas, matplotlib) for the preprocessing notebook and forecast · GitHub.

## Author

**DEPI Final Project**

Team:

* Mohamed Hassan Elsayed Elazab (Team Leader)
* Mohamed Ali
* Hosam Shehata
