# UK Train Rides — Power BI Analytics Project

An end-to-end analytics project on **31,653 UK railway ticket transactions** (journeys 1 Jan – 30 Apr 2024): data cleaning, a star-schema data model with DAX measures, and a 5-page Power BI dashboard.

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

## Dashboard (Power BI)

Five pages — **Home**, **Executive Overview**, **Operations Analytics**, **Station Insights**, **Delay Solutions** — with slicers for year, ticket class, purchase type, journey status and stations.
Data model and DAX measures: [`data_model.md`](data_model.md).

## Repository structure

```
.
├── README.md                          project documentation (this file)
├── Proposal_UK_Train_Rides.docx       project proposal
├── UK_Train_Rides_Presentation.pptx   final presentation
├── UK_Train_Rides_Infographic.png     project infographic (DEPI template)
├── UK_Train_Rides_Docs.pdf            project documentation (requirements, data flow, ERD,
│                                      dictionary, KPIs, analysis questions, test plan, manual)
├── data_model.md                      star schema and measures
├── sql/01_star_schema_constraints.sql star schema in SQL Server: column types, primary and foreign keys
├── UK_Train_Rides.pbix                Power BI report (Power Query, model, DAX, 5 pages)
├── railway.csv                        raw dataset
└── docs/                              the documentation set as separate files
```

## Dataset

| Column group | Columns |
|---|---|
| Purchase | Transaction ID, Date / Time of Purchase, Purchase Type (Online / Station), Payment Method, Railcard, Ticket Class, Ticket Type, Price (£) |
| Journey | Departure Station, Arrival Destination, Date of Journey, Departure Time, Arrival Time, Actual Arrival Time |
| Outcome | Journey Status (On Time / Delayed / Cancelled), Reason for Delay, Refund Request |

## Data cleaning and modelling (Power Query in the .pbix, schema in SQL Server)

* Source: `railway.csv`, 18 columns, 31,653 rows, no duplicate rows.
* Column types set (text, date, time, whole number for Price).
* Blank **Reason for Delay** (27,481 on-time journeys) replaced with `No Disruption`. Railcard uses the text `None` for no railcard.
* Star schema built in Power Query: eight value dimensions plus two station dimensions (Departure, Arrival), each created with distinct values and an index key, then merged into the **Fact** table, which keeps only Price, dates and times, the transaction ID and the 10 keys.
* The schema is then enforced in SQL Server by `sql/01_star_schema_constraints.sql` (T-SQL, database `railway`): it casts the Fact key and date columns to INT and DATE, adds a primary key to each of the twelve dimension tables, and creates the twelve foreign keys from Fact to those dimensions. It builds the model; it contains no analytics queries.
* Calendar tables (`Dim date`, `Dim Date Journey`, `Dim Date Purchase`) are DAX tables. Only `Dim date` is related to the fact table (on Date of Journey), and the Year slicers use it; the other two filter nothing.
* Known issue: the 8 delay-reason spellings are **not** merged in the model (Weather vs Weather Conditions, Staffing vs Staff Shortage, Signal Failure written two ways), so Dim Delay Reason has 9 values instead of 6. The team should decide whether to merge them before delivery.

## How to run

Open `UK_Train_Rides.pbix` in Power BI Desktop. It reads `railway.csv` from a local path (`D:\UK Train Rides\railway.csv`), so after download change the data source path (Transform data > Data source settings) to the copy of `railway.csv` in this repository. No notebooks exist: all cleaning is in Power Query, and the schema keys and relationships are in `sql/01_star_schema_constraints.sql`, which runs on SQL Server.

## Tools

Power BI Desktop (Power Query, DAX, data model) · GitHub.

## Author

**DEPI Final Project**

Team:

* Mohamed Hassan Elsayed Elazab (Team Leader)
* Mohamed Ali
* Hosam Shehata
