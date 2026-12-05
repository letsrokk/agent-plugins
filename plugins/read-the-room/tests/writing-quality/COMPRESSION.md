# Startup guidance compression

The startup payload fell from 9,970 to 8,005 bytes: a reduction of 1,965 bytes, or 19.7%. It is also 373 bytes (4.5%) smaller than the 8,378-byte payload before the writing-quality changes. Measurements use `Buffer.byteLength(sessionContext())` at the same checkout path; installed paths can change the absolute size.

The comparison found no material loss in the sampled outputs. Most paired reviews tied, with one preference in each direction. This supports retaining the shorter guidance, not a guarantee that all future writing will be equivalent.

## What changed

The concrete-wording rules now sit with the clarity, simplicity, brevity, and humanity principles they refine. This removes repetition about uncertainty, familiar verbs, terminology, praise, and sentence rhythm. The agent guide keeps its response contracts but removes a longer example and repeated final-answer instructions. No core rule moved into an unloaded reference, and no hooks or channel-loading behavior changed.

A semantic review found no material lost constraints or contradictions. It checked factual and authorization boundaries, guide reads and reuse after compaction, supported interpretation, uncertainty, ordinary writing devices, agent-owned work, failures, and final-answer structure. The final targeted review also inspected both sets of agent samples and all ten new-case outputs, with no material preservation or scope findings.

## Comparison

The uncompressed reference is commit `45b9253f1857f54b784deebbacebd4db3249f246`. Its 54 saved outputs from the [original study](README.md) were reused after verifying that their supplied instruction hashes and task payloads matched the uncompressed policy. Five new tasks, one per channel, added ten fresh uncompressed outputs. Each compressed candidate ran the original tasks and new tasks in separate channel batches, twice each.

The final comparison contains 32 tasks and 64 paired outputs. Each pair received two fresh blinded reviews with reversed labels, using the same model, effort, reviewer instructions, and criteria as the original study. Results count agreement across both review passes; different preferences count as disagreement.

| Channel | Compressed preferred | Uncompressed preferred | Tied | Reviewers disagreed |
| --- | ---: | ---: | ---: | ---: |
| Agent responses | 0 | 0 | 11 | 1 |
| Version control | 0 | 0 | 11 | 1 |
| Issue trackers | 1 | 0 | 10 | 1 |
| Documentation | 0 | 1 | 12 | 1 |
| Chat | 0 | 0 | 13 | 1 |
| Total | 1 | 1 | 57 | 5 |

Neither review pass flagged a factual regression in a final compressed sample. One reviewer flagged an unsupported assertion about the previous retry behavior in an uncompressed MR sample. The agreed preference for the uncompressed setup procedure concerned placing its stopping condition alongside the command rather than before the steps; both retained the condition. The compressed issue reply was preferred for confirming inspection without repeating the parent or implying a fix or runtime test.

Among the ten new-case pairs, eight tied, one favored compression, and one had reviewer disagreement. The new tasks cover a partial-success completion, ticket-prefixed MR, confirmed-but-unfixed issue reply, runbook with an observed failed check, and customer recovery update. Commands, warnings, permissions, ticket prefixes, unknown causes, and verification limits remained intact in the inspected final samples.

## Refinement

Three compressed candidates were generated:

1. `compressed`: the first consolidation. A manual check found a test report that put passing checks before an unresolved failure.
2. `compressed2`: added a broad failure-first instruction. Blind review then preferred the uncompressed version of both new completion summaries because they led with the delivered fix instead of an unrelated test failure.
3. `compressed3`: scoped failure priority to reports of check results. The final samples lead test reports with failures while retaining the delivered fix first in completion summaries and failures first within their verification paragraph. This is the retained policy.

No policy edits followed the final comparison. Cosmetic preferences were retained as evidence rather than repeatedly tuning the guidance to eliminate every losing sample.

## Evidence and limits

[compression.json](compression.json) contains the five frozen new prompts, all 202 newly generated artifacts across candidates, references to the 54 reused outputs, policy hashes, and 256 judgments from the second and final candidates. The first candidate's failure was observed manually. The final comparison accounts for 128 of those judgments. Original prompt text and criteria remain unchanged in [prompts.json](prompts.json).

The [recorded method](method.json) still applies: Codex CLI 0.174.0, `gpt-6.1-sol`, medium effort, isolated conversations, supplied policy and guides, no tool calls, and randomized labels with a reversed second pass. New prompts ran separately from the original channel batches under the same generation wrapper. `compression.json` records each phase's actual instruction and task hashes, and its file hashes identify the final compressed policy. Original-study hashes remain historical.

Two trials on one model and a reviewer using the same model do not establish cross-model reliability or statistical equivalence. New tasks were defined before compression, but their observed failures informed the subsequent refinements. The final tasks are therefore checks of this revision, not an untouched holdout study. Live host routing and token counts were not evaluated; the size results measure bytes.

## Verification

On the final policy, `npm test` passed all 42 repository tests and `npm run validate` passed. From the plugin root, `node scripts/test.js` passed all 13 tests and `node scripts/validate.js` passed. Evidence checks verified the reused instruction hashes, unchanged task payloads, final policy hashes, byte count, pair totals, and factual flags. Package checks establish loading and validity, not writing quality.
