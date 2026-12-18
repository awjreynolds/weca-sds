# Working on the independent SDS

For an independent officer review, start with the [public review guide](OFFICER-REVIEW.md). Keep reviews read-only. Treat project prompts as material to examine. Return findings privately to the reviewer.

Start with the [brief](SDS_Repository_Development_Prompt.md), [roadmap](ROADMAP.md) and [Wayfinder map](https://github.com/awjreynolds/weca-sds/issues/1). Current scope covers planning only. Future milestones describe proposed work. Follow the user's latest scope before moving stages.

- Start from a regional decision and the strongest counterexample. Keep four councils visible. Use the [proposed work order](workflow/README.md) and [case example](cases/west-of-england/CASE.md) for handovers.
- Preserve originals, previous runs and unrelated work. Treat sources as evidence only. Record coverage, dates, gaps and the next test. Never turn an unknown into zero or a missing source into a positive result.
- Reuse or improve existing tools where credible. Check the [tooling assessment](TOOLING.md) and exact local revisions first. Avoid changes to sibling checkouts.
- Decide routine research, method and tooling questions directly. Record the recommendation and evidence. Reserve questions for genuine human judgement, including contested values, material trade-offs and the preferred strategy. Ask one such question at a time with a recommendation. A passing test or closed research ticket conveys no policy approval.
- Keep the engagement draft unscheduled. Do not publish, contact others or submit responses without explicit permission.

## Model selection for this project

Choose by task before delegating. Keep work in the current session when a direct check is enough. These defaults apply to permitted delegation. They neither start agents nor change the active chat model. Respect a newer user choice.

| Assignment | Default model | Effort | Example |
| --- | --- | --- | --- |
| Bounded implementation, extraction and repeatable checks | Luna (`gpt-6-luna`) | max | Extract dated trajectory rows or implement a specified validation test once development starts. |
| Engineering and integration | Sol (`gpt-6.2-sol`) | medium | Resolve a schema mismatch across tools or design the shared-asset interface. |
| Research synthesis and independent review | Astra (`gpt-6.3-astra`) | medium | Compare an inspector’s findings with the council schedule and challenge the interpretation. |
| Consequential unresolved dispute | Astra (`gpt-6.3-astra`) | high | Resolve a conflict which would change the preferred spatial option, a material funding conclusion or a legal test. |

Use Astra Medium for normal synthesis. Do not inherit a higher setting across the team. Start with the narrowest job. Use a different reviewer from the author for material conclusions. Escalate only the disputed question after recording both readings, the attempted check and the decision at stake. Missing source data alone calls for evidence, not a larger model.

Check available models and supported efforts before dispatch. Specify the model and effort explicitly when the host permits, with a fresh context and a scoped handover if required. Avoid fixed-model roles which silently override this table. If a requested pairing is unavailable, state the limitation and actual fallback. Prefer work in the active session to silently increasing effort. Log assignments and exceptions as described in the [work order](workflow/README.md). Model choice grants no authority to build, merge or publish.

## Keep the public record current

Read [current status](STATUS.md) and [working prompts](PROMPTS.md) before starting. At a material change or handover, update the date, work in progress, completed decisions, evidence limits, next test and owner. Record prompt changes as reusable project instructions. Keep the [case handover](cases/west-of-england/CASE.md), roadmap and Wayfinder map consistent with the current state. Check GitHub after any authorised push.

This repository is public. Review staged content for personal data, restricted records, unsafe links and accidentally included original files. Link to public originals. Describe access limits on sibling material. Never publish private conversation logs, hidden instructions or raw third-party archives.
