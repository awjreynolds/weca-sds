# How a longer journey turns 56% into 80%

19 December 2026. The [Transport Vision, pp. 12 and 23](https://www.westofengland-ca.gov.uk/wp-content/uploads/2023/07/WE4924-Transport-Vision-for-web_v4.pdf#page=23) reports half of residents within 30 minutes of a major employment centre by public transport. Its ambition is 80%. Keep the **30 minutes** fixed. On one historical network, allowing 45 minutes produces a figure which rounds to 80%, without a single improvement to services.

The following independent test uses the Department for Transport’s 2019 model. It cannot verify or refute WECA’s 50%. The model covers residents aged 16 to 74 and includes walking. A large employment centre means a small statistical area with at least 5,000 jobs. WECA’s published measures on these pages do not identify the same population, qualifying centres, source year or a specific deadline for 80%.

## Keep North Somerset in the calculation

[Four-council data](job-access.csv). Each percentage covers residents able to reach at least one qualifying centre. Times describe the morning peak. A centre might lie beyond a council boundary.

| Home council | Residents aged 16 to 74 | Within 30 minutes | Within 45 minutes | Within 60 minutes |
| --- | ---: | ---: | ---: | ---: |
| Bath and North East Somerset | 143,332 | 57.30% | 75.07% | 86.12% |
| Bristol | 349,168 | 86.06% | 100.00% | 100.00% |
| North Somerset | 151,389 | 4.15% | 23.45% | 77.70% |
| South Gloucestershire | 205,642 | 41.72% | 90.49% | 96.33% |
| Four councils | 849,531 | 55.88% | 79.85% | 92.79% |

Change one assumption at a time.

- **Boundary.** At 30 minutes the model gives 474,689 of 849,531. Removing North Somerset would take out 6,280 people in reach and 151,389 from the population. The figure rises to 468,409 ÷ 698,142 = 67.09%. Report all four councils in the SDS comparison. Preserve a different original programme boundary when checking its own result.
- **Time.** Allow 45 minutes for the same four councils. The model now counts 678,340 people, 203,651 more than before. The unrounded share is still below 80% and the journey limit is wrong for the Vision. North Somerset reaches only 23.45% on this test.
- **Destination.** At 30 minutes, 98.60% in North Somerset could reach a centre with 500 to 4,999 jobs. Only 4.15% could reach one with at least 5,000. These groups of destinations differ. Do not add the percentages. In an [independent centres future](../FUTURES.md), access to suitable local jobs might improve without a centre crossing 5,000 jobs. Conversely, a centre passing that threshold might change the indicator without shortening a journey.
- **Purpose.** [Vision p. 30](https://www.westofengland-ca.gov.uk/wp-content/uploads/2023/07/WE4924-Transport-Vision-for-web_v4.pdf#page=30) refers separately to access to Bristol city centre. Reaching any large employment centre and reaching one specific centre answer different questions. The [Census flows](commuting.md) also describe workplaces rather than journey times.

## What an officer should require

Before using 50% as a starting point, the transport lead needs the original run, year, population, map of centres, timetable, treatment of walking and waiting, and target date. First reproduce the published result using its own geography. Then report the four-council version separately. Keep the same population definition, window and destination rule across all [five alternatives](baseline.md). Report who moves into or out of reach. Test a fixed set of centres and then allow jobs to relocate. This separates a change in the network from a change in the location of work.

At each proposed opening, repeat with actual service hours, walking and wheeling routes, fares and return trips. Check existing and displaced residents as well as newcomers. A high morning result cannot settle the [last journey home](first-occupation.md), affordability or access to a suitable job. Withhold any claim of success if definitions change, a scheduled connection fails or the source run is missing.

## Reproduce both calculations

1. Use the [revised DfT tables](https://www.gov.uk/government/statistical-data-sets/journey-time-statistics-data-tables-jts) and [method, employment centres and service users](https://www.gov.uk/government/publications/journey-time-statistics-guidance/journey-time-statistics-notes-and-definitions-2019). The model uses a Tuesday in October 2019, 7am to 10am, and job counts by Lower-layer Super Output Area (LSOA). These are small statistical areas. No current door-to-door survey follows from the results.
2. Open [JTS0401 by council](https://assets.publishing.service.gov.uk/media/61efcf168fa8f5058bc04b03/jts0401.ods), sheet 2019_REVISED. Select LA_Code E06000022 through E06000025 at rows 328, 330, 333 and 336. Use Empl_pop and the underlying 5000EmpPT30pct and 5000EmpPT45pct cells, fields Emp004, Emp307 and Emp308. Multiply each percentage by its population and divide by 100. Sum people before dividing by the regional population. The extract retains six decimal places. Apply rounding only for display.
3. The council workbook’s metadata rows 9 to 11 explain a correction for transposed columns on 25 January 2022. Its field list jumps from Emp236 to Emp310. Check the headers on data rows 6 and 7 against the field definitions in [JTS0501 by neighbourhood](https://assets.publishing.service.gov.uk/media/61efd12de90e070372b3aa4d/jts0501.ods), revised 8 December 2021. In its 2019_REVISED sheet group the same codes by LA_Code and repeat the weighted calculation using Empl_pop. Check distinct LSOA_code counts of 115, 263, 135 and 165. All 678 rows reconcile to the four populations. All six percentage fields in the extract reproduce the council counts to the nearest person. These are two aggregations of one model. A different reader repeated the council calculation.

Source copies checked on 19 December 2026. JTS0401 SHA-256 `8ff0b7c69cf960fcc6f46af512ad8b2b6afb1bc18d6e15b47fe94f0b04e67acd`. JTS0501 SHA-256 `553f764f1b16aa0416ede94deebb11be5bd3fb0c375ef6608a48bddb2eeca01c`. Contains public sector information licensed under the [Open Government Licence v3.0](https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/).
