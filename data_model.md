# Data Model & Measures

The Power BI file (`dashboard/railway.pbix`) uses a **star schema**: one fact table of ticket transactions surrounded by dimension tables.

## Tables

| Table | Type | Contains |
|-------|------|----------|
| `Fact` | Fact | One row per ticket (31,653): price, journey dates and times, status, and the keys/columns used by the dimensions |
| `Dim Station` | Dimension | Departure Station, Arrival Destination |
| `Dim Ticket Class` | Dimension | Standard, First Class |
| `Dim Ticket Type` | Dimension | Advance, Off-Peak, Anytime |
| `Dim PurchaseType` | Dimension | Online, Station |
| `Dim Payment Method` | Dimension | Credit Card, Contactless, Debit Card |
| `Dim Railcard` | Dimension | None, Adult, Disabled, Senior |
| `Dim Journey Status` | Dimension | On Time, Delayed, Cancelled |
| `Dim Delay Reason` | Dimension | Weather, Technical Issue, Signal Failure, Staffing, Traffic, No Delay |
| `Dim Refund` | Dimension | Refund Request Yes / No |
| `Role Playing Dim` | Date dimension | Calendar (Year slicer) used for journey and purchase dates |
| `Measures (2)` | Measures table | Holds all DAX measures (no data) |

## DAX measures

| Measure | Meaning | Used on |
|---------|---------|---------|
| Total Tickets | Number of tickets sold | Home, Executive Overview |
| Total Trips | Number of trips (rows) in the current filter | Operations Analytics, Station Insights |
| Total Revenue | Sum of ticket price in the current filter | Executive Overview, Operations, Station Insights |
| Total Revenue All | Total revenue of the whole dataset | Home |
| AVG Ticket price | Average ticket price | Home, Executive Overview, Station Insights |
| On-Time Trips | Trips with status On Time | Operations Analytics |
| Delay Trips | Trips with status Delayed | Operations Analytics, Station Insights |
| Cancelled Trips | Trips with status Cancelled | All analysis pages |
| On-Time Rate % | On-Time Trips ÷ total trips | Home, Executive Overview, Station Insights |
| Delay Rate | Delay Trips ÷ total trips | Operations Analytics |

## Data preparation

Cleaning is documented step by step in [`analysis/01_data_preprocessing.ipynb`](../analysis/01_data_preprocessing.ipynb):
label standardisation (8 delay-reason spellings → 5 causes), explicit labels for structural blanks, validation checks, and derived columns.
The cleaned file is `data/railway_cleaned.csv`.
