# What to reuse, change and build

Recommendation for scoping, 18 December 2026. Keep the approved sequencing engine for compatible infrastructure questions. Spend the first regional effort on matching records, tracing assumptions and testing alternatives. Decide on software after the [four-council sample](research/inventory/README.md) and a shared-provider check.

## What changed upstream

The [merged sequencing repair](https://github.com/awjreynolds/local-plan-sequencing/pull/1) adds checks for retained text excerpts, inconsistent demand rates, possible duplicate assets and incomplete occupation coverage. All 88 local tests passed. The B&NES comparison preserved the original results, including 16 assets, 153 actions and no dated rows. Two exports gained three blank coverage fields. The other six files matched byte for byte.

Use [the repaired version](https://github.com/awjreynolds/local-plan-sequencing/commit/b7d3601def5655d3f49d849e2e274242c008254d) for future checks. A text match does not establish meaning. Different names still need provider identity checks. Missing dates still require evidence.

## Where the earlier version broke down

I ran the [fictional officer example](https://github.com/awjreynolds/local-plan-sequencing/tree/6f209f7f504cb72af5065477289cd4c9b2159bf0/examples/officer-mini-case) with Python 3.15.1. Each test started from a fresh temporary copy named officer-mini-case. I changed one assumption or record relationship at a time, ran the [source check and runner](workflow/README.md), and read dated-sequencing.csv. The shared school starts with 100 places, 80 pupils and no reservations. At the 2032 event, two phases of 15 homes at one pupil each give 100 − 80 − 30 = −10 places. All figures in this section are fictional.

| Change from control | Observed result | SDS consequence |
| --- | --- | --- |
| None | Both commands passed. The shortfall of 10 in 2032 became 9 spare in 2034 after an extension and one further home. | Keep this arithmetic and the separate unresolved wastewater trigger. |
| Append text to the provider original | The source check stopped on the hash mismatch. | Retain version checks before every run. |
| Mark the extension unfunded | Both commands passed. The 2034 result fell to a shortfall of 11. | Reuse the funding condition. Check operating budgets separately. |
| Replace the first ledger quote with a statement of 900 homes instead of 15, preserving the locator | Both commands passed. The calculations stayed unchanged. | A valid citation structure supplies no check on meaning. Match excerpts and review context before accepting the claim. |
| Change B’s rate from 1 to 0.2, keeping the same evidence and static demand | Both commands passed. The 2032 result switched to 2 spare places. | Reconcile the rate, mix, static demand and phased calculations back to the cited method. Require a separate version for a sensitivity. |
| Copy the school and its capacity period under new IDs, relink B to the copy | Both commands passed. Each ID showed 5 spare places in 2032. | Resolve real asset identity and background demand before calling the engine. Namespacing alone hides a shortage. |
| Remove B’s final one-home phase | Both commands passed. Dated output stopped in 2032, before the extension. | Reconcile included homes against the trajectory. Show unphased demand and the final supported date. Later years stay unknown. |

The [case checker](https://github.com/awjreynolds/local-plan-sequencing/blob/6f209f7f504cb72af5065477289cd4c9b2159bf0/scripts/check_council.py#L159-L271) checks records and references. The [model](https://github.com/awjreynolds/local-plan-sequencing/blob/6f209f7f504cb72af5065477289cd4c9b2159bf0/scripts/infrastructure_model.py#L449-L461) limits event dates to the scenario. These limits suit a bounded case. They leave regional completeness and review to the caller. The [B&NES check](research/local-contracts.md) also reproduced eight outputs without establishing dated capacity.

## Reuse assessment

| Existing capability | Use or improve | Proof required before relying on the result |
| --- | --- | --- |
| [Local Plan sequencing](research/local-contracts.md), local folder ../localplan | Keep source registration, council inventories, qualitative constraints, shared demand, intervention and phase arithmetic. Propose common rate and trajectory diagnostics upstream. | The control above still works. A partial trajectory reports its residual. Unknown upper bounds survive. The runner never receives employment expressed as homes. |
| Local research additions in ../localplan/scripts | Inspect infrastructure_assertions.py for quote and review hashes, build_assessment_contract.py for topic coverage, build_cross_boundary_geography.py for boundary checks. Prefer a portable upstream export. | All three were untracked locally at review. No clean clone dependency until versioned, licensed and tested outside B&NES. A changed interpretation must reopen the review even with an unchanged PDF. |
| [Transport study](https://github.com/awjreynolds/tcr/tree/773fd814247d049e720293cf394a64a30db6fe2a/tools), ../tcr | Reuse evidence.py, meeting discovery, source index, programme histories and dated ledgers. The register validator reported 17,237 source observations and 1,970 recorded failures. | Preserve failed retrievals. Update the October cut-off, inspect subsequent decisions and reconcile the [£25m difference](research/funding-and-powers.md). Observations do not count unique reviewed documents. |
| [SATN and KRN](research/local-contracts.md), ../banes-satn and ../agentic-krn-compiler | Import versioned network decisions and exclusions. Run the existing compilers only when a changed network assumption needs a new export. | Reject mixed SATN modes. Preserve KRN flags and service dates. A candidate line or a bus route supplies no evidence of frequencies, accessible crossings or funded operation. |
| [Closure planner](https://github.com/awjreynolds/weca-bus-network/tree/c91b8e971e56c0f4d21542285d3c9b0e5a5069db), [collision map](https://github.com/awjreynolds/england-wales-collision-map/tree/1caa05a72c7c1ea947c0653d9e0a66f743cabfd0), [ATM](https://github.com/awjreynolds/atm-prioritisation/tree/6313c479d62fa1670ba77612eecb938a2dec20fd) | Reuse documented disruption cases, reported collision context and route review patterns. README review only. | Check network coverage, calendar, licensing and exposure. Require validated routing for access and specialist modelling for network demand. |
| [Justification](https://github.com/awjreynolds/justification/tree/bfc688c07860300af80cff874fc770f84c781e48), ../justification | Test its existing evidence and change tracing before building another graph. The local demonstration stopped on missing yaml. Node 24.14.1 was below the documented 24.21.0 floor. | Use an isolated supported environment later. Change a source and trace only the affected claims, diagrams, runs and policy paragraphs. Confirm portable exports. Keep a simple ID table if sufficient. |

## Where human review might fail

- A queue sorted by severity of dated breaches favours places with better records. Keep a second list of missing evidence able to reverse the regional comparison. Review both by council and topic.
- One coordinator editing every source and model input becomes a bottleneck. Give each council a reviewed export. Assign one regional owner for shared records and competing claims. Never overwrite another council’s figure to force agreement.
- A human asked to approve every extracted line risks missing decisive changes. Group routine evidence by use. Escalate contested interpretations, changed assumptions which reverse a conclusion, exclusions and policy trade-offs. Require a second reader for material findings.
- The official planning process includes community, provider and elected judgements. A conversation with the project author supplies none of these. Keep a participation record, identify voices missing from the evidence and make unresolved disagreements visible.

## Proposed regional work in dependency order

| Gap and proposed owner | Smallest useful output | Acceptance test |
| --- | --- | --- |
| 1. Regional analyst, plan versions and identities | A reviewed table mapping local IDs and versions to components, common assets, interventions and transfer records. Keep candidate matches separate. | Bristol and its successor plan share a commitment once. Two authorities using one school reproduce the control deficit. Unmatched demand stays visible. |
| 2. Evidence lead, coverage and review | A matrix of authority, topic, source, claim, decision and affected paragraph. Record independent review, disputes, expiry, supersession and gaps. Link to existing registers. | Changing an approved yield reopens its assumptions and dependent conclusions. A missing council cannot look better through fewer recorded harms. |
| 3. Modelling and finance leads, consistent alternatives | One versioned comparison table for land, households, jobs, infrastructure, money and effects. Export compatible slices to existing engines. | A combined future cannot spend the same grant twice, use overlapping land twice or omit a displaced job. Show residuals, delays and missing evidence for each period. |
| 4. Strategy editor, document consistency | A crosswalk from proposed policy to diagram area, justification, delivery body, cost, monitoring measure and reopening event. Start with document review. | A changed growth total flags every affected table and map. A second reader traces a recommendation and its strongest alternative to source versions. |

For each gap, first try a reviewed table or existing export. Propose shared fixes upstream, then a thin regional adapter if meanings differ. Build a new calculation only after recording the failed example, the expected improvement, a maintenance owner and a repeatable test. Keep routing, flood studies, grid forecasts, ecology and viability with suitable providers unless validated alternatives exist. Defer a viewer, orchestration platform, new network engine and bespoke agent runtime.
