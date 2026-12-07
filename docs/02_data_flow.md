# Data Flow

Read from the Power Query and DAX inside UK_Train_Rides.pbix, plus the SQL Server script `sql/01_star_schema_constraints.sql`. There is no notebook: the cleaning is Power Query, and the keys and relationships are set in SQL Server.

```
railway.csv  (18 columns, 31,653 rows)
   |
   v  Power Query (Power BI Desktop)
   |  1. Promote headers, set column types
   |  2. Reason for Delay: blank -> "No Disruption"
   |  3. Build the dimension queries
   |     (8 value dims + a station staging query)
   |  4. Fact: merge dimensions back by value,
   |     keep the keys, drop the text columns
   v
SQL Server (sql/01_star_schema_constraints.sql)
   |  Fact and 12 Dim tables: key and date columns typed,
   |  12 primary keys, 12 foreign keys from Fact
   v
Data model in the .pbix: Fact + 10 dimensions + 3 DAX date tables (Dim date is related to Fact)
   |
   v  DAX measures (table "Measures (2)")
   |
   v
Dashboard, 5 pages
   |
   v
Final report and presentation
```

## Processes
| Step | Input | Output |
|------|-------|--------|
| Load and type | railway.csv | typed table |
| Label blanks | Reason for Delay | "No Disruption" for on-time trips |
| Build dimensions | typed table | 8 value dimensions with keys, 2 station dimensions (10 in total) |
| Build Fact | typed table + dimension keys | Fact, 31,653 rows, 18 columns |
| Schema constraints | Fact + 12 Dim tables (SQL Server) | INT and DATE key columns, 12 primary keys, 12 foreign keys from Fact |
| Date tables | Fact dates | Dim date (DAX, related to Fact on Date of Journey), Dim Date Journey, Dim Date Purchase (DAX) |
| Measures | model | 15 DAX measures |
| Visualise | model | 5 pages |

Not found in the .pbix: delay-reason label merging, derived columns, and a forecast. The model has no forecast table or measure. The May 2024 forecast is delivered as a separate file instead: data/forecast_may_2024.csv, rebuilt from railway.csv by data/forecast_may_2024.py and described in data/forecast_may_2024_method.md.
