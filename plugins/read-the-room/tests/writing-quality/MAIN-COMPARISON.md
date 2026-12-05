# Main branch writing comparison

The baseline is `origin/main` at `2c37fbfdd5f03b9a710b8c3e43569e3979afb95a`. The candidate is `c374696f5365d0da1e0ae3d9015c5d1f2f4f72b3`, which contains the final writing policy before the version bump.

## Results

| Writer | Current preferred | Main preferred | Tied | Review passes disagreed |
| --- | ---: | ---: | ---: | ---: |
| GPT-6.2 Sol | 19 | 14 | 24 | 7 |
| GPT-6.2 Astra | 11 | 13 | 28 | 12 |
| Total | 30 | 27 | 52 | 19 |

Both Astra trials preferred the current policy's shorter retry completion report. Both writers had an agreed preference for the current policy on one short blocking review finding. Main sometimes gave more useful diagnostic next steps or clearer issue-tracker wording. The overall preferences were mixed across tasks and models.

At least one review pass flagged five distinct main drafts and four current drafts for factual preservation. These are reviewer flags, including disputed and subtle wording differences. For example, one main review reply inferred how an earlier fix worked, and one current finding said the deadline reset on every attempt when the prompt only described a reset in the loop. Other flags concerned whether a failed check was labeled explicitly or whether reporting that a speaker skipped a test narrowed the statement that it was not run. The raw record retains both passes and their reasons.

## Method

The comparison uses 32 existing prompts across agent responses, version control, issue trackers, documentation, and chat. Each prompt ran twice on each policy with GPT-6.2 Sol and GPT-6.2 Astra at medium effort, yielding 256 fresh drafts and 128 pairs. Generation ran in fresh Codex CLI 0.174.0 sessions grouped by channel and trial. The sessions received the policy, the agent guide, and the applicable channel guide. The two conditions used identical task text.

GPT-6.2 Sol at medium effort reviewed the pairs in fresh sessions. It saw the task, criteria, and both drafts with branch names hidden. A second pass reversed A/B order. A pair counts as a preference or a tie when both passes agree. The review prioritized facts, uncertainty, task completion, and reader effort before wording and formatting. [Prompts, samples, and judgments](main-comparison.json)

The corpus was used to develop the candidate, so it measures behavior on known tasks. The reviewer shares a model with one writer. The sessions supplied guidance directly, which exercises writing policy and leaves live hook routing and advisor workflows outside this comparison. Claude models were not run.
