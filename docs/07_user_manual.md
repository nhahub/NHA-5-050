# User Manual: UK Train Rides Dashboard

DRAFT. Page content follows the team README. Pages and fields checked against the pbix file; visuals not rendered.

## Open
Open the .pbix file in Power BI Desktop, or the published report link if the team publishes one.

## Pages
- **Home**: total tickets, total revenue, average ticket price, on-time rate. Start here.
- **Executive Overview**: revenue, tickets, average price and on-time rate, a revenue-by-class pie and a class-by-station table.
- **Operations Analytics**: on-time, delayed and cancelled trips, delay causes.
- **Station Insights**: revenue and punctuality per station and route.
- **Delay Solutions**: delay trips and delay rate by departure station, reason and ticket class, with revenue lost to delay (delayed trips only) and the gap to a 5% delay-rate target.

## Filters
Use the slicers: year, ticket class, purchase type, journey status, station. Click a value to filter, click again to clear. Ctrl+click picks several. Year reads from Dim date, which is related to the journey date. It offers 2023 and 2024; there are no journeys in 2023, so that year shows empty visuals.

## Reading the numbers
- On-Time Rate = on-time trips / all trips in the current filter.
- Small stations (for example Edinburgh Waverley, 51 tickets) can give extreme percentages. Check the count beside the rate.
- Data covers journeys 1 Jan to 30 Apr 2024.
