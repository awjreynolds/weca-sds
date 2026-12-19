# Worked handover for a regional housing question

Start with the [latest objective checks](CASE.md#smart-review-19-december-2026). Earlier handovers cover the [regional baseline](CASE.md#regional-baseline-review-19-december-2026), [meeting and travel checks](CASE.md#meeting-and-travel-checks-19-december-2026) and [housing and services](CASE.md#housing-and-services-19-december-2026). The original example below tests the proposed workflow at scope review on 18 December 2026. No human sign-off or model run has occurred for these figures.

## Source WECA-AIMS-2026-12

West of England Mayoral Combined Authority, [Aims and Objectives](https://www.westofengland-ca.gov.uk/wp-content/uploads/2026/12/2026.11.30-FINAL-Aims-and-Objectives.pdf#page=5), December 2026, page 5, section 2. Retrieved 18 December 2026. SHA-256 `f17e422f92c3237e9123af48fce7430494bd4e7b8073fad568654232ec4e3511`. Linked only. Redistribution rights unverified. The [publication page](https://www.westofengland-ca.gov.uk/about-us/our-strategy/spatial-development-strategy/vision-objectives-priorities/) describes draft material.

## Proposed readings

| Claim | Source meaning, paraphrased | Limit on use |
| --- | --- | --- |
| H1, homes aim | At least 234,000 new homes by 2060. | Preserve the lower bound. Establish base date, gross versus net and treatment of prior completions. |
| H2, objective 1b | Affordable provision sits within the total. The text combines a minimum qualifier with a range of 71,600 to 101,300. | Keep the ambiguity. Check the underlying need study and tenure definitions before choosing any floor or share. |
| H3, objective 1c | 397 Gypsy and Traveller pitches and 110 Travelling Showpeople plots. | Keep separate units and reconcile assessment periods by authority. |
| E1, jobs aim | 192,000 to 264,000 new jobs by 2060. | Verify the job measure, start year, sector mix and forecast variant. Never count workers and workplace jobs interchangeably. |

## Challenge and next step

Multiplying an assumed annual requirement by 30 might reproduce H1. The [WECA evidence page](https://www.westofengland-ca.gov.uk/about-us/our-strategy/spatial-development-strategy/evidence/) records consideration of a 30-year horizon. Neither fact proves a start date for the arithmetic or a remaining requirement. Treat the values as draft comparators only. The author has yet to review this interpretation.

The housing analyst should trace the calculation behind H1 across the [four plan histories](../../SCOPE.md), including unmet-need agreements and any overlapping completions. The economics analyst should recover the model behind E1. Close each gap when the source, unit, period, overlap rules and four contributions reconcile to the published figure or a documented discrepancy. Until then leave proposed regional and authority figures open.

A reviewer should challenge the strongest competing interpretation against the originals. Record the accepted wording and hashes after review. A revised aim reopens the need table, futures comparison and eventual housing or employment policy.

## Inventory handover, 18 December 2026

The [four council authors](../../research/inventory/README.md) each checked one housing record, one employment case and one dependency against the versions in their council notes. They used inherited settings before the [model strategy](../../AGENTS.md#model-selection-for-this-project) took effect. Individual settings were not separately logged. The [sample timings](../../research/inventory/workload.md) cover self-checks only. Independent review and the author's decision are pending.

The [exceptions register](../../research/inventory/exceptions.md) identifies which calculations need another reader. First test whether the two published Bristol plan cycles double-count commitments. Keep the 2060 totals provisional until the commissioned work explains the base years and assumptions.

## First comparison handover, 18 December 2026

The author chose [five futures and a common reference](../../FUTURES.md), with a separate new settlement alternative. The candidate corridors and thresholds await review. Keep the first shared test limited to evidence reconciliation. No approval to build or score follows.

| Assignment | Model and role | Result and review boundary |
| --- | --- | --- |
| Match three trajectories to April 2026 through March 2040 | Luna Max, extraction | [Published rows and cutoffs](../../research/periods.md). The coordinator checked B&NES against the original summary. |
| Compare the 2023–43 job forecasts with later housing periods | Astra Medium, research | [Employment comparison](../../research/employment.md). Annual inputs to 2060 remain open. |
| Reconcile Bristol and examine shared investment | Coordinating session | [Bristol monitoring and transfer](../../research/housing.md) and [Avonmouth ledger](../../research/avonmouth.md). No operational capacity claim. |
| Challenge evidence and calculations | Separate Astra Medium reviewer | Checked the North Somerset and South Gloucestershire workbook totals directly, the jobs tables, Bristol figures and Ofwat dates. Identified the 273-home conflict and limits on inferring travel from jobs. The authors incorporated both. |

No escalation or model fallback. Before scoring, agree minimum outcomes, trade-offs and conditions for withholding preference. Keep the [inventory exceptions](../../research/inventory/exceptions.md) open where the comparisons above show a sensitivity or a missing source.

## Research handover for the examination tests, 18 December 2026

The [research guide](../../research/README.md) records the five outputs and an Avonmouth challenge. Four separate Astra Medium researchers checked the legislation and national framework, four published plans, two examination histories and WECA’s December draft assessment material. Each note links the versions and paragraphs used. The coordinating session wrote the contents and mapped the register to chapters.

A separate Astra Medium reviewer checked section 12D, national policy PM14, the six regional aims and the eight topic groups in WECA’s Table 10-1. The review led to clearer boundaries for companion evidence, later infrastructure assumptions and WECA’s environmental assessment process. No model fallback or escalation. This was a targeted review. Formal legal, ecological and professional findings remain outside the research.

The author has approved the shortlist and the research scope. The next decision concerns essential outcomes and trade-offs. Neither a preferred location nor a scoring rule has approval.

## Foundation audit and public handover, 18 December 2026

The author requested public visibility for this repository. GitHub reported PUBLIC and the anonymous page returned HTTP 200. Sibling archive access stays separate. [Current status](../../STATUS.md) gives readiness by use. [Working prompts](../../PROMPTS.md) record the research assignments in reusable form.

| Assignment and model | Inputs and result | Remaining check |
| --- | --- | --- |
| Luna Max extraction | TCR snapshot 773fd814, [event and item reconciliation](../../research/meetings/archive.md). Coordinator reduced the extract to public metadata. | Earlier dates use date and body pairs. Resolve meeting IDs and missing attachments. |
| Four Astra Medium researchers | [SDS](../../research/meetings/spatial.md), [transport](../../research/meetings/transport.md), [councils](../../research/meetings/councils.md) and [assumptions](../../research/assumptions.md) through 18 December. | Recover originals for indexed extracts and check accepted models, late minutes and decisions. |
| Sol Medium engineering | [Reuse and repair checks](../../TOOLING.md) at recorded revisions. Sequencing rerun 87 passed and one KMZ-dependent skip. | No new regional compiler or operating service verification. |
| Coordinator | Extended earlier and later meeting checks, screened 16,355 source hashes, traced study commissions and updated the five research notes. | Treat leads as unreviewed until someone verifies context. |
| Independent Astra Medium review | Checked original resolutions, the Vision and survey. Corrected November dates, October voting evidence and the distinction between overprogramming and a balance discrepancy. | Review covered selected claims. It gives no general endorsement. |
| Independent Luna Max verification | Reconciled all archive rows, checked screening outputs against hashes and repeated three text locator checks. | No full-text review of all matching documents or confirmation of every live URL. |

No escalation or model fallback. No one contacted an officer or submitted a response. The next review should challenge whether the same households underpin both the housing case and the forecast justifying future transport services.

## Decision and study follow-up, 18 December 2026

Three Astra Medium researchers traced [council decisions](../../research/meetings/councils.md), [transport approvals](../../research/meetings/transport.md) and [seven commissions and grants](../../research/studies.md). Contract signatures and one scoping draft establish progress. No verified set of annual tables links the four councils’ housing and jobs to Bristol peak travel. Keep the 2060 figures as draft aims.

Luna Max reconciled [meeting links](../../research/meetings/attachment-gaps.md) against the later TCR registers. The coordinator independently repeated the match, checked an alternative June 2021 draft and traced the informal February 2024 meeting. Of 552 links, 110 now match. Start the remaining work with the ten minute links and any later amendments. Keep the [six later dates](../../research/meetings/README.md) and delegated decisions separate.

The coordinator checked all three signatures, periods and amounts against Cabinet Office procurement data, screened 1,861 WECA hashes and compared [two publications with the Commission’s original charts](../../research/assumptions.md#does-bristol-need-7000-more-seats). A separate Astra Medium reviewer checked the distinction between passengers and seats, the chart dates and selected funding and council sources. The review corrected the scenario box locator and identified three indicative years in North Somerset’s programme. Neither reader verified the November plan attachments. No model escalation, outreach, option scoring or software build.

Next, the evidence coordinator should verify the authority for December engagement and recover the November transport schedule. The economics and transport leads need a shared model year and geography before testing any service assumption. Keep the [working prompts](../../PROMPTS.md) and [current status](../../STATUS.md) with this handover.

## Scoping decisions, 18 December 2026

The author accepted the [minimum outcomes and reasons to withhold preference](../../research/assessment.md#when-to-return-no-preference). The coordinator chose to [test existing exports first](../../TOOLING.md#which-gaps-justify-new-work) under delegated authority. Routine research and tooling decisions stay with the coordinator. Refer contested trade-offs and any preferred strategy to the author.

Astra Medium researchers traced decision authority, delivery, study outputs and [Bristol’s workbook](../../research/inventory/bristol.md). Independent Astra Medium review challenged the [housing calculation](../../research/need.md) and [funding interpretation](../../research/funding-and-powers.md). The coordinator checked the original tables. Luna Max checked the [attachment reconciliation](../../research/meetings/attachment-gaps.md) across 442 direct and 110 matched links. Of 552 links, 166 merit passage review. Repeated documents and alternative retrievals retain their source references.

The [workload estimate](../../research/inventory/workload.md) covers one evidence review only. Follow the [open evidence requests](../../STATUS.md) before ranking. Bristol still needs annual phasing. The regional studies need comparable housing, employment and travel assumptions. Verify operating dates with providers before counting access from first occupation. No escalation, model fallback, external contact, scoring or software development.

## Regional baseline review, 19 December 2026

[Decision under review](https://github.com/awjreynolds/weca-sds/issues/15). Which claims belong in the common reference before comparing the [five futures](../../research/baseline.md)? Keep the dated benchmarks. Do not adopt an emerging trajectory as deliverable supply or a transport ambition as a running service.

| Assignment | Evidence checked and result | Unresolved test |
| --- | --- | --- |
| Coordinator, with independent Luna Max checks of housing arithmetic | [Net and affordable supply](../../research/delivery.md), November and December releases, and [two matching periods](../../research/periods.md) in four plans. Changing treatment of 856 student equivalents reverses the first comparison. | Housing lead to reconcile annual net figures, communal places, tenure losses and timing against the same regional model. |
| Luna Max extraction, Astra Medium research and review, and coordinator | [Whitchurch](../../research/banes-allocations.md), [Bristol monitoring](../../research/bristol-monitoring.md), [Wolvershill](../../research/wolvershill.md), [South Gloucestershire revisions](../../research/south-glos-flood.md). Published components disagree even where totals appear plausible. | Match boundaries, years, commitments and the latest decision for each site. Never deduct the questioned amounts automatically. |
| Astra Medium researchers and coordinator checks | [Jobs through 2024](../../research/jobs-baseline.md), [Steer 2023](../../research/bristol-peak.md), [November timetables](../../research/first-occupation.md), [fares](../../research/travel-cost.md) and [Census 2021](../../research/equity.md). Journey risks vary by day and household. | Transport and equalities leads to test alternatives and actual budgets. No population-wide access result. |
| Astra Medium infrastructure research and review with coordinator checks | [Provider plans](../../research/avonmouth-check.md), [flood case](../../research/bristol-flood.md), [surface water](../../research/environment-check.md) and [bus revenue](../../research/severnside.md). A project date alone establishes no spare capacity. | Match effective permits, funded openings and operator evidence to each phase. |
| Astra Medium governance review, Luna Max passage extraction and coordinator | [Powers](../../research/legal-basis.md), [council record](../../research/meetings/councils.md), [meeting pages](../../research/meetings/passage-review.md) and October 2023 votes. A majority of members voting in favour failed the applicable voting rule. | Check remaining delegations, legal instruments, dates and later changes. A public statement does not evidence a vote. |

An independent Astra Medium reviewer challenged every future. The review corrected the early Wolvershill comparison and added an upstream test through Swineford. A second check of [Pill](../../research/pill.md) confirmed the outline permission for 186 already scheduled homes. The [habitats review](../../research/severn-habitats.md) used a separate Astra Medium reader. The coordinator reconciled the mitigation denominator, checked all 166 meeting source hashes and repeated selected arithmetic and checked primary locators, including the Bristol peak chart and the three fare distances. Different readers checked the four-council housing and South Gloucestershire calculations. No specialist assurance or approval of policy follows. Keep the [working prompt](../../PROMPTS.md#challenge-the-regional-evidence-19-december) and [open records](../../research/inventory/exceptions.md) with the next handover.

## Meeting and travel checks, 19 December 2026

For the [follow-up](https://github.com/awjreynolds/weca-sds/issues/16) Luna Max reviewed 110 outstanding records for 2021 to 2025, covering 328 matched pages. The coordinator covered the remaining 24 records for 2026, with 274 matches, and compared text across all 166 records. These counts include repeated pages. An Astra Medium reviewer separately checked the March responses. The [corrected index](../../research/meetings/passage-review.md) distinguishes a public challenge on 1 June from the officer answers. Check the underlying programme and departmental receipt before inferring delivery.

Luna Max extracted the [workplace matrix](../../research/commuting.md). The coordinator checked the original Census counts including destinations beyond the four councils. A separate review checked the [emissions evidence](../../research/carbon.md). The coordinator compared three government releases and reconciled the aviation estimate with the regional tables. The transport lead needs later attendance and operating evidence. The climate lead needs the original audit workbook before using the disputed North Somerset total. Use the [verification prompt](../../PROMPTS.md#check-a-public-answer-and-its-numbers-19-december).

## Housing and services, 19 December 2026

The [four-council check](https://github.com/awjreynolds/weca-sds/issues/17) followed the [dated comparison prompt](../../PROMPTS.md#check-homes-and-services-over-time-19-december). A separate reader and the coordinator reproduced the [December 2024 national table](../../research/need.md#why-7750-appears-in-the-earlier-papers). The source of WECA’s rounding stays open. The older stock download now supplies the revised edition. The housing lead needs the original regional calculation.

Luna Max extracted [affordable delivery and all new construction](../../research/delivery.md#what-share-of-new-construction-was-affordable) from the December and November 2026 returns and the [DfT indicators](../../research/service-access.md) from the 2019 and 2025 workbooks. The coordinator checked 40 new-build pairs, 120 historical service fields and 48 connectivity fields against source rows. Missing local returns, changed service definitions and provider capacity prevent a current assessment.

Astra Medium reviewed the pilot notice and found a local permission example. The coordinator linked the 2016 and 2017 returns to the January decision and the 2019, 2020 and 2023 monitoring reports. A different Astra Medium reviewer reproduced the [Park Farm results](../../research/park-farm.md). The analyst should repeat the test with two permitted pilot exports. No live export or time saving was verified.

## SMART review, 19 December 2026

[Research task](https://github.com/awjreynolds/weca-sds/issues/18) and [working prompt](../../PROMPTS.md#make-a-promise-testable-19-december). The coordinator mapped [six aims and 25 objectives](../../research/smart.md) to proposed checks. Astra Medium reviewed the distinction between appraisal guidance, monitoring duties and policy. Luna Max checked School Streets listings across the four authorities. No dated register establishing the opening count or common unit was verified.

The coordinator reproduced the [2019 employment access comparison](../../research/job-access.md) across 678 neighbourhoods. An independent Astra Medium reviewer repeated the council calculation. The next transport check needs WECA’s actual baseline specification. A longer time limit cannot evidence progress against the published ambition.

Astra Medium examined the [affordable range](../../research/housing-objectives.md). Luna Max extracted pitch and plot evidence. The coordinator checked the original assessment updates, including the marked South Gloucestershire change and public B&NES copies located through the [sequencing revision](https://github.com/awjreynolds/local-plan-sequencing/commit/b7d3601def5655d3f49d849e2e274242c008254d). The 21-pitch district figure has a one-pitch timing discrepancy. The housing lead should reconcile the dated regional calculation. No local totals were combined and no preference follows.

## Avonmouth permit check, 19 December 2026

The coordinator repeated the [register check](../../research/avonmouth-check.md#repeat-the-register-check), read the issued variation and searched the linked compliance reports. The [capacity prompt](../../PROMPTS.md#check-wastewater-capacity-19-december) separates permit conditions from physical capacity. The water lead should verify subsequent written changes and reconcile observed and reserved loads across all four councils before assigning any additional homes.
