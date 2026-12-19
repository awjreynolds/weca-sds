# Bristol’s morning peak in 2055

19 December 2026. Keep the 7,000 figure out of route capacity calculations. Steer’s central costing case requires space for 5,400 extra people entering Bristol city centre between 08.00 and 09.00. A busier working day brings the estimate close to 7,000. Neither figure specifies how many people would board a particular service.

## Which numbers match?

The [WECA comparisons and local search](assumptions.md) identify two claims. The National Infrastructure Commission’s archived evidence supports a plausible source for each. Neither match establishes which run WECA used.

| WECA, Transport Vision p. 30 | What the national evidence supports |
| --- | --- |
| More than 15,000 additional Bristol city centre jobs by 2055 | The Commission’s [employment annex](https://webarchive.nationalarchives.gov.uk/ukgwa/20250307174633id_/https://nic.org.uk/app/uploads/Employment-projections-and-Urban-Connectivity-PT-for-PUAs.xlsx), Data A6:B6 and A10:B10, gives 15,968 jobs rounded, 2018 to 2055. Documentation credits Steer. The sheet gives no scenario identifier. The connectivity and population columns use different measures and geographies. |
| 7,000 additional morning peak-hour journeys into Bristol by 2055 | Steer’s [main report](https://webarchive.nationalarchives.gov.uk/ukgwa/20250307172611id_/https://nic.org.uk/app/uploads/Urban-Transport-Main-Report-Steer.pdf#page=47), Figure 4.4, printed p. 32, puts the dotted peak-day bar for Bristol recovery scenario 3B slightly above 7,000. This is a visual estimate. The Commission’s [assessment](https://giia.net/wp-content/uploads/2026/02/Final-NIA-2-Full-Document-1.pdf#page=73), p. 73, gives 5,000 to 7,000 for the city centre. Figure 3.2 on p. 79 labels its axis in seats and its year as 2050. Endnote 251 points back to Steer, whose chart measures people in 2055. Keep the two labels separate. |

Steer estimates extra capacity beyond existing headroom to accommodate employment growth. Total new trips and the gap differ. In the [methodology](https://webarchive.nationalarchives.gov.uk/ukgwa/20250307173358id_/https://nic.org.uk/app/uploads/Urban-Transport-Research-Methodology-Steer.pdf), paragraphs 2.44 to 2.46 and footnote 18, a separate High Urban example holds commuting frequency steady. City centre employment rises from 77,099 to 101,869 before constraints. Steer estimates 12,281 extra trips, absorbs 1,017 and reports a gap of 11,264. Keep this example separate from the annex and recovery case.

## Which day and boundary?

Main report Table 4.2, pp. 25 to 26, and paragraphs 5.5 to 5.9 explain the costing choices. Table 5.1, p. 41, uses 1,230 for Urban Dispersal, 5,400 for City Centre Recovery (3A) and 10,720 for City Centre Renaissance. These are selected tests without probability weights. Recovery uses central employment growth and medium business centralisation. Scenario 3B concentrates attendance from Tuesday to Thursday. Paragraph 4.27 gives the strongest counterexample. Even with dispersed employment and high homeworking, Bristol’s gap rises from about 1,200 on an average day to 5,500 when all hybrid workers attend.

Appendix A, paragraphs A.1 to A.5 and the [Bristol map, PDF page 109](https://webarchive.nationalarchives.gov.uk/ukgwa/20250307172611id_/https://nic.org.uk/app/uploads/Urban-Transport-Main-Report-Steer.pdf#page=109), retain the 2018 city centre boundary. The dashed line includes Temple Meads and excludes Clifton Down and Bedminster stations. Steer used employment concentrations and barriers to movement. Methodology footnote 4 flags a difference between historical small-area employment boundaries and transport cordons.

## What supply does Steer assume?

Methodology Tables 2.2 to 2.4, pp. 13 to 19, and paragraphs 2.38 and 2.44 cover all journey purposes inbound from 08.00 to 09.00. Rail uses 2017 timetables and assumed train lengths, with a return to 2018 capacity. Bus estimates revise the conversion of 2011 Census commuting to peak demand and retain 2018 supply assumptions. Highway capacity stays at 2018 levels.

| Bristol mode | Revised 2018 demand | Capacity after Steer’s adjustments |
| --- | ---: | ---: |
| Highway | 14,039 | 14,370 |
| National Rail | 4,048 | 4,218 |
| Bus | 5,223 | 5,343 |
| Walking and cycling | 14,914 | 15,310 |
| Published total | 38,224 | 39,241 |

Steer scales theoretical capacity by 70% for highways and 60% for rail and bus. Walking and cycling grow to retain a 39% share. The active travel figure expresses an assumption about demand, without testing route quality.

Two arithmetic checks matter. Paragraph 2.44 gives 38,844 including existing active trips, so 620 more motorised trips fit. Allowing active travel to grow gives 1,017 extra trips across all modes. Table 2.4’s displayed capacity rows sum to 39,241, but its motorised subtotal of 23,930 falls one below the row sum. Its printed 98.4% matches 38,224 divided by 38,844. Using 39,241 gives 97.4%. Preserve both denominators.

The transport lead should match WECA’s source row to a scenario, attendance day, destination boundary and definition of additional journeys. Before assigning demand to Bath and North East Somerset, Bristol, North Somerset or South Gloucestershire, check origins, interchange, actual loads and dated services by direction. These Bristol totals supply no council split or 2060 forecast.

Both Steer reports date from March 2023, project 24354501. The [archived Commission catalogue](https://webarchive.nationalarchives.gov.uk/ukgwa/20250307164518/https://nic.org.uk/studies-reports/national-infrastructure-assessment/second-nia/steer-urban-transport-capacity-demand-and-cost/) links the originals. SHA-256 values for the March 2025 archive captures follow.

- Main report `bfb806989ffd1079bdd426c12124b6953fec9f4a72cc1590df5ee1016fbb4f08`
- Methodology `aaed843976a368b19cccd2f85739105f0d899f04c00e6cc133aad525e8f3d377`
- Employment annex `058b89459ec031ab196f7919701ba8995968f7e52ccb96d72a2b4df80dfac526`
