# Existing holdings and first-pass workload

18 December 2026. Use the [inventory](README.md) to plan one round of evidence review. The estimate excludes drafting the SDS, full appraisal, option modelling and development.

## What we already hold

The local B&NES archive under `../localplan` provides the strongest starting point. The September consultation folder contains the May 2026 Wessex Water DWMP28 progress report, supporting workbook and strategic context under `provider-plans`. The two missing October files had no exact size and SHA-256 match elsewhere in the checkout. Restore the policies map and photo sheets from a verified version. Check the separate failed appendices route.

| Source within the consultation dated 18 September 2026 | Reusable material | Limit |
| --- | --- | --- |
| `outputs/consultation-2026-09-18/current-policy-catalogue.json` | 125 reference nodes | Several nodes describe policy structure. Counting nodes as sites inflates coverage. |
| `data/consultation-2026-09-18/housing-trajectory-site-rows.json` | 139 records over 18 years | Match to final boundaries, completions, changes and student equivalents. |
| `data/consultation-2026-09-18/idp-2026-schemes.json` | 198 numbered rows plus one unnumbered | Match projects across schedules and providers before adding costs. |
| [Sequencing and network audit](../local-contracts.md) | 58 policies, 57 mapped, four separate points for Policy 4.10, 38 asset links and 16 assets | No dated capacity results. Reuse SATN and KRN for their documented network questions. [Tooling review](../../TOOLING.md) records limits and upstream repairs. |

The [private regional transport archive](https://github.com/awjreynolds/tcr/tree/773fd814247d049e720293cf394a64a30db6fe2a) provides decision leads through 3 October 2026. In `../tcr/evidence/registers/sources.jsonl`, 17,237 source observations give 16,788 distinct SHA-256 values, 449 repeats. The failure log records 1,970 attempts against 1,969 IDs. Six IDs have no corresponding successful observation. Check failed versions individually. A successful retry for one version gives no assurance about another.

| Exact organisation in the register | Observations | Distinct hashes within group | Distinct recorded meeting dates |
| --- | ---: | ---: | ---: |
| Bath and North East Somerset Council | 930 | 909 | 169 |
| Bristol City Council | 2,897 | 2,831 | 256 |
| North Somerset Council | 3,193 | 3,134 | 216 |
| South Gloucestershire Council | 7,757 | 7,628 | 336 |
| West of England Combined Authority | 1,987 | 1,861 | 99 |

Filter by `seed.organisation` and omit null dates. The five groups exclude other labels. Dates group meetings held on the same day. Register SHA-256 was `fbce70c40de30bd786b7051fdcdc5100b28bb447244af3da2ba548beb79a7e16`. Exact source, effective and seed URL comparisons and the 147 catalogue hashes found no direct match. Committee attachments often have other URLs or versions. Check titles, dates and page content before treating a paper as missing.

The six-body WECA coverage file in `data/coverage/weca-coverage.json` lists 159 events from January 2021 to the cutoff. Researchers opened 134. The [reconciliation](../meetings/archive.md) identifies 11 cancellations and 14 listings after the snapshot date. Keyword matching identified 706 of 1,327 numbered items for triage. Start with these leads and check a sample of the other 621 for omissions. The [extended meeting history](../meetings/README.md) adds predecessor records and later checks. Resolve remaining gaps in advisory, council and delegated routes. Inspect minutes, decisions and grant conditions before recording any commitment in the [funding review](../funding-and-powers.md).

## What the sample measured

Each council review covered housing, employment and one dependency. The [four notes](README.md) give sources and timing boundaries. Each batch combined three questions. Reading sometimes included further retrieval.

| Batch | Retrieval, seconds | Interpretation, seconds | Self-check, seconds | Total |
| --- | ---: | ---: | ---: | ---: |
| B&NES | 43 | 46 | 83 | 172 |
| Bristol | 57 | 99 | 45 | 201 |
| North Somerset | 55 | 73 | 49 | 177 |
| South Gloucestershire | 85 | 56 | 43 | 184 |
| Cumulative agent time | 240 | 274 | 220 | 734 |

These overlapping batches exclude writing, earlier collection, independent review and the later South Gloucestershire EMP/10 check. They show where follow-up arose. For example, Bristol needed an alternative to a blocked workbook and two supplementary provider requests failed in the South Gloucestershire batch. The sample gives no measured human rate by topic.

## What to budget for a bounded review

Allow roughly **160 to 470 person-hours** for the work below under explicit planning assumptions. The twelve checks exposed different units of work, from confirming a catalogue code to reconciling a forecast. Each row below prices a different task. The rates are assumptions for sizing, pending a timed human sample.

| Task | Visible units | Assumed time per unit | Minutes |
| --- | --- | --- | ---: |
| Classify index entries | 1,113 after exact repeats | 1 to 3 minutes | 1,113 to 3,339 |
| Match housing rows to phases | 139 B&NES + 760 Bristol + 104 North Somerset survey references + 168 South Gloucestershire large-site rows | 3 to 8 minutes | 3,513 to 9,368 |
| Match infrastructure rows to providers and flag funding gaps | 199 B&NES + 178 North Somerset | 5 to 15 minutes | 1,885 to 5,655 |
| Compare employment assumptions | Four councils, two to four variants each | 60 to 120 minutes | 480 to 1,920 |

The previous range of 118 to 348 hours excluded Bristol. Recovering [EXA044](../housing.md) adds 760 site rows, including losses and repeated references. Review the entire input before consolidating. This adds 38 to 101.3 direct hours at the same rates. The 12 citywide data rows need a separate aggregate check. They are outside this site matching estimate.

Direct work totals 6,991 to 20,282 minutes. Add 16 to 32 hours for an initial review by four specialists covering planning, economics, infrastructure and appraisal, plus 16 to 32 hours to reconcile four council returns. Allow 10 to 20 percent of direct work for one refresh. Round the combined total once. Each extra 100 housing rows adds 5 to 13.3 direct hours. Each 100 infrastructure rows adds 8.3 to 25.

Missing denominators include successor-plan changes, Bristol and South Gloucestershire project schedules, provider catchments, scheme overlap, full land and equality assessment, committee review and new evidence beyond plan ends. No full programme estimate follows. Before scheduling, time human review of ten rows per available council and task, plus one variant per council. Separate clear matches, contested records and blocked items. Repeat the slowest group and replace the assumed rates.
