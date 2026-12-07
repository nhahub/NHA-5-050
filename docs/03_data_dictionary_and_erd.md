# Data Dictionary and ERD

DRAFT. Read from UK_Train_Rides.pbix (model, Power Query, DAX) and checked against railway.csv.

## Raw columns (railway.csv)
| Column | Type | Notes |
|--------|------|-------|
| Transaction ID | text | Unique ticket id |
| Date of Purchase / Time of Purchase | date / time | Purchases 2023-12-08 to 2024-04-30 |
| Purchase Type | text | Online, Station |
| Payment Method | text | Contactless, Credit Card, Debit Card |
| Railcard | text | Adult, Disabled, Senior, or the text "None" (20,918 tickets) |
| Ticket Class | text | Standard, First Class |
| Ticket Type | text | Advance, Off-Peak, Anytime |
| Price | whole number (GBP) | 1 to 267, mean 23.44 |
| Departure Station / Arrival Destination | text | 12 stations |
| Date of Journey | date | 2024-01-01 to 2024-04-30 |
| Departure Time / Arrival Time | time | Scheduled |
| Actual Arrival Time | time | Blank for the 1,880 cancelled journeys |
| Journey Status | text | On Time 27,481, Delayed 2,292, Cancelled 1,880 |
| Reason for Delay | text | Blank for 27,481 on-time trips (becomes "No Disruption"). 8 raw spellings |
| Refund Request | text | Yes 1,118, No 30,535 |

## Model tables (Power BI)
| Table | Type | Columns |
|-----|-----|-----|
| Fact | Fact, 31,653 rows | Transaction ID, Date of Purchase, Time of Purchase, Price, Date of Journey, Departure Time, Arrival Time, Actual Arrival Time, and 10 keys |
| Dim PurchaseType | Dimension, 2 rows | Purchase Type, Purchase Type Key |
| Dim Payment Method | 3 rows | Payment Method, Payment Method Key |
| Dim Railcard | 4 rows | Railcard, Railcard Key |
| Dim Ticket Class | 2 rows | Ticket Class, Ticket Class Key |
| Dim Ticket Type | 3 rows | Ticket Type, Ticket Type Key |
| Dim Journey Status | 3 rows | Journey Status, Journey Status Key |
| Dim Delay Reason | 9 rows | Reason for Delay, Delay Reason Key |
| Dim Refund | 2 rows | Refund Request, Refund Key |
| Dim Departure Station | 12 rows | Departure Station Name, Departure Station Key |
| Dim Arrival Station | 12 rows | Arrival Station Name, Arrival Station Key |
| Dim Date Journey | DAX date table, 731 days | Date, Year, Month, Month Name, Quarter (2023-01-01 to 2024-12-31) |
| Dim Date Purchase | DAX date table, 122 days | Date, Year, Month, Month Name, Quarter (2023-12-01 to 2024-03-31) |
| Dim date | DAX date table, 128 dates | Date, Year (2023-12-08 to 2024-04-30). Added 2 Dec; related to Fact on Date of Journey. |
| Measures (2) | Measures only | 15 DAX measures |

Fact keys: Purchase Type Key, Payment Method Key, Railcard Key, Ticket Class Key, Ticket Type Key, Journey Status Key, Delay Reason Key, Refund Key, Departure Station Key, Arrival Station Key. Keys are 1, 2, 3... in order of first appearance in the file.

Dim Delay Reason values: No Disruption, Signal Failure (two spellings), Technical Issue, Weather, Weather Conditions, Staffing, Staff Shortage, Traffic. These are not merged.

## ERD (star schema)
11 relationships, all many-to-one from Fact, single direction, active:
```
Dim Departure Station --+
Dim Arrival Station ----+
Dim PurchaseType -------+
Dim Payment Method -----+
Dim Railcard -----------+----> Fact (1 row per ticket)
Dim Ticket Class -------+
Dim Ticket Type --------+
Dim Journey Status -----+
Dim Delay Reason -------+
Dim Refund -------------+
Dim date ---------------+  (on Fact[Date of Journey])

Dim Date Journey, Dim Date Purchase: no relationship found in the model
```

## Issues found in the model (for the team to check)
1. The 2 Dec version adds a third date table, Dim date (Date, Year; 128 dates, 2023-12-08 to 2024-04-30), related to Fact on Date of Journey. The four Year slicers now bind to Dim date, so Year does filter the report. Dim Date Journey and Dim Date Purchase are still unrelated and still filter nothing. Dim date holds 7 dates in Dec 2023 where Fact has no journeys, so picking 2023 gives empty visuals.
2. Dim Date Purchase ends 2024-03-31 but purchases run to 2024-04-30.
3. The measure "Revenue by journe Date" refers to a table "Role Playing Dim" that is not in the model, so it cannot work. The older README and data_model.md also mention it.
4. The 8 delay-reason spellings are not merged, so the dashboard splits Weather in two.
5. The Fact table drops the station name text. Stations are read through the two station dimensions.

## Official field descriptions (course data dictionary)
- Railcard holders get 1/3 off. Advance tickets are 1/2 off and bought at least a day ahead. Off-Peak tickets are 1/4 off and must be used outside peak hours (weekdays 6-8am and 4-6pm). Anytime tickets are full price.
- Arrival Time and Actual Arrival Time can be on the day after departure.
- Reason for Delay applies to delays and cancellations.
