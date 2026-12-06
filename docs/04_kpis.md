# KPIs

DRAFT. Values computed from railway.csv (journeys 1 Jan to 30 Apr 2024).

| KPI | Definition | Value |
|-----|-----------|-------|
| Total Tickets | count of tickets | 31,653 |
| Total Revenue | sum of Price | £741,921 |
| AVG Ticket price | Revenue / tickets | £23.44 |
| On-Time Rate % | On-Time Trips / Total Trips | 86.8% (27,481) |
| Delay Rate | Delayed / Total Trips | 7.2% (2,292) |
| Cancelled share | Cancelled / Total Trips | 5.9% (1,880) |
| Refund requests | tickets with Refund = Yes | 1,118 = £38,702 (5.2% of revenue) |
| First Class share | revenue / tickets | 20.1% of revenue, 9.7% of tickets |

Targets: the pbix sets a 5% delay-rate target (Delay Target Gap). Other targets: TO BE SET BY TEAM.

## DAX measures in the pbix (table "Measures (2)")
| Measure | DAX |
|---------|-----|
| Total Revenue | SUM(Fact[Price]) |
| Total Tickets | COUNTROWS(Fact) |
| Total Trips | COUNTROWS(Fact) |
| AVG Ticket price | AVERAGE(Fact[Price]) |
| Total Revenue All | CALCULATE(SUM(Fact[Price]), ALL(Fact)) |
| Delay Trips | COUNTROWS(Fact) where Journey Status = "Delayed" |
| Cancelled Trips | COUNTROWS(Fact) where Journey Status = "Cancelled" |
| On-Time Trips | COUNTROWS(Fact) where Journey Status = "On Time" |
| Delay Rate | DIVIDE([Delay Trips], [Total Tickets]) |
| On-Time Rate % | DIVIDE([On-Time Trips], [Total Tickets], 0) |
| Delay Reason Share % | DIVIDE([Delay Trips], Delay Trips with ALL of Dim Delay Reason) |
| Avg Delay Minutes | average of DATEDIFF(Arrival Time, Actual Arrival Time, MINUTE) over Delayed trips with an actual arrival time |
| Revenue Lost to Delay | Total Revenue where Journey Status = "Delayed" (cancelled trips are not included) |
| Delay Target Gap | [Delay Rate] - 0.05, so the delay target is 5% |
| Revenue by journe Date | uses table "Role Playing Dim", which is missing from the model |
