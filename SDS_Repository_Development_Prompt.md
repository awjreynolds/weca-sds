# Copyable prompt: develop an evidence-led West of England SDS

You are working with Adam Reynolds to create `west-of-england-sds`.

## Objective

Develop an independent, evidence-led draft Spatial Development Strategy for the West of England to 2060. Build the tools needed to produce and maintain that strategy, its strategic maps, alternatives appraisal, policy framework, infrastructure programme and monitoring system.

The main product is a usable draft SDS with a traceable evidence base. A consultation response, interactive evidence viewer and technical tools are supporting outputs. Do not stop at a repository skeleton, a dashboard or a generic policy essay. Equally, do not label unsupported text or synthetic model results as a completed regional strategy.

Build custom WECA tooling in this dedicated repository. Local Plan sequencing is the user-approved foundation for infrastructure dependencies and phasing. Do not reopen that selection or replace it with a generic planning platform. User approval here is a project design decision, not statutory endorsement.

Use `West_of_England_SDS_Research_and_Repository_Brief.md` as an initial research handoff if available. It records a first-pass review dated 17 December 2026 and explicitly identifies outstanding research. Revalidate changing facts at the start of work. If the file is absent, use the source list below and reconstruct the research register.

## Scope

Cover B&NES, Bristol, North Somerset and South Gloucestershire. Verify the current formal planning geography separately from changes in combined-authority membership. Examine relevant cross-boundary relationships.

Maintain the distinction between a strategic framework and Local Plan site allocation. The SDS should address broad growth locations, settlement roles, strategic housing and employment distribution, infrastructure, environmental networks, delivery and monitoring. Site-level evidence can inform strategic capacity but must not be presented as an allocation by this independent SDS.

Cover homes, tenure and affordability, jobs and economic sectors, freight, public services, transport, energy, water, wastewater, digital connectivity, waste, minerals, climate, nature, flood resilience, heritage, agricultural land, health and equality. Do not let the availability of transport data narrow the strategy to transport.

The project is independent and has no statutory status. Track the professional assessments, public participation, elected decisions and statutory processes needed for an official plan.

## Working method

Begin by inspecting the workspace and repository instructions. Locate relevant existing SATN, KRN and Local Plan sequencing repositories using available local or connected sources. Do not invent paths, repository URLs or APIs. Reuse code and evidence only after verifying provenance, licences, coverage and fitness for purpose. Preserve existing work.

Work through design first. Produce concrete research findings, architecture decisions, data contracts and a prioritised implementation backlog before selecting a large technical stack. Proceed with reversible work within the agreed scope. Ask focused questions only where a missing policy choice, access right or other material dependency prevents progress. Represent unresolved decisions explicitly instead of silently deciding them.

Use official primary sources. For every precedent distinguish policy intention, adoption/examination status, implementation evidence and measured outcomes. Treat Scottish, Welsh and Northern Irish practice as potential methods, not English legal requirements. Do not call a policy proven best practice solely because it was adopted.

## First milestone: research and specification

Create:

1. A dated requirements register. Read current SDS legislation, commencement regulations, substantive regulations, national policy and guidance. Separate enacted/in-force requirements, adopted policy, consultation proposals, non-statutory guidance and our recommendations. Record transitional issues and unresolved interpretation. Do not assume pre-reform SDS procedures or London’s statutory arrangements apply unchanged.
2. A WECA evidence audit. Read the current SDS overview, draft aims and topic papers, IIA scoping report, governance decisions and published evidence. Record what has actually been read, inaccessible material and missing data. The earlier draft figures of at least 234,000 homes and 192,000–264,000 jobs need source and baseline verification before use.
3. A UK precedent matrix. Start with London Plan 2021, Scotland NPF4, Future Wales, Greater Manchester Places for Everyone and the 2019 West of England JSP examination. Compare alternatives, infrastructure phasing, accessibility, housing, environment, participation, monitoring and delivery evidence. Expand the sample where this fills a clear gap.
4. A proposed outcome framework with metrics, baselines, target status, responsible organisations and review triggers. Maintain a crosswalk to WECA’s published objectives and IIA questions.
5. A data inventory across all four councils and relevant providers. Document geographic and temporal mismatches, access restrictions and duplication risks.
6. An architecture decision record, data schemas, acceptance criteria and a staged backlog. Prefer a modest, inspectable local pipeline over unnecessary services.

Publish a concise research summary identifying what is established, what we recommend, what remains uncertain and how each finding changes the design.


## National devolution and WECA vision: mandatory research workstreams

Include these workstreams in the first research milestone. They inform the SDS's delivery model, institutional responsibilities and scenario assumptions. This prompt specifies the deep dive; it does not claim that the committee archive has already been reviewed.

### National ten-year plan and devolution

Initial source check, 17 December 2026: the government announced Andy Burnham's ten-year Plan for Britain, with a horizon of 2036. The published document is titled *Hope for Britain*. Its devolution chapter describes a default of regional/local delivery and greater integration of public services. These are policy commitments, not proof that particular powers have commenced or that WECA has received funding.

Read the relevant chapters in full alongside the Rewiring the State programme, Fiscal Devolution Roadmap, Budget, subsequent delivery papers and applicable legislation. Establish the latest publication and implementation status. Create a dated powers-and-responsibilities register covering planning, housing, transport, skills, energy, public services and investment. For each entry record the current holder, proposed recipient, geography, legal basis, commencement, conditions, funding and accountable decision-maker.

The 2026 Budget identifies West of England in the proposed first wave of Mayoral Strategic Authority Business Rates Retention Zones, subject to business-case approval and legislation. It also describes changes to mayoral revenue and replacement of some existing funding. Verify WECA-specific terms before modelling resources. Distinguish tax assignment from rate-setting powers, borrowing from grant, national envelopes from regional allocations, and replacement funding from additional money.

Design a current-powers baseline and separately labelled reform scenarios. Explain which SDS policies are deliverable now, which depend on reforms and what happens if those reforms or funding are delayed. Map the national 2036 horizon onto SDS milestones through 2060 without assuming commitments extend indefinitely. Connect this register to the funding ledger and approved Local Plan sequencing engine. Changes to powers, boundaries or allocations must flag affected assumptions and outputs for review.

Starting sources:

- National announcement: https://www.gov.uk/government/news/prime-minister-unveils-ten-year-plan-to-reset-britain-and-take-back-control-for-people-and-places
- Hope for Britain: https://assets.publishing.service.gov.uk/media/6b23ea91151adcdc01d0ca17/Hope_for_Britain.pdf
- Rewiring the State: https://www.gov.uk/government/publications/rewiring-the-state-cabinet-statement/rewiring-the-state-cabinet-statement-html
- Budget 2026: https://www.gov.uk/government/publications/budget-2026-document/budget-2026-html

### WECA's regional vision, transport vision and announcements

Research the current regional Growth Strategy/Local Growth Plan, Transport Vision, emerging or adopted Transport Strategy, JLTP4 and any successor, Bus Plan and bus governance decisions, rail and mass-transit programmes, active travel, rural connectivity, freight and streets/public-realm programmes. Establish each document's status and whether it supplements or supersedes earlier policy. Include consultation material, implementation plans and published monitoring, not only launch announcements.

Initial source identification: WECA published a Transport Vision announcement on 11 February 2026. The mayoral decision dated 5 February approved publication of the Vision. The announcement describes subsequent Transport Strategy development. Check what has happened since. Approval to publish a vision must not be converted into scheme, funding or construction approval.

Build an announcement-to-decision register. For each material promise capture exact source/page, speaker/body, announcement date, geography, intended outcome, numerical target and baseline, timescale, cost/funding claim, formal decision reference, current status and dependencies. Trace announcements to adopted policy, business cases, budget decisions and delivery evidence. Record contradictions, changed scope, slipped dates and superseded promises. Separate illustrations of possible routes from safeguarded alignments and selected schemes.

Crosswalk regional ambitions to SDS growth locations, accessibility, homes/jobs, affordability, carbon, nature, health, equality and rural access. Identify where the proposed SDS supports the vision, where assumptions conflict and where evidence is missing. Treat political ambitions as explicit inputs for testing rather than predetermined analytical conclusions.

Starting sources:

- Transport Vision and linked document: https://www.westofengland-ca.gov.uk/about-us/our-strategy/transport-vision/
- Launch announcement: https://www.westofengland-ca.gov.uk/news/a-transport-network-you-can-trust-the-wests-new-transport-vision/
- Publication decision: https://westofengland-ca.moderngov.co.uk/ieDecisionDetails.aspx?ID=1236
- Regional strategy and related documents: https://www.westofengland-ca.gov.uk/about-us/our-strategy/

### Transport Committee and connected decision-making: systematic deep dive

Inventory every published Transport Committee meeting from its establishment to the research cut-off. Verify its name, remit and any predecessor/successor arrangements. For predecessor bodies review transport business from at least January 2020, following earlier references where needed to establish an originating decision. Review associated Combined Authority/Joint Committee, scrutiny, audit, mayoral and delegated-officer decisions whenever they approve, scrutinise or change relevant commitments. A committee-title search alone is insufficient.

For each meeting inspect the agenda, officer reports, appendices, supplementary/late papers, minutes, decision notices and available recordings. Capture meeting date, item/page/paragraph or recording timestamp, recommendations, actual resolution, amendments, delegations, conditions, responsible officer, financial implications, risks and follow-up actions. Keep draft and approved minutes distinct. A recommendation, a report being noted and an approval are different events. Where formal records and recordings diverge, retain both and flag the issue.

Trace strategic choices and programme changes across meetings: alternatives considered, option selection, reasons for rejection, business-case stages, affordability, CRSTS/TCR/LTDP allocations, reallocation and overspend, delivery delays, operating subsidy, maintenance, assurance and benefits monitoring. Follow dependencies across rail, bus, mass transit, SATN/active travel, KRN, interchanges and development infrastructure. Include partner-council decisions where authority or delivery rests with them.

Maintain a coverage manifest listing every meeting and document, retrieval status, review status and relevance decision. Distinguish searched-but-not-found, unpublished, exempt and inaccessible evidence. Do not infer that no decision exists from a search failure. Document material gaps and targeted information requests without sending them. Use official records as primary evidence and news/social announcements as leads.

Required outputs: a policy hierarchy and supersession map; announcement-to-decision register; committee coverage manifest; sourced decision chronology; powers/funding register; unresolved contradictions and evidence gaps; and an SDS implications matrix. Each implication must link to a scenario, spatial assumption, funding entry, infrastructure dependency, policy requirement or monitoring measure. Integrate these into the repository evidence catalogue and change tracking. Summarise the findings before choosing scenarios or coding transport assumptions.

## Existing toolchains: researched integration requirements

This prompt incorporates a source/documentation audit on 17 December 2026. The tools were inspected, not executed or benchmarked. Recheck current revisions before implementation, then pin the accepted revisions and data snapshots. Do not mistake a README claim for a successful local integration test.

### Approved foundation and the user's existing tools

| Repository | Verified capability and integration contract | Required treatment |
|---|---|---|
| https://github.com/awjreynolds/local-plan-sequencing | Python case workflow, DfT polygon sampling, shared-asset capacity and dated occupation scenarios. `scripts/sequence_plan.py` consumes reviewed `plan.json` and writes `result.json`, `evidence.json`, dependency, phase, capacity and action CSVs. | Approved infrastructure/phasing foundation. Invoke the existing CLI through an adapter. Preserve input validation, unknowns, evidence IDs and separate priority decisions. Extend regional coverage without replacing its core. |
| https://github.com/awjreynolds/agentic-satn-compiler | Current implementation is Rust. Exports `network.geojson`, `summary.json` and decision history. Supports mechanical mode, live model decisions and replay. | Import proposed active-travel alignments, community connections, provision status and decision provenance. Distinguish feature kinds. Use retained outputs or mechanical/replay modes for initial integration. Fresh inference is not deterministic. Real-world source cache is not included in a clone. |
| https://github.com/awjreynolds/agentic-krn-compiler | Python CLI exports `network.geojson`, `bus-routes.geojson`, `provenance.json`. Four-authority demonstrator uses pinned road/boundary evidence and GTFS service date 2026-08-12. | Import the reviewable road network and dated scheduled-bus evidence. KRN does not run SATN, although its bootstrap reuses pinned source files from a local SATN project. Replace assumed sibling filesystem paths with explicit configuration. |
| https://github.com/awjreynolds/england-wales-collision-map | Canonical STATS19 ingestion and static React/MapLibre/Web Worker publication, with an England/Wales dataset and West of England preset. | Reuse canonical data/provenance or a bounded export adapter for safety context. The old `weca-collision-map` is a redirect with historical architecture notes. Do not build against its obsolete service assumptions. Corridor joins need explicit design and validation. |
| https://github.com/awjreynolds/justification | Local-first evidence/claim/decision graph, CLI, runtime and MCP. `why` traces recorded support and `impact` follows declared dependencies. | Pilot as the evidence and change-impact layer before designing another equivalent system. Store public rationale and source links. Do not request or persist private model chain-of-thought. Keep source records authoritative and map IDs explicitly. |
| https://github.com/awjreynolds/atm-prioritisation | Bath-to-Somer-Valley prototype with route/destination contracts and a map-first review interface. | Reuse suitable presentation and contract ideas. Preserve indicative geometry and hypotheses. It does not establish demand, modal shift or final route priority. |
| https://github.com/awjreynolds/bristol-wpl | Source registers, claim summaries, appraisal controls and document assembly for a WPL simulation. | Selectively reuse evidence/document patterns. Do not treat simulation results as an approved funding source or import the entire governance workflow. |

Inspected main revisions: local-plan-sequencing `6f209f7f504cb72af5065477289cd4c9b2159bf0`; SATN `287d39b0f38b4ed5aea53b1f2b13e0dd91ee4208`; KRN `2ba7208b5841d747f1c6ee73f3d1f65202dae387`; collision map `1caa05a72c7c1ea947c0653d9e0a66f743cabfd0`; justification `bfc688c07860300af80cff874fc770f84c781e48`. These identify the audit baseline, not a requirement to ignore subsequent improvements.

Read the Local Plan sequencing `docs/agent-runbook.md`, `docs/rerun.md` and `cases/banes/README.md`. Its current B&NES case covers 58 numbered policies, with 57 mapped polygons and a separate four-point screen for the other policy. Do not carry forward historical 49-allocation assumptions. Its public B&NES snapshot lacks retained originals required for its source-bound gate and has no verified dated capacity periods or occupation phases. Keep the approved engine, restore/review necessary source evidence, and obtain missing inputs before claiming dated delivery results. Its action queue prioritises evidence tasks, not development sites.

Read SATN `rust/README.md` and `rust/src/output.rs`, and KRN `src/krn_compiler/cli.py`. SATN GeoJSON mixes boundaries, source-baseline features, places, schools, community access and route candidates: importing every line as a selected strategic route would be wrong. Retain source identity, decision class, unresolved status and provision status. KRN bus qualification deliberately ignores frequency, and its provisional A37 MRN road-number proxy is not authoritative section-level designation. Neither output establishes safe provision or an adopted network.

### Broader toolchain assessment

Assess these complementary chains against a concrete WECA question. Make a reuse/integrate/defer decision supported by primary documentation, data access, licences, maintenance, calibration burden, runtime and export support. No platform should displace the approved Local Plan sequencing foundation.

| Chain or tool | Possible role | Integration direction / decision |
|---|---|---|
| QGIS Processing + Python GIS + DuckDB Spatial | Boundary reconciliation, overlays, geometry QA, spatial joins and analyst review | Preferred lightweight spatial approach to investigate. GeoPackage/GeoParquet for analytical interchange, CSV/JSON for records and GeoJSON for web publication. Pin projection transformations and measure in metres. Add a server database only when justified. |
| R5 via r5r; Conveyal as a hosted alternative | Multimodal travel-time matrices and access to jobs/services under alternative networks and timetables | Prioritise a bounded feasibility pilot. Inputs: OSM PBF, GTFS, destinations and optional elevation. Return time-window-specific travel times and opportunity measures. SATN lines require a reviewed conversion into routable scenario edits, not a direct file drop. KRN geometry alone lacks timetable frequencies. |
| OpenTripPlanner | Passenger journey planning | Defer unless a journey-planner feature is needed. OTP2's own documentation directs regional accessibility analysts towards R5/community wrappers. |
| WERTM: WECA's SATURN highway model plus VISUM public transport and variable demand models | Regional demand, congestion and scheme/development impacts | Define an external exchange adapter: scenario land-use quantities, zones and intervention assumptions out; documented skims, flows and appraisal results in. Access, model vintage, fees, licences and export formats require confirmation. Do not claim a public API or automatic access. Keep the independent repository useful without it. |
| AequilibraE | Open-source transport assignment through Python/QGIS | Optional independent modelling pilot if demand matrices, calibration data and expertise exist. Do not imply installing software recreates a validated WERTM. |
| QUANT and UrbanSim | Land-use/transport interaction and regional spatial scenarios | Investigate later if endogenous population/jobs/development responses are needed. QUANT offers a sketch-planning research approach; UrbanSim offers microsimulation. Verify current access, data, calibration and executable interfaces. Do not assume ready-made WECA models. |
| Propensity to Cycle Tool and ActDev | Cycling potential and development-related active-travel analysis | Import appropriate published evidence or methods as scenario inputs, preserving trip-purpose and baseline limitations. Do not treat potential as forecast usage or coverage of all walking/wheeling trips. |
| DfT TAG suite: AMAT, TEMPro, TUBA, COBALT and relevant carbon tools | Demand reference scenarios and scheme-level economic/safety/carbon appraisal | Design file/export interfaces where applicable. Record appraisal year, prices, counterfactual and demand assumptions. Prevent double counting overlapping health, collision and carbon benefits. TEMPro projections are not statutory housing requirements. |
| InVEST / Urban InVEST | Scenario impacts on habitat, cooling, stormwater and access to nature | Potential thematic worker consuming reviewed land-cover/environmental inputs and returning spatial indicators. These do not complete HRA, IIA, flood assessment or ecological surveys. |
| Local Area Energy Planning / Energy Systems Catapult methods | Energy pathways, spatial investment priorities and timing | Import available LAEP and network-provider outputs as constraints/dependencies. These are an evidence/process family, not an assumed public executable API or proof of connection capacity. |
| Planning Data platform plus authoritative council/environmental sources | Planning constraints and baseline datasets | Build source-specific acquisition adapters with coverage and freshness checks. No result does not establish absence of a constraint. |
| PlaceMaker and ArcGIS Urban | Commercial site assessment, scenario visualisation and consultation workflows | Useful comparators and optional partner export routes. Do not procure or make either a runtime dependency. Verify contractual data-export/API rights before integration. |
| DVC or Snakemake | Versioned data and repeatable pipeline execution | Choose one initial execution approach. DVC can track large inputs and pipeline stages; Snakemake can organise dependency-driven workflows. Avoid duplicating orchestration systems. |

External primary documentation:

- QGIS Processing: https://docs.qgis.org/4.4/en/docs/user_manual/processing/standalone.html
- DuckDB Spatial: https://duckdb.org/docs/current/core_extensions/spatial/overview
- r5r: https://ipea.github.io/r5r/
- Conveyal: https://docs.conveyal.com/analysis/regional
- OTP scope: https://docs.opentripplanner.org/en/latest/Analysis/
- WERTM: https://www.westofengland-ca.gov.uk/what-we-do/transport/transport-modelling/
- AequilibraE: https://aequilibrae.com/latest/python/index.html
- QUANT: https://www.turing.ac.uk/research/research-projects/quantitative-urban-analytics-quant
- UrbanSim: https://cloud.urbansim.com/docs/general/documentation/urbansim.html
- PCT: https://www.pct.bike/about.html
- ActDev: https://actdev.cyipt.bike/report/
- TAG: https://www.gov.uk/guidance/transport-analysis-guidance
- Urban InVEST: https://naturalcapitalalliance.stanford.edu/invest/urban-invest
- LAEP: https://es.catapult.org.uk/tools-and-labs/local-area-energy-plans/
- Planning Data: https://www.planning.data.gov.uk/docs
- PlaceMaker: https://www.urbanintelligence.co.uk/product-page
- ArcGIS Urban: https://doc.esri.com/en/arcgis-urban/latest/get-started/get-started-what-is-urban.html
- DVC: https://doc.dvc.org/user-guide/pipelines/defining-pipelines
- Snakemake: https://snakemake.readthedocs.io/en/stable/
- NISMOD, a further cross-sector modelling architecture precedent: https://www.itrc.org.uk/nismod/

### Custom WECA tooling to build around those components

1. **Regional evidence catalogue:** reconcile four-authority plans, source versions, official codes, settlement roles, geography and plan periods.
2. **Network integration:** join SATN, KRN, transport corridors, growth areas, service destinations and safety evidence while retaining their different meanings and status.
3. **Funding and delivery ledger:** reconcile JLTP4, CRSTS, TCR and the Local Transport Delivery Plan, with shared scheme IDs, funding allocations, actual spend, deadlines and delivery changes.
4. **Regional infrastructure adapter:** map reviewed growth assumptions into the approved sequencing model. Resolve cross-boundary asset identity so a school, works or project is counted once. Preserve each council's evidence and separate regional scenario assumptions.
5. **Scenario compiler:** compare consistent housing/jobs distributions, network/service changes, environmental effects and infrastructure dependencies to 2060. Do not represent employment demand as dwelling demand. Add separately reviewed sector-demand methods where required.
6. **Evidence and decision trace:** connect policies and claims to model runs, assumptions and sources, using Justification if the pilot supports it. Mark affected outputs for review when inputs change.
7. **Strategy publisher:** generate the independent SDS, strategic maps, alternatives comparison, delivery programme, monitoring framework and consultation export from accepted evidence and decisions.

Use adapters and pinned CLI/file contracts first. Do not merge the existing repositories, rewrite their engines in one language, couple to private functions, or scrape their presentation HTML as the data interface. Proposed package names such as `adapters/satn`, `adapters/krn`, `adapters/sequencing`, `weca/funding` and `weca/scenarios` describe new work, not existing APIs.

Every interchange bundle should identify producer repository/revision, schema version, run/scenario ID, source snapshot IDs and hashes, data vintage, geographic scope, coordinate system, units, feature/asset IDs, evidence status, licence and validation results. Namespace IDs by producer and retain explicit crosswalks. Link spatial coincidence to a candidate relationship, not automatically to a confirmed service catchment or network connection.

First integrated proof: choose a bounded B&NES pilot from verified evidence; import its approved sequencing case, SATN candidates and KRN context; link one sourced transport intervention and its funding without double counting; compare existing/committed provision against a clearly labelled alternative. Add accessibility results only after the routing pilot is validated. Produce a traceable strategy extract and unresolved-evidence list. Use fictional capacity data only in a separate labelled fixture. Extend to all four authorities after this contract works.

The research deliverable must identify what to reuse unchanged, what needs an adapter, what needs new WECA code, what requires externally supplied specialist results, and what should be deferred. Design custom WECA tooling without claiming to automate professional judgement or statutory adoption.

## Core data model

Define versioned entities for Source, Requirement, Geography, Indicator, Need, Capacity, GrowthArea, Scenario, InfrastructureIntervention, Dependency, Assessment, Policy, Decision and MonitoringMeasure.

Every derived claim must link to its source inputs, transformation and assumptions. Source records need stable ID, publisher, title, URL, document date, retrieval date, version/hash when available, locator, licence, geographic scope and review status.

Record units, reference year, price base for costs, coordinate system, missingness, uncertainty and status. Preserve source files where permitted. Keep restricted data out of public exports. Validate every geographic join and document allocation/aggregation rules.

Separate empirical facts, official requirements, modelling assumptions, policy preferences, professional judgements and decisions. An LLM may assist extraction and drafting but must not invent quantitative inputs, silently assign scores or make unrecorded policy choices.

## Analysis requirements

- Deterministic calculations: identical versioned data, rules, configuration and software produce identical analytical results. Pin dependencies, control stochastic seeds where needed, and record a run manifest. Keep publication timestamps outside deterministic result hashes.
- Missing data stays unknown. Never convert missing data to zero impact or a favourable rating.
- Preserve criterion-level results. If using a composite score, publish normalisation, weights, thresholds, correlation/double-counting checks and sensitivity. Do not force every decision into a composite score.
- Classify constraints according to the applicable tests. Do not let a weighted benefit override a legal constraint, or assume every designation is an absolute prohibition.
- Compare credible spatial alternatives at equivalent levels of detail and comparable growth totals/time periods. Explain capacity shortfalls and why an alternative is considered reasonable or excluded.
- Model a changing reference baseline. Distinguish already delivered development, existing commitments, assumptions about future development and new strategic choices. Avoid overlap and double counting.
- Test demand ranges, build-out rates, infrastructure delay, service funding, climate conditions and different stated policy priorities. Show when the preferred outcome changes.
- Assess cumulative and distributional effects. Show benefits and burdens by area and relevant population group where evidence permits. Include rural access and disability needs. Do not invent granular demographic effects from coarse data.
- Maintain an IIA evidence crosswalk and separate HRA workstream. Identify professional assessment needs. Automated screening must not be represented as formal assessment completion.

Candidate scenario families include urban regeneration/intensification, existing sustainable transport corridors, growth enabled by new infrastructure, distributed towns/villages and mixed alternatives. These are starting hypotheses. Do not preselect a winner or construct straw-man alternatives.

## Accessibility and infrastructure

Read the current DfT connectivity methodology and application guidance before implementation. Do not subtract or directly compare separately normalised mode scores, treat driving connectivity as sustainable accessibility, or equate opportunity-to-travel with observed travel behaviour. Record spatial resolution and baseline dates.

Supplement connectivity scores with route quality, continuity, crossings, gradients, wheelchair access, service frequency, operating hours, fares and safety evidence where available. Clearly label unavailable components and proxies. Do not claim unvalidated routing calculations reproduce DfT’s model.

For each scenario distinguish existing infrastructure, committed funded infrastructure and conditional/aspirational infrastructure. A proposal must not count as an operating service. Track shared capacity, cumulative demand, capital and revenue costs, maintenance, providers, funding confidence, enabling works, delivery windows and risks.

Express growth phasing through dependencies. Show what can proceed, what depends on infrastructure, and the consequence of delay or non-delivery. Explain the legal and operational mechanism required to implement any proposed trigger. Do not assume the SDS itself secures funding or imposes a particular planning condition.

## Repository and exports

Organise around these functions, adapting the folders to the existing project:

- `research/`: precedents, legal requirements, unresolved questions and source register.
- `data/`: manifests, raw permitted inputs, harmonised evidence and schemas.
- `methods/`: assessment specifications and reviewed assumptions.
- `scenarios/`: explicit versioned configurations.
- `src/`: ingestion, reconciliation, calculation, appraisal and publication.
- `tests/`: meaningful analytical and data-quality checks.
- `strategy/`: draft chapters, policies, key diagram definitions and decision records.
- `outputs/`: generated maps, tables, reports and monitoring results.

Expose documented commands for validating data, building the baseline, running scenarios and publishing a strategy bundle. Choose exact commands after inspecting the implementation environment.

The draft SDS should contain: status and scope; baseline and needs; vision and measurable outcomes; alternatives and selection rationale; regional spatial strategy and key diagram; strategic housing/economic distribution; thematic and place-based strategic policies; infrastructure and phasing; assessment findings; delivery and monitoring.

Each policy needs an ID, intent, operative wording, geography, justification, evidence references, dependencies, delivery actor, indicator and unresolved issues. Clearly distinguish authorial proposals from official policy.

## First working implementation

After the research/design milestone, implement a vertical slice covering source registration, a small baseline, two alternative scenarios, a shared infrastructure dependency, comparative assessment and a generated strategy extract.

Use verified real data where feasible. Synthetic fixtures must be unmistakably labelled and excluded from real regional conclusions. Do not delay all engineering until every regional dataset is available.

Meaningful checks must cover missing inputs, duplicate commitments, geographic overlaps, unit/year consistency, reconciled totals, unfunded-infrastructure treatment, traceability and repeatability. Include a case where a changed policy assumption changes an outcome and a case where missing evidence prevents a conclusion.

Then extend to regional coverage and the full draft. Keep a visible completion matrix for data coverage, methods, topic review, assessment status and remaining policy decisions. Do not claim completion based on generated chapter count.

## Definition of success

A reader can inspect each major spatial choice, see the credible alternatives, reproduce its calculations, understand the policy preferences involved and identify the infrastructure and evidence on which delivery depends. The output is a coherent independent draft SDS with clearly stated limitations.

Prepare a short early-engagement export in time for WECA’s verified deadline. Continue the main strategy project beyond that export. Do not submit, email, publish externally or create a remote repository unless authorised.

## Initial primary sources

- WECA SDS: https://www.westofengland-ca.gov.uk/about-us/our-strategy/spatial-development-strategy/
- Draft objectives: https://www.westofengland-ca.gov.uk/about-us/our-strategy/spatial-development-strategy/vision-objectives-priorities/
- Evidence: https://www.westofengland-ca.gov.uk/about-us/our-strategy/spatial-development-strategy/evidence/
- IIA: https://www.westofengland-ca.gov.uk/about-us/our-strategy/spatial-development-strategy/iia/
- New SDS duty and geographies: https://assets.publishing.service.gov.uk/media/6b103030aff8a57535c6963c/Spatial_development_strategies_consultation_response.pdf
- London Plan: https://www.london.gov.uk/programmes-strategies/planning/london-plan/the-london-plan-2021-online/chapter-1-good-growth
- London infrastructure/design: https://www.london.gov.uk/programmes-strategies/planning/london-plan/the-london-plan-2021-online/chapter-3-design
- London monitoring: https://www.london.gov.uk/programmes-strategies/planning/london-plan/the-london-plan-2021-online/chapter-12-monitoring
- NPF4: https://www.gov.scot/publications/national-planning-framework-4/
- Future Wales: https://www.gov.wales/future-wales-national-plan-2040
- Places for Everyone: https://www.greatermanchester-ca.gov.uk/what-we-do/planning-and-housing/strategic-planning/places-for-everyone/
- JSP inspectors: https://www.n-somerset.gov.uk/sites/default/files/2022-03/G14%20-%20inspector%E2%80%99s%20letter%20%E2%80%93%20joint%20spatial%20plan.pdf
- DfT connectivity: https://www.gov.uk/guidance/connectivity-tool
- DfT application: https://connectivity-tool.dft.gov.uk/help/applying-connectivity-tool

Begin now with the research and specification milestone. Produce concrete files, record the decisions and evidence gaps, and progress to the working vertical slice where the evidence supports it.


## Required regional transport and funding evidence

Include JLTP4, CRSTS, Transport for City Regions (TCR) and the Local Transport Delivery Plan explicitly in the evidence audit and analytical model.

| Evidence | Role in the SDS project |
|---|---|
| JLTP4, 2020–2036 | Existing regional transport policy, scheme proposals and monitoring framework. Test current relevance and delivery status. |
| CRSTS | Existing transport investment programme, approved schemes, grant conditions, revised scope, delivery dates and outstanding commitments. |
| TCR | Successor funding settlement and programme choices. Separate funding already assigned to existing schemes from funding potentially available for additional interventions. |
| Local Transport Delivery Plan | Reconcile the contemporary delivery programme with the funding settlements and strategic transport policies. |

DfT publishes a £752 million West of England TCR settlement, principally covering 2027/28–2031/32 with some funding brought forward. This is the total settlement, not a measure of uncommitted funding. WECA committee material records more than £140 million of TCR funding for completion of the CRSTS programme. Establish the latest exact amount, approvals and conditions from the underlying decisions before computing available headroom. The November 2026 decision approves submission of the full Local Transport Delivery Plan to DfT. Submission must not be represented as DfT approval.

Build a scheme-level and funding-stream-level ledger with stable identifiers, location, scope, policy references, current cost estimate and price base, spend to date, remaining cost, funding source, allocation, grant award/drawdown approval, conditions, capital/revenue split, operating/maintenance costs, delivery date, dependencies and source decision. Keep funding approval and delivery status as separate fields. Track superseded decisions and scope changes without erasing history.

Reconcile CRSTS/TCR overlap. Do not add whole programme totals together and treat the sum as money available for new growth. Distinguish regional settlement, programme allocation, scheme approval, expenditure and physical completion. Do not subtract cumulative expenditure twice from already-net remaining balances. Record contingencies, earmarks, funding gaps and the scope/date of every balance.

Check funding eligibility and geographic coverage separately from the four-authority SDS geography, particularly for North Somerset. Do not assume an existing settlement automatically applies identically across the expanded planning area. Keep spending deadlines distinct from physical completion dates. Do not assume the post-2032 funding required by a strategy to 2060 is secured.

The analytical question is: which growth scenarios can existing and committed investment support, what extra infrastructure do they require, and what funding and timing gaps remain?

Primary sources added on 17 December 2026:

- Adopted JLTP4: https://travelwest.info/app/uploads/2020/05/JLTP4-Adopted-Joint-Local-Transport-Plan-4.pdf (relevant policy, programme and monitoring passages reviewed).
- DfT CRSTS delivery plans: https://www.gov.uk/government/publications/city-region-sustainable-transport-settlements-confirmed-delivery-plans-and-funding-allocations (source identified; underlying grant letters to be reviewed).
- DfT TCR allocations: https://www.gov.uk/government/publications/transport-for-city-regions-funding-allocations/transport-for-city-regions-funding-allocations (allocation table read).
- WECA January 2026 committee: https://westofengland-ca.moderngov.co.uk/ieListDocuments.aspx?CId=192&MId=723&Ver=4 (indexed official minutes record TCR funding for CRSTS completion; detailed ledger reconciliation outstanding).
- Full Local Transport Delivery Plan submission decision: https://westofengland-ca.moderngov.co.uk/ieDecisionDetails.aspx?ID=1548 (indexed official decision text; direct retrieval failed).
