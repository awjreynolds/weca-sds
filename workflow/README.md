# From a source to a policy

Proposed workflow for later research and drafting. Adapt the [Local Plan sequencing work order](https://github.com/awjreynolds/local-plan-sequencing/blob/6f209f7f504cb72af5065477289cd4c9b2159bf0/workflow/README.md) using the [regional checks](../TOOLING.md). Start in [the case](../cases/west-of-england/CASE.md). Keep compact records there until volume warrants separate registers. Use stable IDs across all files.

## 1. Choose a question

Read the last handover, open decisions and intended policy question. Before examining individual sites, state the regional alternative, affected councils, excluded populations and evidence needed to reject the idea. Name one claim whose answer changes the strategy. State what would disprove the proposed change. A coordinator reconciles shared identifiers, totals, sources and draft wording. If several agents contribute, give each a distinct review file and scope.

## 2. Inventory before interpretation

Record the scope by council, plan stage, topic, time and geography, including omissions. Retain permitted originals under the case's ignored sources directory. Keep restricted material in approved storage. Record source ID, publisher, title, date, URL, retrieval date, SHA-256, rights, version and locator. Record blocked requests and alternatives tried. Give changed bytes a new version.

For each claim record ID, source version, page or field, excerpt or marked paraphrase, units, period, coverage, exceptions, contrary evidence and the agent's proposed use. Distinguish source wording from inference. A human reviewer accepts, qualifies or rejects a specific interpretation for a named use. Bundle related claims for review. Pending claims support questions and provisional prose only.

## 3. Build and test

First match all four plan versions, transfers and shared services. Assign one reviewed regional identity to each confirmed asset. Record unresolved aliases and residual demand. Compare rates with static totals and reconcile the unphased balance. An agent checks each transformation. A different reader tests the strongest competing explanation. Record the named future, scenario, baseline, input IDs, assumption owners, code revisions, configuration, commands and output hashes in a fresh run directory. Keep a tracked, rights-cleared summary. Reject silent substitutions, stale approvals and synthetic rows in real results.

Use a separate copy of each sequencing case. From the pinned Local Plan sequencing checkout, set CASE to the case folder and RUN to a new output directory. First run the following rehearsal with the supplied fictional case.

```sh
CASE=examples/officer-mini-case
RUN=$(mktemp -d)/result
python3 scripts/check_council.py "$CASE" --source-bound &&
python3 scripts/sequence_plan.py --input "$CASE/inputs/plan.json" --output-dir "$RUN"
```

For real cases, change CASE and choose a fresh RUN. Stop reliance on the affected result after a failed check. Record the failure and next evidence step. Inspect phase dates and capacity periods even after success. Reconcile shared assets across cases before regional calculation. The [local checks](../research/local-contracts.md) explain current limits.

## 4. Challenge the draft

Once drafting begins, propose a specific edit to the strategy with policy ID, source or run IDs and unresolved consequences. Show effects on all four authorities. Preserve accepted text until its replacement receives review. A second reader reopens the originals, recalculates material totals, tests the strongest rival future and checks the diagram against the text. Record the challenge, response, remaining gaps and affected populations. A self-check must identify itself.

## 5. Decide and resume

Present the author with the question, recommendation, best alternative, consequences of delay and evidence most likely to reverse the choice. Record a decision only after a real answer. Include decision ID, author, date, alternatives, reason, scope, evidence versions, affected text and reopening trigger. Keep professional and statutory approvals separate.

Link each accepted interpretation to its exact text and source hashes. On a change to either, flag dependent scenarios, maps and paragraphs for review. Preserve the old version and rerun affected checks before reusing the result. End each session with the changed passage, evidence status, tests, open judgement and next unblocked task. Continue useful independent work during review.

## Delegation and review record

Apply the [project model strategy](../AGENTS.md#model-selection-for-this-project) when assigning work. Separate extraction from interpretation. Send the source list, one question, acceptance test, owned files, project constraints and the user's applicable authorisation. Keep evidence and unrelated private context out of other projects.

For each delegated task, record the question, author or reviewer role, selected model and effort, evidence version, result and limitations in the case handover. For a fallback or escalation record the reason and actual setting, or mark the setting unverified. For a material dispute give the independent reviewer the sources and competing readings. Require a reproducible test or an explicit unresolved gap. The human author retains the policy choice.
