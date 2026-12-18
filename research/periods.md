# Reproducing the three housing trajectories

18 December 2026. The [four-council comparison](housing.md) uses the 14 financial years 2026/27 through 2039/40. Retain the sources’ earlier and later years for reconciliation. The [inventory](inventory/README.md) links to versions and file hashes. The sums check published schedules only. Delivery, status and duplicate sites require separate review.

## Bath and North East Somerset

Use the [Housing Supply Topic Paper, PDF page 25](https://haveyoursay.bathnes.gov.uk/localplan/documents/Housing%20Supply%20Topic%20Paper.pdf#page=25). Sum the Total Supply row from 26/27 through 39/40. The full 22,214 less the opening 772 and the final 1,077 + 1,182 + 1,209 leaves 17,974. The purpose-built student accommodation row contributes 240 + 129 + 203 = 572 in this window. Excluding those equivalents gives 17,402.

The [local extraction](inventory/workload.md) reconciles by area excluding student equivalents. Bath 4,239 + Keynsham 5,370 + Somer Valley 4,226 + Rural 2,401 + Whitchurch 1,166 = 17,402. Avoid adding printed subtotals to their components. [Policy 1.2 and the trajectory](inventory/banes.md) still differ by 133 over the full period. Do not allocate the discrepancy to a year without evidence.

### Which supply did the council appraise?

On 18 December 2026 I rechecked the retained council PDFs at local-plan-sequencing revision `b7d3601def5655d3f49d849e2e274242c008254d`. The [October register hashes](inventory/banes.md#audit-trail) match Chapter 1 v3 and the housing paper. The [Sustainability Appraisal v3.0, PDF p. 41](https://haveyoursay.bathnes.gov.uk/localplan/documents/accessible/BaNES%20LP%20SA_SA%20Report_v3.0_consultation%20version.pdf#page=41) matches SHA-256 `2553d3beecacc97bc2986e2e8a03461af7493b8dc056205b562f626633eff824` from 11 October.

| September 2026 consultation source | Completions and commitments | Allocations | Windfalls | Sum | Difference above 22,018 requirement |
| --- | ---: | ---: | ---: | ---: | ---: |
| [Policy 1.2(3), PDF p. 25](https://haveyoursay.bathnes.gov.uk/localplan/documents/accessible/Chapter%201_DistrictWideStrategy_Reg19_publication%20v3.pdf#page=25) | 772 + 5,042 | 14,323 | 1,944 | 22,081 | 63 |
| [Housing paper, Table 2, PDF p. 17](https://haveyoursay.bathnes.gov.uk/localplan/documents/Housing%20Supply%20Topic%20Paper.pdf#page=17) | 772 + 5,042 | 14,456 | 1,944 | 22,214 | 196 |
| Appraisal Table 2.4, Option 1 | 5,814 | 14,456 | 1,944 | 22,214 | 196 |

Table 2 prints 22,081. Its components support the higher figure. Option 1 gives Bath 877, Keynsham and Saltford 4,745, Whitchurch including Stockwood 1,745, Hicks Gate 1,934, Somer Valley 3,550 and rural areas 1,605. These sum to 14,456. Both supply figures round to 81% of 27,324 local housing need. The percentage settles neither the discrepancy nor which sites entered each version.

For a separate check, extract PDF p. 25 of the housing paper with `pdftotext -layout -f 25 -l 25`. All eight printed row totals match their 18 annual entries. In every column the five areas sum to Total Minus PBSA, and adding PBSA reproduces Total Supply. The two rows sum to 21,565 and 22,214 respectively. The appraisal splits Hicks Gate out and counts allocations separately from commitments. Comparing its area entries directly with the trajectory would mix categories.

### Does the annual requirement change the five-year result?

The [housing paper, paragraphs 3.12 and 3.15](https://haveyoursay.bathnes.gov.uk/localplan/documents/Housing%20Supply%20Topic%20Paper.pdf#page=10) uses 760 from assumed adoption on 1 April 2028. [PDF p. 26, rows (a) and (d)](https://haveyoursay.bathnes.gov.uk/localplan/documents/Housing%20Supply%20Topic%20Paper.pdf#page=26) uses 722 before and after adoption. Policy 1.2(2) and the trajectory start the 760 step in 2025/26.

Keep the paper's 1,881 for 2025/26 to 2027/28, 5,681 forecast for 2028/29 to 2032/33 and 5% buffer. The buffered requirement equals (three early years less 1,881 + four post-adoption years + 1,518) × 1.05. Divide 5,681 × 5 by each unrounded result.

| Annual rate before and after assumed adoption | Buffered requirement | Years |
| --- | ---: | ---: |
| 722 then 722, published calculation | 4,925.55 | 5.77 |
| 722 then 760, adoption wording | 5,085.15 | 5.59 |
| 760 throughout the first seven years, policy step | 5,204.85 | 5.46 |

All three exceed five years on unchanged forecasts. None verifies deliverability. The [December proposed changes, MOD3](https://democracy.bathnes.gov.uk/documents/s94979/Attachment%201%20-%20Modifications%20to%20Draft%20Local%20Plan.pdf#page=1) correct a policy reference. The housing analyst should compare the submission schedule by site ID, commitment status, student treatment and year against both allocation totals, then rerun the test with the confirmed start date and requirement. Until then, use 17,974 only to describe the published trajectory.

## North Somerset

Use [April 2026 PS2b](https://www.hwa.uk.com/site/wp-content/uploads/2026/05/Copy-of-Residential-Land-Survey-and-Housing-Land-Supply-Position-Data-Tables-April-2026.xlsx), sheet Plan period supply. Sum O107 to AB107, cross-checking each column against rows 2 to 106. The first five years contribute 8,371 and the next nine 14,963. Adding AC107 of 1,057 to 23,334 reproduces 24,391. Leave earlier completions outside the window.

Wolvershill row 71 shows 3,100 in the window and 200 in 2040/41. The [three applications](inventory/north-somerset.md) for up to 2,700 fall within the allocation. Adding them to its 3,300 would count the same development twice.

## South Gloucestershire

Use [July ST/08b](https://hosted.southglos.gov.uk/ExaminationLibrary/SGCHousingTrajectory_UpdateJuly2026_protected.xlsx), sheet Commitments and LP Allocations. Sum columns S to AF. Row 173 gives 19,185 large-site homes and row 174 gives 3,220 small-site homes. Cross-check against rows 5 to 172 for large sites. The first five years give 6,618 + 1,150 = 7,768. The next nine give 12,567 + 2,070 = 14,637.

The two periods total 22,405. Adding AG175 of 1,499 reproduces 23,904. Exclude the prior year in R and keep AH173, 3,089 large-site homes beyond the plan, separate. Recheck the [flood and boundary revisions](inventory/south-gloucestershire.md) before using individual phases.
