# Requirements: UK Train Rides Analytics

DRAFT. Based on the team's proposal and README. Owners and dates are left for the team leader.

## Business goal
Give the railway operator's decision makers one view of revenue, ticket demand and punctuality, and an estimate for next month.

## Stakeholders
- Operator decision makers (revenue, operations, station managers): users of the dashboard.
- Project team: builds and delivers it. Roles: TO BE FILLED BY TEAM LEADER.

## Functional requirements
| ID | Requirement | Source |
|----|-------------|--------|
| FR-1 | Clean the 31,653-row ticket dataset: set column types, label blank delay reasons, standardise the delay-reason spellings (not yet done in the pbix), validate | Proposal obj. 1 |
| FR-2 | Answer the agreed analysis questions (revenue, punctuality, refunds) from the data | Proposal obj. 2 |
| FR-3 | Forecast May 2024 rides per day, revenue per day, demand per ticket class | Proposal obj. 3 |
| FR-4 | Star-schema model (built in Power Query inside the pbix) with DAX measures (revenue, tickets, on-time rate, delay rate, cancellations, revenue lost to delay) | Proposal phase 3, pbix |
| FR-5 | Five dashboard pages: Home, Executive Overview, Operations Analytics, Station Insights, Delay Solutions | pbix |
| FR-6 | Slicers for year, ticket class, purchase type, journey status, station | Proposal success criteria |
| FR-7 | Show counts next to rates so small stations do not mislead | Proposal risks |
| FR-8 | Final report, presentation and GitHub repository | Proposal obj. 5 |

## Non-functional requirements
- Reproducible: cleaning and modelling are Power Query steps inside the pbix. The data source path is local (`D:\UK Train Rides\railway.csv`).
- Transparent method: the cleaning and modelling steps are documented and limitations are stated.
- Data limited to journeys 1 Jan to 30 Apr 2024. No live feeds.

## Out of scope
Live data, real-time monitoring, price optimisation, forecasts beyond one month.

## Acceptance criteria
- Cleaned data: no duplicates, no invalid values, consistent labels.
- Every analysis question answered by a visual or a documented figure.
- If a forecast is delivered: monthly total within +/-5% on the April back-test.
- Dashboard filters work for the five slicers.
