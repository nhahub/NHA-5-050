# Data Model and Measures

The Power BI file (`UK_Train_Rides.pbix`) uses a **star schema**: one fact table of ticket transactions and ten dimension tables, all built in Power Query. Two calendar tables are DAX tables and are **not** related to the fact table.

## Tables

| Table | Type | Contains |
|-------|------|----------|
| `Fact` | Fact, 31,653 rows | Price, purchase and journey dates and times, actual arrival time, Transaction ID, and 10 dimension keys |
| `Dim Departure Station` | Dimension, 12 rows | Departure Station Name + key |
| `Dim Arrival Station` | Dimension, 12 rows | Arrival Station Name + key |
| `Dim PurchaseType` | Dimension, 2 rows | Online, Station |
| `Dim Payment Method` | Dimension, 3 rows | Contactless, Credit Card, Debit Card |
| `Dim Railcard` | Dimension, 4 rows | None, Adult, Disabled, Senior |
| `Dim Ticket Class` | Dimension, 2 rows | Standard, First Class |
| `Dim Ticket Type` | Dimension, 3 rows | Advance, Off-Peak, Anytime |
| `Dim Journey Status` | Dimension, 3 rows | On Time, Delayed, Cancelled |
| `Dim Delay Reason` | Dimension, 9 rows | Weather, Weather Conditions, Technical Issue, Signal Failure (two spellings), Staffing, Staff Shortage, Traffic, No Disruption |
| `Dim Refund` | Dimension, 2 rows | Refund Request Yes / No |
| `Dim Date Journey` | DAX calendar, 731 days | 2023-01-01 to 2024-12-31: Date, Year, Month, Month Name, Quarter |
| `Dim Date Purchase` | DAX calendar, 122 days | 2023-12-01 to 2024-03-31: Date, Year, Month, Month Name, Quarter |
| `Dim date` | DAX date table, 128 dates | 2023-12-08 to 2024-04-30: Date, Year. Added in the 2 Dec version, related to `Fact` on `Date of Journey`; the Year slicers use it |
| `Measures (2)` | Measures only | Holds all 15 DAX measures (no data) |

## Relationships

Eleven relationships, all many-to-one from `Fact` to a dimension, single direction, active: the eight value dimensions, `Dim Departure Station`, `Dim Arrival Station`, and `Dim date` on `Fact[Date of Journey]` = `Dim date[Date]`. `Dim Date Journey` and `Dim Date Purchase` have no relationship to `Fact`, so they do not filter the report. `Dim date` does, and the four Year slicers are bound to it.

## DAX measures (table `Measures (2)`)

| Measure | What it does |
|---------|--------------|
| Total Revenue | Sum of `Fact[Price]` |
| Total Revenue All | Total revenue of the whole dataset (`ALL(Fact)`) |
| Total Tickets | Count of rows in the current filter |
| Total Trips | Count of rows in the current filter |
| AVG Ticket price | Average of `Fact[Price]` |
| On-Time Trips | Trips with status On Time |
| Delay Trips | Trips with status Delayed |
| Cancelled Trips | Trips with status Cancelled |
| On-Time Rate % | On-Time Trips ÷ Total Tickets |
| Delay Rate | Delay Trips ÷ Total Tickets |
| Delay Reason Share % | Delay Trips ÷ all delay trips, ignoring the Delay Reason filter |
| Avg Delay Minutes | Average of Actual Arrival Time − Arrival Time, in minutes, over delayed trips with an actual arrival time |
| Revenue Lost to Delay | Revenue of delayed trips (cancelled trips are not included) |
| Delay Target Gap | Delay Rate − 0.05 (the model assumes a 5% delay target) |
| Revenue by journe Date | Refers to a table "Role Playing Dim" that is not in the model, so it does not evaluate |

## Data preparation

Cleaning is done in **Power Query inside the pbix**; there are no notebooks.

1. `railway.csv` loaded, headers promoted, column types set (text, date, time, whole number for Price).
2. Blank `Reason for Delay` (27,481 on-time journeys) labelled `No Disruption`.
3. Eight value dimension queries built (pick column, remove duplicates, add an index key); one station query staged and copied to Departure and Arrival.
4. Each dimension merged back into the `Fact` query by value; the fact keeps the keys and drops the text columns.

## Known issues in the model (for the team to decide before delivery)

1. The 8 delay-reason spellings are not merged, so `Dim Delay Reason` has 9 values instead of 6 and the dashboard splits Weather and Signal Failure.
2. `Dim Date Journey` and `Dim Date Purchase` have no relationship to `Fact`, so they filter nothing. The Year slicers do not use them: since the 2 Dec version they use `Dim date`, which is related on `Date of Journey`. `Dim date` also carries 7 dates in Dec 2023 with no journeys, so selecting 2023 shows empty visuals.
3. `Revenue by journe Date` points at a missing `Role Playing Dim` table and cannot work.
4. `Dim Date Purchase` ends 2024-03-31, but purchases run to 2024-04-30.
