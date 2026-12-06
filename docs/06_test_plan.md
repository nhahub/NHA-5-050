# Test Plan

DRAFT. Tester names and dates: TO BE FILLED BY TEAM.

## Data tests
| ID | Test | Expected |
|----|------|----------|
| T-1 | Row count raw csv vs Fact | 31,653 both |
| T-2 | Duplicate Transaction IDs | 0 |
| T-3 | Delay-reason labels in Dim Delay Reason | 5 causes plus No Disruption. Currently fails: 9 values, spellings not merged |
| T-4 | Reason present only when status is Delayed or Cancelled | 4,172 rows. Check: 2,292 + 1,880 |
| T-5 | Actual Arrival Time blank only when Cancelled | 1,880 |
| T-6 | Price range | 1 to 267, no zero or negative |
| T-7 | Journey dates | 1 Jan to 30 Apr 2024 |

## Model tests
| ID | Test | Expected |
|----|------|----------|
| T-8 | Total Revenue measure | £741,921 |
| T-9 | Total Tickets measure | 31,653 |
| T-10 | On-Time Rate % | 86.8% |
| T-11 | Dim table totals sum to Fact totals | match |

## Dashboard tests
| ID | Test | Expected |
|----|------|----------|
| T-11c | Fact has a relationship to each date table; Year slicer changes the totals | yes. Currently no relationship found |
| T-11d | Every measure evaluates without error | yes. "Revenue by journe Date" refers to a missing table |
| T-12 | Each slicer (year, class, purchase type, status, station) filters all pages | cards and visuals update |
| T-13 | Clear all slicers | totals return to T-8 to T-10 |
| T-14 | Every analysis question has a visual or figure | yes |
| T-15 | Page navigation Home to each of the 5 pages, including Delay Solutions | works |


Results column: to be filled after running tests on the pbix.
