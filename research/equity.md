# Who risks losing the journey home?

19 December 2026. Test displaced renters even where most households have a vehicle. South Gloucestershire had the lowest share without a car or van across the four councils, 12.3% on Census Day. Among households renting socially there, the share reached 36.3%. A move closer to a frequent daytime service might still cost a worker the last bus home. A move within walking distance of work might remove the need for a bus altogether. Check both possibilities before applying the [group loss test](assessment.md#when-to-return-no-preference).

## Households with no car or van on 21 March 2021

Each cell gives households without a car or van divided by all households in the column's group. The first column of figures uses TS045. The tenure columns use a direct cross-tabulation from RM131. Regional percentages use summed counts.

| Council and Census code | All households | Social rented | Private rented or living rent free | Owned, including shared ownership |
| --- | ---: | ---: | ---: | ---: |
| Bath and North East Somerset E06000022 | 15,796 / 79,250 (19.9%) | 5,114 / 11,363 (45.0%) | 4,987 / 15,363 (32.5%) | 5,695 / 52,523 (10.8%) |
| Bristol E06000023 | 50,141 / 191,640 (26.2%) | 17,543 / 35,879 (48.9%) | 18,604 / 50,682 (36.7%) | 13,998 / 105,080 (13.3%) |
| North Somerset E06000024 | 14,156 / 94,648 (15.0%) | 3,911 / 8,714 (44.9%) | 4,015 / 17,472 (23.0%) | 6,230 / 68,462 (9.1%) |
| South Gloucestershire E06000025 | 14,585 / 118,101 (12.3%) | 4,627 / 12,737 (36.3%) | 3,152 / 18,638 (16.9%) | 6,806 / 86,722 (7.8%) |
| Four councils | 94,678 / 483,639 (19.6%) | 31,195 / 68,693 (45.4%) | 30,758 / 102,155 (30.1%) | 32,729 / 312,787 (10.5%) |

The higher social renting rate alone misses a large group. In Bristol and North Somerset the private rented or rent-free category includes more households without a vehicle than the social rented category. RM131 does not separate private tenants from people living rent free. Keep owners in scope too.

[ONS counts vehicles available to household members](https://www.ons.gov.uk/census/census2021dictionary/variablesbytopic/housingvariablescensus2021/numberofcarsorvans), including a lodger's car or a temporarily broken van. A household vehicle gives no assurance of a lift after midnight. A household without one might walk, cycle or have excellent public transport. These estimates exclude communal establishments and say nothing about a particular resident's disability, earnings, shift, tenancy security or ability to drive. Do not apply council percentages to a development, route or future population. The number facing displacement and losing access is unknown.

## Test an actual change against the reference

Take the [Monday 23 November 2026 Bristol shift](first-occupation.md#same-shift-from-bath-and-yate). Suppose a renter who walks home safely in Bristol in the reference has to move near Yate Shopping Centre. Keep the job and 23:50 release fixed. The outward Y1 works under the example's assumptions. The final Y1 leaves C11 at release, ten minutes before the worker reaches the stop. This identifies a failed connection. Evidence of a later reachable boarding point or an accessible staff shuttle might restore the return. Neither the move nor a loss for any observed worker follows from the timetable.

For each future the housing and equalities leads should compare the same group at origin, temporary accommodation and destination, including moves across council boundaries. Use public aggregate evidence of homes lost, replacement tenures, rents, rehousing destinations and dates. Distinguish moves expected anyway from extra moves attributable to the proposal. Where destinations lack evidence, test plausible alternatives separately and retain unknown outcomes. Count each household once per period, including movers who leave the study area. Show incoming residents separately.

At displacement, first occupation and each service change, the transport lead should check both directions, safe accessible paths, shift overruns, care cover, fares and capacity. Report households losing a previously usable return over all households in the group needing the journey. Show gains, existing gaps and unknowns separately. Compare weekly money left after housing, travel and care in common prices. A cheaper rent leaves a missed return unresolved. Require an operator, funding, start date and accessible replacement through the gap before crediting a remedy. Keep [preference open](assessment.md#when-to-return-no-preference) where the evidence fails to resolve a material loss.

## Reproduce the counts

Checked 19 December 2026. Use the four lower-tier codes above.

- [Nomis Census 2021 bulk release](https://www.nomisweb.co.uk/census/2021/bulk), [TS045 archive](https://www.nomisweb.co.uk/output/census/2021/census2021-ts045.zip), version 2, 6 January 2023. Read columns E and D of `census2021-ts045-ltla.csv`. Categories E to H sum to D in each row. CSV SHA-256 `096a6daa70a935822c30bcb596f3386d405d461a119cac256303b730a6ecd8f0`.
- [ONS RM131 version 1](https://www.ons.gov.uk/datasets/RM131/editions/2021/versions/1), 25 April 2023, [CSV](https://download.ons.gov.uk/downloads/datasets/RM131/editions/2021/versions/1.csv). Sum Observation across all three categories for the number of residents aged 17 or over (0, 1, 2). Use tenure 2 for social renting, 3 for private renting or rent free, and 0 plus 1 for ownership. Divide vehicle code 0 by codes 0, 1 and 2 combined. All rows containing code −8 contribute zero here. CSV SHA-256 `2ad618243c6be913048b6784515456ebe38ff8cb72651a38750cec086111eb75`.

RM131 totals 94,682 without a car or van out of 483,635 households. Compared with TS045, Bristol adds four to the numerator. The denominators differ by −1 in Bath and North East Somerset, +1 in Bristol and −4 in South Gloucestershire. [Census disclosure controls](https://www.nomisweb.co.uk/sources/census_2021st_bulk) allow small differences between tables. Keep each table's own denominators.
