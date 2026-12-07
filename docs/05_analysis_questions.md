# Analysis Questions

DRAFT. The 17 questions below are the ones the proposal sets out. All figures were computed from railway.csv.

## Revenue
1. Total revenue and tickets? £741,921 from 31,653 tickets.
2. Revenue by month? Jan £199,618 (8,111 tickets), Feb £159,374 (7,644), Mar £195,147 (8,117), Apr £187,782 (7,781).
3. Which station earns most? London Kings Cross, £199,650 (26.9%).
4. Revenue by ticket class? Standard £592,522 (28,595 tickets, avg £20.72). First Class £149,399 (3,058 tickets, avg £48.86).
5. Revenue by ticket type? Advance £309,274, Off-Peak £223,338, Anytime £209,309.
6. Online vs station? Online £382,754 (18,521 tickets), Station £359,167 (13,132).
7. Payment methods? Credit Card £469,511, Contactless £219,444, Debit Card £52,966.
8. Railcards? 20,918 tickets have no railcard. Adult £86,330, Disabled £52,278, Senior £29,616 revenue.
9. Busiest hours? Departures at 18:00 (3,113 tickets) and 06:00 (3,112), then 17:00 and 07:00.

## Punctuality
10. Overall? 86.8% on time, 7.2% delayed, 5.9% cancelled.
11. Main cause of delay (spellings merged here; the pbix shows them split)? Weather, 927 of 2,292 delays (40.4%), then Technical Issue 472, Signal Failure 451, Staffing 355, Traffic 87.
12. Main cause of cancellation? Signal Failure 519, Staffing 454, Weather 445, Technical Issue 235, Traffic 227.
13. Worst stations? Liverpool Lime Street 75.1% on time. Edinburgh Waverley has 0% but only 51 tickets, so show counts.
14. Worst route? Liverpool Lime Street to London Euston: 80.1% of its 1,097 tickets were delayed or cancelled (780 delayed, 99 cancelled).

## Refunds
15. How many requests? 1,118 (3.5% of tickets), £38,702.
16. Linked to disruption? All refund requests are on delayed (546) or cancelled (572) journeys. None on on-time journeys.

## Forecast
17. May 2024 demand and revenue? 8,112 rides and £190,260 expected revenue, 7,324 Standard and 788 First Class. Daily detail in data/forecast_may_2024.csv (method in data/forecast_may_2024_method.md). The pbix itself has no forecast table or measure.
