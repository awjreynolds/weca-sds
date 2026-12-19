# Does the national method explain 234,000 homes?

19 December 2026. The four councils’ current figures give **233,772 homes over 30 years** before rounding to thousands. This independently supports the scale of [WECA’s draft minimum, aim 1](https://www.westofengland-ca.gov.uk/wp-content/uploads/2026/12/2026.11.30-FINAL-Aims-and-Objectives.pdf#page=5). The difference is about 228 homes over the whole period. No source reviewed confirms WECA used these inputs or this rounding rule. Keep the published floor of 234,000 for testing.

## Reproduce the calculation

Use [NPPF Annex D, paragraphs 2 to 7](https://www.gov.uk/guidance/national-planning-policy-framework-annex-d-housing-calculations-and-supply) for each local authority. Take 0.8% of the latest dwelling stock. Where the five-year mean workplace affordability ratio exceeds five, multiply by one plus 0.95 times the excess divided by five. Sum after adjusting each council separately. A regional average would lose the link between local stock and affordability.

| Council and ONS code | Dwellings on 31 March 2025 | Median workplace ratios, 2021 through 2025 | Mean | Annual need, displayed to two decimals |
| --- | ---: | --- | ---: | ---: |
| Bath and North East Somerset E06000022 | 86,296 | 12.27, 11.63, 11.30, 10.98, 10.38 | 11.312 | 1,518.31 |
| Bristol E06000023 | 209,460 | 9.66, 9.44, 9.29, 8.49, 8.33 | 9.042 | 2,962.57 |
| North Somerset E06000024 | 103,542 | 10.75, 10.17, 10.17, 8.78, 9.04 | 9.782 | 1,580.95 |
| South Gloucestershire E06000025 | 129,333 | 9.07, 8.87, 8.40, 8.32, 8.04 | 8.540 | 1,730.58 |

For Bristol, 209,460 × 0.008 × (1 + 0.95 × (9.042 − 5) ÷ 5) gives 2,962.5687264. Across all four, 7,792.40579072 × 30 gives 233,772.17. The [Joint Committee](meetings/spatial.md) approved a 30-year period. Applying a fixed annual need illustrates the scale across that period. These figures predict neither annual completions nor the future path of prices and earnings.

An independent second calculation checked both workbooks. Rounding each council to a whole home first gives 7,793 a year and 233,790 over 30 years. Using the published two-decimal ONS averages instead gives 7,791.19 a year and 233,736 over 30 years before council rounding. Each result rounds to 234,000 to the nearest thousand. Compare [the earlier 7,750](assumptions.md) with the dated inputs below before attributing the difference to a change in need.

## Why 7,750 appears in the earlier papers

The [September 2025 Growth Strategy, pp. 64–66](https://www.westofengland-ca.gov.uk/wp-content/uploads/2025/09/Growth-Strategy-Web.pdf#page=64) and the [27 March 2026 reply to question 92](meetings/passage-review.md#four-councils-and-a-housing-figure) refer to 7,750 homes a year. The reply explicitly includes North Somerset. Several sets of inputs give this headline if rounded to the nearest 50. Neither record gives that rule. A single rounded number cannot identify the source calculation.

The ministry published [indicative results in December 2024](https://www.gov.uk/government/consultations/proposed-reforms-to-the-national-planning-policy-framework-and-other-changes-to-the-planning-system). In the [original workbook](https://assets.publishing.service.gov.uk/media/675aaeca9f669f2e28ce2b91/lhn-outcome-of-the-new-method.ods), take sheet LHN_(values), column E, rows 32, 47, 162 and 203. Rows 15–19 describe the limitations and display precision. These are the new method results for the four councils in the order above.

| Input years | B&NES | Bristol | North Somerset | South Gloucestershire | Regional sum before display rounding |
| --- | ---: | ---: | ---: | ---: | ---: |
| Government’s December 2024 table | 1,471.25 | 2,986.33 | 1,592.79 | 1,701.88 | 7,752.25 |
| 2024 stock and 2020–24 ratios | 1,500.81 | 2,961.77 | 1,579.60 | 1,700.40 | 7,742.57 |
| 2024 stock and 2021–25 ratios | 1,509.94 | 2,944.68 | 1,567.74 | 1,706.60 | 7,728.95 |
| 2025 stock and 2021–25 ratios | 1,518.31 | 2,962.57 | 1,580.95 | 1,730.58 | 7,792.41 |

Only the first line comes directly from a national results table. The other three are independent calculations using the formula above. The ministry’s displayed whole figures add to 7,752. Its underlying cells give 7,752.24881968. Between the first and last lines the regional sum rises by 40.16 a year even as Bristol and North Somerset fall by 23.76 and 11.84 respectively. Fixing council shares to an earlier year would conceal these changes.

- Use the [ONS version history](https://www.ons.gov.uk/peoplepopulationandcommunity/housing/datasets/ratioofhousepricetoworkplacebasedearningslowerquartileandmedian/current). Dates beside old downloads show when newer files replaced them. For the December 2024 check use the file superseded on 24 March 2025, sheet 5c, AA272 to AE275, with 2023 stock of 85,151, 206,828, 101,923 and 125,958. All four results reproduce the ministry cells to six decimal places.
- For September 2025 use the 2020–24 ratios in AB272 to AF275 in the file superseded on 10 October 2025. The means are 11.242, 9.096, 9.858 and 8.508. The successor file superseded on 26 March 2026 gives the same inputs. Use 2024 stock of 85,820, 208,195, 102,677 and 127,541. Substituting the published two-decimal means gives 7,744.27. [North Somerset’s September 2025 assessment, figures 1 and 6, pp. 5 and 12](https://n-somerset.gov.uk/sites/default/files/2025-10/Local%20Housing%20Needs%20Assessment%20-%20Sept%202025.pdf#page=5) independently records 102,677, 9.86 and 1,580 a year.
- The 2025 ratios appeared one day before the 27 March 2026 meeting. The 2025 stock came later, on 21 May. Holding the ratios constant, the stock update alone adds 63.45 homes a year. Never assign May inputs to the March reply. The older ministry download now redirects to the latest file. We used Z, AA and AB on rows 377 to 380 of the May 2026 table for historical stocks. Revisions to earlier stock figures would change the reconstructions.

The evidence lead should compare the dated input files, price ratio precision, area and rounding in WECA’s own calculation. If a different method or uplift explains the published figure, replace this explanation. Keep the four council totals as a check on scale pending the commissioned assessment.

SHA-256 for the December 2024 workbook is `e05b05e5695fa82affcf2c4da2edc158b43d4eedb15ff91e7f27503a0ef5e5bb`. For ONS files in order of supersession the hashes are `9de7736f620bba0896216ca5954ae7b6cc50d80edbb2100367cd91496266b832`, `eac72019687de1bba9897d7fb600a8347430570c1dc8543815f03e121042dcfd` and `116608f918ca675fadfdcad9625ac371882be47100388b7c46c5550de8a099b2`.

## How to use the result

[Planning guidance, paragraphs 011 to 013](https://www.gov.uk/guidance/housing-and-economic-development-needs-assessments) covers past delivery, the plan period and joint calculations. [HO1 and HO2](https://www.gov.uk/guidance/national-planning-policy-framework-chapter-6-delivering-a-sufficient-supply-of-homes-ho1-13) distinguish assessed need from the distribution of requirements. Use these four rows as a check on the regional starting point. Test alternative locations for meeting the need. Do not lock the shares to the rows.

Count any transfer from Bristol to a neighbour once within the region. Adding Bristol’s earlier unmet need to the four-council total risks counting the same households twice. Establish periods, overlap, separate external requests and specialist needs before any addition. Keep the [14-year supply comparison](housing.md) separate. Subtracting those schedules from a 30-year need would manufacture a shortfall.

Reopen the calculation when Table 125 or the ratios change, or when WECA releases the [commissioned assessment](studies.md). Compare the actual input vintage, geography, horizon, rounding and any policy uplift. A different source series or a decision to exceed the minimum would defeat the inference of a simple rounded national figure.

## Source versions

- Ministry of Housing, Communities and Local Government, [Table 125, 21 May 2026](https://assets.publishing.service.gov.uk/media/6a0dcbf65c3c79da61662e39/LiveTable125.ods), LT_125_unrounded, AB377 to AB380, provisional 2025 estimates. Check the [release history](https://www.gov.uk/government/statistical-data-sets/live-tables-on-dwelling-stock-including-vacants) for table-specific updates. SHA-256 `8bf5ca0244e68d8cf8096e200535035fb02fada1802717327f933015c50c41b2`.
- Office for National Statistics, [house price to workplace-based earnings, 26 March 2026](https://www.ons.gov.uk/peoplepopulationandcommunity/housing/datasets/ratioofhousepricetoworkplacebasedearningslowerquartileandmedian), sheet 5c, codes in C272 to C275, ratios in AC to AG, published means in AH. SHA-256 `585bc98112e801fc3dd45dbc5238d05c6507d4e48dc3ec3afab4867eded1c2f4`. Contains public sector information licensed under the [Open Government Licence v3.0](https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/).
