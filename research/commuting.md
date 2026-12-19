# Where did residents report working?

19 December 2026. A comparison between Bath and North East Somerset (B&NES) and Bristol changes direction when workplaces outside the four councils count. B&NES appears to have the higher share working locally if only the four councils count. Bristol has the higher share when all reported UK workplace destinations count. Use the wider denominator to test [independent employment centres](../FUTURES.md). A council boundary still tells us little about access to a particular town.

## Repeat the test with all destinations

These figures cover usual residents aged 16 and over in employment with a UK workplace in Census 2021 category 3. Both comparisons start with residents of the same councils. The first excludes people working beyond the four councils. Local means the workplace and home share a council.

| Home council | Work locally | Work in four councils | Work elsewhere in UK | All category 3 | Local share among four | Local share among all UK destinations |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| B&NES | 29,279 | 37,104 | 6,535 | 43,639 | 78.9% | 67.1% |
| Bristol | 83,959 | 111,233 | 6,453 | 117,686 | 75.5% | 71.3% |
| North Somerset | 35,554 | 49,633 | 5,219 | 54,852 | 71.6% | 64.8% |
| South Gloucestershire | 40,341 | 68,621 | 5,679 | 74,300 | 58.8% | 54.3% |
| Four origins | 189,133 | 266,591 | 23,886 | 290,477 | 70.9% | 65.1% |

[WECA’s A4 outline business case, February 2024, §2.3.90 and Table 2-2, PDF pp. 49–50](https://www.westofengland-ca.gov.uk/wp-content/uploads/2024/03/Bath-to-Bristol-Strategic-Corridor-OBC-final.pdf#page=49) shows the 16 internal flows. Every cell matches the [Census file](https://www.nomisweb.co.uk/output/census/2021/odwp01ew.zip) under the filter below. The table answers a question about links within the area. The other 23,886 people matter for a question about how dependent each council is on jobs elsewhere.

| Residence | Work in B&NES | Work in Bristol | Work in North Somerset | Work in South Gloucestershire |
| --- | ---: | ---: | ---: | ---: |
| B&NES | 29,279 | 4,569 | 853 | 2,403 |
| Bristol | 3,753 | 83,959 | 5,011 | 18,510 |
| North Somerset | 898 | 9,534 | 35,554 | 3,647 |
| South Gloucestershire | 3,874 | 22,358 | 2,048 | 40,341 |

Bristol draws 36,461 residents from the other three councils, including 22,358 from South Gloucestershire. In the reverse direction, 18,510 Bristol residents recorded a workplace in South Gloucestershire. Both flows affect service design. Netting one against the other would conceal demand in each direction. Neither count establishes a journey on the A4, a time of day or a number of seats.

## Reproduce the counts

1. From the [Nomis workplace release](https://www.nomisweb.co.uk/sources/census_2021_od), open ODWP01EW, released 26 October 2023. Use the lower tier file ODWP01EW_LTLA.csv and its metadata. Filter the first column to E06000022, E06000023, E06000024 and E06000025. The [derived table](commuting.csv) retains council codes and separates other destinations.
2. Select place of work indicator 3. Group the final Count column by residence and workplace codes. Keep destinations outside the four councils. For B&NES divide 29,279 by 37,104 for the first comparison and by 43,639 for the second. Across four origins, 189,133 stayed in their home council and 77,458 worked in another of the four. Adding 23,886 elsewhere gives 290,477.
3. Keep 286,965 people working mainly at home or with no fixed place (code 1) separate. These records use residence codes for the destination and would inflate local counts. Code 2 includes 1,200 offshore or overseas workers. Exclude code −8, which lies outside the applicable population. Check the [ONS definitions and pandemic limitations](https://www.ons.gov.uk/peoplepopulationandcommunity/populationandmigration/populationestimates/methodologies/userguidetocensus2021origindestinationdataenglandandwales#4-origin-destination-workplace-data). The [Census bulletin](https://www.ons.gov.uk/peoplepopulationandcommunity/populationandmigration/populationestimates/bulletins/origindestinationdataenglandandwales/census2021#origin-destination-workplace-data) explains the separate flow map.

Census Day fell on 21 March 2021 during restrictions. The counts describe people, not trips. Compare a current workplace and attendance survey for Weston, the Somer Valley and Yate with the [jobs forecasts](employment.md). The regional transport and economics leads should keep external destinations, distinguish homeworking from mobile work, check access for the same households and test withdrawal of a major employer. A higher local share following a rise in homeworking alone would not demonstrate a gain from a new centre.

Downloaded 19 December 2026. SHA-256 for ODWP01EW is `9e32ababfd9f77e353411d399e463f812942440df115a2d6c296c74dbeea70d7`. The A4 report matches `aa8862489137bc48eee8cdc9ec6fae69fc0249ba68c8ffd1467666d015fc1ed5`. Contains Office for National Statistics data, Crown copyright, under the [Open Government Licence v3.0](https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/).
