# Does the national method explain 234,000 homes?

18 December 2026. The four councils’ current figures give **233,772 homes over 30 years** before rounding to thousands. This independently supports the scale of [WECA’s draft minimum, aim 1](https://www.westofengland-ca.gov.uk/wp-content/uploads/2026/12/2026.11.30-FINAL-Aims-and-Objectives.pdf#page=5). The difference is about 228 homes over the whole period. No source reviewed confirms WECA used these inputs or this rounding rule. Keep the published floor of 234,000 for testing.

## Reproduce the calculation

Use [NPPF Annex D, paragraphs 2 to 7](https://www.gov.uk/guidance/national-planning-policy-framework-annex-d-housing-calculations-and-supply) for each local authority. Take 0.8% of the latest dwelling stock. Where the five-year mean workplace affordability ratio exceeds five, multiply by one plus 0.95 times the excess divided by five. Sum after adjusting each council separately. A regional average would lose the link between local stock and affordability.

| Council and ONS code | Dwellings on 31 March 2025 | Median workplace ratios, 2021 through 2025 | Mean | Annual need, displayed to two decimals |
| --- | ---: | --- | ---: | ---: |
| Bath and North East Somerset E06000022 | 86,296 | 12.27, 11.63, 11.30, 10.98, 10.38 | 11.312 | 1,518.31 |
| Bristol E06000023 | 209,460 | 9.66, 9.44, 9.29, 8.49, 8.33 | 9.042 | 2,962.57 |
| North Somerset E06000024 | 103,542 | 10.75, 10.17, 10.17, 8.78, 9.04 | 9.782 | 1,580.95 |
| South Gloucestershire E06000025 | 129,333 | 9.07, 8.87, 8.40, 8.32, 8.04 | 8.540 | 1,730.58 |

For Bristol, 209,460 × 0.008 × (1 + 0.95 × (9.042 − 5) ÷ 5) gives 2,962.5687264. Across all four, 7,792.40579072 × 30 gives 233,772.17. The [Joint Committee](meetings/spatial.md) approved a 30-year period. Applying a fixed annual need illustrates the scale across that period. These figures predict neither annual completions nor the future path of prices and earnings.

An independent second calculation checked both workbooks. Rounding each council to a whole home first gives 7,793 a year and 233,790 over 30 years. Using the published two-decimal ONS averages instead gives 7,791.19 a year and 233,736 over 30 years before council rounding. Each result rounds to 234,000 to the nearest thousand. This precision check does not explain the [earlier Growth Strategy’s 7,750](assumptions.md). Recover the original dated inputs for each strategy before attributing the difference to a change in need.

## How to use the result

[Planning guidance, paragraphs 011 to 013](https://www.gov.uk/guidance/housing-and-economic-development-needs-assessments) covers past delivery, the plan period and joint calculations. [HO1 and HO2](https://www.gov.uk/guidance/national-planning-policy-framework-chapter-6-delivering-a-sufficient-supply-of-homes-ho1-13) distinguish assessed need from the distribution of requirements. Use these four rows as a check on the regional starting point. Test alternative locations for meeting the need. Do not lock the shares to the rows.

Count any transfer from Bristol to a neighbour once within the region. Adding Bristol’s earlier unmet need to the four-council total risks counting the same households twice. Establish periods, overlap, separate external requests and specialist needs before any addition. Keep the [14-year supply comparison](housing.md) separate. Subtracting those schedules from a 30-year need would manufacture a shortfall.

Reopen the calculation when Table 125 or the ratios change, or when WECA releases the [commissioned assessment](studies.md). Compare the actual input vintage, geography, horizon, rounding and any policy uplift. A different source series or a decision to exceed the minimum would defeat the inference of a simple rounded national figure.

## Source versions

- Ministry of Housing, Communities and Local Government, [Table 125, 21 May 2026](https://assets.publishing.service.gov.uk/media/6a0dcbf65c3c79da61662e39/LiveTable125.ods), LT_125_unrounded, AB377 to AB380, provisional 2025 estimates. Check the [release history](https://www.gov.uk/government/statistical-data-sets/live-tables-on-dwelling-stock-including-vacants) for table-specific updates. SHA-256 `8bf5ca0244e68d8cf8096e200535035fb02fada1802717327f933015c50c41b2`.
- Office for National Statistics, [house price to workplace-based earnings, 26 March 2026](https://www.ons.gov.uk/peoplepopulationandcommunity/housing/datasets/ratioofhousepricetoworkplacebasedearningslowerquartileandmedian), sheet 5c, codes in C272 to C275, ratios in AC to AG, published means in AH. SHA-256 `585bc98112e801fc3dd45dbc5238d05c6507d4e48dc3ec3afab4867eded1c2f4`. Contains public sector information licensed under the [Open Government Licence v3.0](https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/).
