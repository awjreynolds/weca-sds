# How far does a 30-minute GP test hide gaps in access?

19 December 2026. In North Somerset the Department for Transport’s 2019 model put 52.3% of households within 15 minutes of a GP by public transport or walking. By car the figure was 94.5%. At 30 minutes the shares were 93.1% and 100%. A 30-minute test alone hides the gap at 15 minutes. Neither figure identifies individual households or their car access.

These historical results test the choice of measure. They give no assurance about services today or at first occupation. No journey limit has been adopted here.

## Compare the same service across four councils

Use the [source rows and calculations](service-access.csv). Each share describes the relevant population within reach of at least one destination. The model uses a Tuesday morning in October, between 7am and 10am. Start points approximate neighbourhoods. They do not locate individual homes.

| Council | GP within 15 minutes by public transport or walking | GP within 15 minutes by car | GP within 30 minutes by public transport or walking | GP within 30 minutes by car |
| --- | ---: | ---: | ---: | ---: |
| Bath and North East Somerset | 71.4% | 99.9% | 97.4% | 100.0% |
| Bristol | 81.2% | 100.0% | 100.0% | 100.0% |
| North Somerset | 52.3% | 94.5% | 93.1% | 100.0% |
| South Gloucestershire | 65.2% | 98.0% | 97.9% | 100.0% |

In North Somerset, the gap between modes falls from **42.2 percentage points to 6.9** as the time limit doubles. B&NES leads South Gloucestershire at 15 minutes by public transport or walking. South Gloucestershire edges ahead at 30 minutes. The small difference at 30 minutes deserves little weight. Model assumptions or changes to one service might reverse the result.

| Council | Primary school within 15 minutes by public transport or walking | Food store within 15 minutes by public transport or walking | Newer public transport score for healthcare |
| --- | ---: | ---: | ---: |
| Bath and North East Somerset | 92.7% | 89.0% | 61.98 |
| Bristol | 98.0% | 99.6% | 74.34 |
| North Somerset | 85.2% | 86.1% | 51.21 |
| South Gloucestershire | 92.7% | 91.2% | 57.45 |

The first two columns use 2019 data. The primary school measure covers children aged 5 to 10. Food stores and GPs use estimated households. Do not combine those populations or assume households reaching a food store also reach the GP. Neither measure establishes a school place, a GP accepting patients or an affordable trip.

The last column comes from the [2025 connectivity workbook](https://assets.publishing.service.gov.uk/media/68c966fc07d9e92bc5517b80/connectivity_metrics_2025.ods), LAD sheet, rows 18, 38, 198 and 250. Match names under LAD22NM to the four council codes and read Healthcare (public transport). The workbook labels the period as the last quarter of 2024. The [method](https://connectivity-tool-lite.dft.gov.uk/help/understand-the-data) combines several source dates and assumes timetables run as planned. [DfT’s interpretation guide](https://connectivity-tool-lite.dft.gov.uk/help/interpreting-connectivity-scores) explains the relative 0 to 100 scale. North Somerset’s 51.21 is neither a percentage nor minutes. Compare places within the same mode and purpose. It gives no trend from 52.3%.

## Test access before relying on a location

For each future, compare a household with the same needs in the reference, at any temporary move and at first occupation. Include existing residents sharing the service. Check travel both ways to a provider with capacity at the required time. Test a missed connection, step-free access, the last return, out-of-pocket cost and any gap before permanent provision opens. Compare [the late-shift test](first-occupation.md), [fares](travel-cost.md) and [vehicle availability by tenure](equity.md). A council average cannot establish the effect on a displaced household.

The transport lead should repeat the calculation at smaller origins with current services, including cross-boundary destinations. The service lead should verify opening dates, staffed capacity and who qualifies. An unavailable return or a full service defeats an access claim for the affected group. Keep the result unknown where provider or timetable evidence is missing. Compare alternative locations or a funded interim service before crediting the benefit.

## Repeat the historical calculation

Use the [DfT data tables](https://www.gov.uk/government/statistical-data-sets/journey-time-statistics-data-tables-jts), [2019 definitions](https://www.gov.uk/government/publications/journey-time-statistics-guidance/journey-time-statistics-notes-and-definitions-2019) and [decision on the series](https://www.gov.uk/government/statistics/journey-time-statistics-user-engagement-exercise-summary-of-responses/journey-times-statistics-user-engagement-exercise-summary-of-responses). In each 2019 sheet filter LA_Code to E06000022 through E06000025. Use the underlying cells rather than the rounded display. For GPs subtract GPPT15pct from GPCar15pct and repeat with the 30-minute fields. For North Somerset, 94.474 minus 52.290 gives 42.184 percentage points. The extract rounds shares and minutes to three decimals and users to whole units. Use the workbook for further calculations.

| Original file | Sheet rows in council order | SHA-256 |
| --- | --- | --- |
| [Primary schools JTS0402](https://assets.publishing.service.gov.uk/media/6182731de90e07197a68c429/jts0402.ods) | 328, 330, 333, 336 | `45f6e7a3ae3f5a3cba7f388122d6140f70be3975edb896f9c954771da40e956b` |
| [GPs JTS0405](https://assets.publishing.service.gov.uk/media/6182731dd3bf7f56080b1cc5/jts0405.ods) | 329, 331, 334, 337 | `836e5cc898b91eef20f6cd377fe1876f6da2d321858556fa76c74f04223b0055` |
| [Food stores JTS0407](https://assets.publishing.service.gov.uk/media/6182731ee90e07197c0c2c62/jts0407.ods) | 328, 330, 333, 336 | `fea409605d522f6dfd8ab17cf7ba8e3cd2f702dd5caa9279826e5f62a59fe689` |
| [Connectivity metrics 2025](https://www.gov.uk/government/publications/transport-connectivity-metric) | 18, 38, 198, 250 | `4f6589aeb3b3f51a26dae6d9d27c45188c36512a3dc052d848b4dc665cb16476` |

Checked on 19 December 2026. Contains public sector information licensed under the [Open Government Licence v3.0](https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/).
