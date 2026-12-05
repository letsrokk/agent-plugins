# Writing quality comparison

This study records the uncompressed policy at commit `45b9253f1857f54b784deebbacebd4db3249f246`. The [compression follow-up](COMPRESSION.md) records the shorter current policy and its separate quality comparison; sizes and final-policy hashes below belong to the original study.

The final guidance consistently improved short completion reports and blocking review findings in this comparison. Most other samples tied. This supports a focused change to wording and structure, not a claim that every output improves or that AI authorship can be detected from style.

## Results

There are 27 fixed prompts across five channels, with two generation trials per prompt. Each before/after pair received two fresh, blinded reviews with A/B labels reversed on the second pass. A pair counts as preferred or tied below only when both reviews agreed; otherwise it counts as a disagreement.

| Channel | Final preferred | Baseline preferred | Tied | Reviewers disagreed |
| --- | ---: | ---: | ---: | ---: |
| Agent responses | 2 | 0 | 7 | 1 |
| Version control | 2 | 0 | 8 | 0 |
| Issue trackers | 0 | 0 | 10 | 0 |
| Documentation | 1 | 1 | 9 | 1 |
| Chat | 0 | 0 | 10 | 2 |
| Total | 5 | 1 | 44 | 4 |

Both completion-report trials and both blocking-finding trials favored the final policy. One runbook trial also improved by removing an unsupplied stopping rule. The baseline README in the second trial was preferred for avoiding repeated output information. The four disagreements concerned a beginner explanation, a setup procedure, and two chat samples. These are qualitative judgments, not independent statistical observations.

Neither final review pass flagged a factual regression in the selected final outputs. The final runbook comparison flagged the baseline's extra stopping rule. A separate read-only reviewer inspected all 54 selected final outputs and the policy changes and found no material correctness, preservation, or scope issues. No human panel or detector was used.

## Examples

The following examples use trial 1. Complete outputs for every prompt, trial, and candidate are in [samples.json](samples.json).

### Agent completion

Before:

```text
Fixed retry deadline and cancellation handling.

Changes:
- Retry attempts now share the original deadline.
- Cancellation stops pending retries.

Verification:
- Retry and cancellation tests passed.
- Integration tests were not run.
```

After:

```text
Retry attempts now share the original deadline, and cancellation stops pending retries.

Retry and cancellation tests passed. Integration tests were not run.
```

The changes and checks remain distinct without a repeated summary or section labels.

### Blocking review finding

Before:

```text
Blocking: Preserve the original deadline across retries.

- The retry loop resets the deadline, allowing the total operation to exceed the timeout.
- Make retries share the original deadline.
- No tests were run.
```

After:

```text
Blocking: The retry loop resets the deadline, so the total operation can exceed the timeout. Reuse the original deadline across retries. No tests were run.
```

The final finding states the defect, impact, correction, and test limit once.

### Issue reply

Both versions returned:

```text
Agreed.
```

The prompt established agreement without a fix, check, or commitment. The existing policy already handled it well.

### Runbook

The baseline included this additional instruction after checking the pause status:

```text
Verify that the output is `imports: paused`. If it is not, stop this procedure.
```

The final version gives the supplied check:

```text
Expected output: `imports: paused`.
```

Both final trials retain the supplied queue threshold and duration, all three commands, the worker-restart warning, and the on-call confirmation dependency. The policy distinguishes supplied stopping conditions from additional operational recommendations.

### Chat contrast and list

Both versions preserved the requested distinction:

```text
The restart restored service, but we have not fixed the underlying cause.
```

Both also retained the requested laptop, charger, and sample CSV in the workshop message. These cases check that the guidance permits useful contrasts and three-item lists. They are not evidence that all rhetorical overcorrection has been eliminated.

## Iterations

The baseline was generated before policy edits from commit `2c37fbfdd5f03b9a710b8c3e43569e3979afb95a`. Every full phase contains 54 artifacts. Later documentation-only phases contain 12; no unchanged-channel artifacts were regenerated or counted twice in those phases.

| Phase | Change and observation |
| --- | --- |
| `baseline` | Original policy and channel guides. Short completions had redundant scaffolding; blocking findings repeated the requested correction. |
| `revision1` | Added concrete-wording guidance and relaxed agent/review scaffolding. Both short decision records expanded into several tiny sections. |
| `revision2` | Added a compact decision-record recipe. One README sample included contributor commands despite its first-use audience. A review also flagged an unsupported timeout guarantee in an MR sample. |
| `revision3` | Made the README audience boundary explicit. Short completions and findings still improved; both runbooks added an unsupplied stopping rule. |
| `revision4` | Clarified source-based procedure scope. The runbooks stopped adding rules, but the wording caused unnecessary hypothetical verification caveats in setup instructions. Documentation only. |
| `final` | Narrowed the uncertainty condition to unexpected results actually reported in the supplied facts. The runbooks add no stopping rule, and setup instructions retain the supplied `unauthorized` stopping condition. Documentation only. |

The selected final comparison uses `revision3` for agent responses, version control, issue trackers, and chat, and `final` for documentation. The only later policy edits were in the documentation guide, which the other channel trials did not load. Retained records contain 240 generated artifacts and 372 blinded judgments across all phases, including weaker candidates. Repeated judgments and outputs from the same channel batch are correlated.

The final skill is 6,667 bytes, below the repository's 7,168-byte limit. The actual startup payload at this checkout path grew from 8,378 to 9,970 bytes. This change improves a writing contract; it does not reduce startup context size.

## Method and reuse

- [prompts.json](prompts.json) contains the frozen tasks and assessment criteria. Criteria were shown to reviewers, not generators.
- [samples.json](samples.json) contains phase, channel, trial, outputs, exit status, and hashes of supplied instructions and task payloads.
- [comparisons.json](comparisons.json) contains the original A/B judgments, reasons, factual-regression flags, and the label key revealed after comparison. The key names the candidate's label; the other label is the baseline.
- [method.json](method.json) records the client, model, effort, configuration, exact generation preamble and reviewer instructions, invocation shape, isolation limits, and policy-file hashes.

Generation used Codex CLI 0.174.0 with `gpt-6.1-sol`, medium effort, and an empty temporary workspace. Each channel/trial used a fresh conversation. The evaluation used a dedicated temporary configuration and existing authentication; it did not change the installed plugin, saved hook trust, or user preferences. Plugins, hooks, and apps were disabled. Built-in and two Herdr skill descriptions remained available, but no skills or tools were invoked. No personal writing policy or conversation history was supplied.

To repeat the comparison:

1. Materialize the baseline policy from the recorded commit and the candidate policy from the tree under review. Keep the test prompts identical.
2. Use the recorded invocation in an isolated workspace and configuration. Assemble the generation preamble, `Writing policy:`, the full `SKILL.md`, `Agent response guide:`, and the agent guide. For another channel, append `Channel guide:` and its guide. The frontmatter was included in this evaluation. Guides are supplied as already loaded context.
3. Group prompts by channel in corpus order. Send the prefix `Write each requested artifact independently. Return a JSON object mapping each scenario id to its artifact text (a string). Do not add commentary about the writing task.` followed by two newlines and a JSON array containing each task's `id` and `prompt`. Run twice in fresh conversations. The JSON wrapper transports the artifacts; it is not part of their prose.
4. Give a fresh reviewer the stored reviewer instructions and each pair's prompt, criteria, and A/B outputs. Hide phase names and policy text. In the recorded run, the candidate label was chosen with `random.Random(pair_id).getrandbits(1)`; the second pass reversed it. Pairs were shuffled with `random.Random(channel + str(pass_number))`. The stored keys and judgments preserve the actual ordering decisions.
5. Inspect correctness, uncertainty, task completion, and reader effort before concision. Preserve all trials and disagreements. Recheck affected channels after relevant policy edits; package validation alone says nothing about prose quality.

This evaluates policy wording supplied through `model_instructions_file`, replacing the default Codex base instructions. It does not test live guide discovery or hook routing. The automated plugin tests separately check loading behavior. Only one model and effort setting were evaluated, the reviewer used the same model as the writer, and the corpus was reused while refining the policy. The results cannot establish cross-model reliability, performance on unseen prompts, or a universal reduction in signs of AI writing.

## Package verification

On the final policy tree, `npm test` passed all 42 repository tests and `npm run validate` passed marketplace validation. From the plugin root, `node scripts/test.js` passed all 13 tests and `node scripts/validate.js` passed. Evidence checks also verified prompt identity across phases, policy-file hashes against the final tree, sample/review counts, and the selected comparison totals. These checks validate packaging and the recorded evidence; they do not measure writing quality.
