# Data Flow

DRAFT. Read from the Power Query and DAX inside UK_Train_Rides.pbix. The team confirms everything is done in the .pbix with no separate notebook.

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
Data model: Fact + 10 dimensions + 3 DAX date tables (Dim date is related to Fact)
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
| Date tables | Fact dates | Dim date (DAX, related to Fact on Date of Journey), Dim Date Journey, Dim Date Purchase (DAX) |
| Measures | model | 15 DAX measures |
| Visualise | model | 5 pages |

Not found in the .pbix: delay-reason label merging, derived columns, and a forecast. The model has no forecast table or measure. The May 2024 forecast is delivered as a separate file instead: data/forecast_may_2024.csv, rebuilt from railway.csv by data/forecast_may_2024.py and described in data/forecast_may_2024_method.md.
