# Which transport emissions count?

19 December 2026. The four councils’ 2024 greenhouse gas data support WECA’s figures of 44% for transport and a 9% fall in transport emissions since 2015. These figures exclude outbound flights. A separate regional audit includes flights. Its council totals add to 1,310 kilotonnes more than its regional figure, exactly the size of its aviation estimate. Use the regional figures with their stated boundaries. Hold the audit’s North Somerset total and derived rates open.

## Repeat the official calculation

The [integrated impact assessment scoping report, December 2026, §§4.1.5–9, PDF pp. 37–38](https://www.westofengland-ca.gov.uk/wp-content/uploads/2026/12/WECA-SDS-IIA-Scoping-Report-01122026-v2.0.pdf#page=37) describes territorial greenhouse gas emissions. Figures below are kilotonnes of carbon dioxide equivalent (ktCO₂e). Use the [four councils and selected years](carbon.csv). Recalculate before rounding.

| Test | Calculation from the 2026 release | Result |
| --- | --- | ---: |
| 2024 transport share | 2,115.17 ÷ 4,823.54 | 43.85% |
| 2024 domestic share | 1,187.57 ÷ 4,823.54 | 24.62% |
| Transport change, 2015 to 2024 | (2,115.17 ÷ 2,332.08 − 1) × 100 | −9.30% |
| All gases, 2005 to 2023 | (4,936.77 ÷ 10,055.56 − 1) × 100 | −50.91% |
| All gases, 2005 to 2024 | (4,823.54 ÷ 10,055.56 − 1) × 100 | −52.03% |

Paragraph 4.1.5 describes a 52% fall to 2023 and mentions carbon dioxide. Figure 4-1 labels greenhouse gases through 2024. Two explanations survive. The 2025 release gives a 51.92% fall in all gases through 2023. The revised 2026 release gives 52.03% through 2024. Carbon dioxide alone fell 46.70% through 2023 on the latest series. Ask which release and gas selection underlie the text before changing the end year. Do not splice releases.

The [DESNZ release notes](https://www.gov.uk/government/statistics/uk-local-authority-and-regional-greenhouse-gas-emissions-statistics-2005-to-2024/2005-to-2024-uk-local-and-regional-greenhouse-gas-emissions-statistical-release-web-accessible) and [technical report, section 8](https://www.gov.uk/government/statistics/uk-local-authority-and-regional-greenhouse-gas-emissions-statistics-2005-to-2024/2005-to-2024-uk-local-and-regional-greenhouse-gas-emissions-technical-report-web-accessible) explain the boundary. Road emissions follow traffic, including through journeys. The inventory allocates electricity for road vehicles to other sectors and excludes major aviation and shipping sources. Airport support vehicles and flights have different treatment. A motorist crossing a council boundary does not generate two whole trips.

## The aviation check

The [Strategic Economic Audit, March 2026, PDF pp. 98–100, Tables 12 and 13](https://tbebathandsomerset.co.uk/wp-content/uploads/2026/03/Strategic-Economic-Audit-of-West-of-England.pdf#page=98) estimates 1,310 ktCO₂e from outbound flights in 2022 and places this under North Somerset. The following checks use the audit’s own rounded numbers.

- The regional total of 6,394 and transport total of 3,455 already include flights. Subtract 1,310 from both to recover 5,084 and 2,145. The transport share changes from 42.19% excluding flights to 54.04% including them. This comparison covers a single year and a particular rule for attributing flights.
- The text gives 53%. Roads sum to 464 + 726 + 882 = 2,072. Roads plus flights give 3,382 ÷ 6,394 = 52.89%. Including diesel rail and other transport adds 33 + 40, giving 54.04%. Simple rounding of the two published totals does not explain the difference. Ask which modes the authors counted.
- Table 12’s council totals are 1,570, 717, 1,660 and 3,757. They sum to 7,704. North Somerset’s sector rows sum to 2,446. Subtracting the other three councils from 6,394 gives 2,447. A one-unit difference fits rounding. An extra 1,310 suggests the flight estimate entered the North Somerset total twice. Check the underlying workbook before correcting the total, per-person or per-area figures. The regional sector rows sum to 6,393, within one of the printed regional total.

The audit cites DESNZ 2025. To test the source year, sum the same four council codes for calendar 2022 in three official releases.

| Release and original data | All gases | Transport | North Somerset, all gases |
| --- | ---: | ---: | ---: |
| [2024, through 2022](https://assets.publishing.service.gov.uk/media/667ad86497ea0c79abfe4bfd/2005-2022-local-authority-ghg-emissions-csv-dataset.csv) | 5,083.917 | 2,145.447 | 1,136.548 |
| [2025, through 2023](https://assets.publishing.service.gov.uk/media/68653c7ee6c3cc924228943f/2005-23-uk-local-authority-ghg-emissions-CSV-dataset.csv) | 5,056.099 | 2,153.369 | 1,140.380 |
| [2026, through 2024](https://assets.publishing.service.gov.uk/media/6a3bacc9d52550a19950f2f5/2005-24-local-authority-ghg-emissions-csv-dataset.csv) | 5,132.871 | 2,150.386 | 1,151.828 |

Only the 2024 release reproduces both inferred totals at whole-unit precision. Adding 1,310 once to its North Somerset estimate gives 2,446.548. Adding the same amount again gives 3,756.548, which rounds to the printed 3,757. This reproduces the discrepancy without proving its cause. The authors’ calculations and any adjustments still need verification.

## What would change a regional choice?

The [scoping questions, PDF pp. 43–44](https://www.westofengland-ca.gov.uk/wp-content/uploads/2026/12/WECA-SDS-IIA-Scoping-Report-01122026-v2.0.pdf#page=43) cover airport access and emissions. Test a Bristol to North Somerset service under fixed airport demand first. Then change airport demand alone. Distinguish journeys by residents, workers and passengers, traffic displaced elsewhere and any additional flying attributed to the proposal. A busier service might reduce road emissions even as total emissions rise. Keep airport operations, surface access and outbound flights separate. No comparable annual flight series or causal estimate follows from the 2022 audit.

## Reproduction record

For each release filter Local Authority Code to E06000022 through E06000025 and select Calendar Year. Sum Territorial emissions (kt CO2e) across all gases and sectors including signed land-use values. Filter LA GHG Sector to Transport or Domestic for each sector calculation. For the separate CO₂ check filter Greenhouse gas to CO2. The local authority influence column measures a narrower scope.

SHA-256 in table order, retrieved 19 December 2026. The extracts contain public sector information licensed under the [Open Government Licence v3.0](https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/).

- 2024 release `11390473edec15cbfb489dfbe54b9c3fd3d29fa18ec610f160b2a37d298afa98`
- 2025 release `b531f88a5fd086373c92eec62dceab368a0421c7e47ae281f1c6d9f3b48eab5d`
- 2026 release `debf2a261aa78dca9e8a32abb90630ac153679cc19ebbd3ed2612e65c8a9af7c`
