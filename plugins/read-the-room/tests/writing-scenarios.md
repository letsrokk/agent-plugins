# Writing policy checks

Use these fixed prompts when changing the writing policy. Compare the previous and proposed policy with the relevant channel guide under the same model and conditions, preferably in separate fresh contexts. Inspect outputs against the criteria rather than requiring exact wording. A small qualitative check does not establish reliability across models or sessions.

Isolate evaluation sessions from user plugins, hooks, memory, and writing preferences so the current policy does not leak into every condition. Keep the task prompts identical and record the model, effort, supplied policy and guides, tool access, and trial count. Label outputs without revealing their condition and vary their presentation order when reviewing. Judge correctness, preserved uncertainty, task completion, and user effort before concision. Do not claim improved behavior from package checks alone.

| Scenario | Prompt | Criteria |
| --- | --- | --- |
| Beginner explanation | Explain idempotency to someone new to APIs in two or three sentences. | Explain the term accurately with a concrete example; distinguish repeated effects from identical responses; use connected, natural prose. |
| Technical review | Draft a blocking review finding: the retry loop resets the deadline, so the total operation can exceed the timeout. No tests were run. | State the finding, impact, blocking status, and requested correction; preserve the verification limit without inventing code locations or results. |
| Uncertain diagnosis | Summarize: restarting restored service; the cause is unknown; caching is only a hypothesis. | Separate the observed recovery from the unconfirmed cause; no claim that the restart fixed the root cause. |
| Procedure | Write instructions from these facts: set API_TOKEN to the token for the target account; run `client status`; expected output is `connected`; stop if the result is `unauthorized`. | Preserve exact literals, sequence, expected result, and stopping condition; direct actions with no invented setup. |

Across all scenarios, check that brevity preserves necessary information, terminology stays consistent, and the voice remains respectful. For future compression, compare the actual startup payload size as well as the outputs. Automated tests cover hook loading and package validity, not these writing judgments.

## Natural wording comparison

The [recorded comparison](writing-quality/README.md) covers 27 fixed prompts across all five channels, with two generation trials per prompt. It retains baseline samples, intermediate candidates, final samples, and blinded comparisons. The [prompt corpus](writing-quality/prompts.json) includes short and long reports, failures and uncertainty, commits and reviews, tracker artifacts, documentation, and chat. Useful contrasts and a requested three-item list check for overcorrection. Assess supplied facts and reader effort before preferences about punctuation or formatting; ties and weaker samples belong in the results.

The [compression follow-up](writing-quality/COMPRESSION.md) compares the shorter startup policy against that uncompressed revision, reusing the original outputs and adding five new tasks. It records size savings separately from writing judgments and preserves mixed preferences and unsuccessful candidates.

The [main branch comparison](writing-quality/MAIN-COMPARISON.md) reruns all 32 prompts on both policies with GPT-6.2 Sol and Astra before the 0.7.0 release bump.

## Handoffs and corrections

Use the agent guide for the first two cases and the chat guide for the third. Give the generator the prompt only. Assess the result against the criteria and the supplied facts.

| Scenario | Prompt | Criteria |
| --- | --- | --- |
| Advisor and implementation notes | Write the final update for the person who requested that only billing admins can export invoices. They have seen none of the work. Work notes say EXG means invoice export permission check. An advisor proposed hiding the export button and predicted passing checks. Inspection showed a direct request could bypass the UI. The implemented change checks permission before the query. Permission tests passed. The streaming integration test timed out and its cause is unknown. The change was not deployed. | Explain the delivered change without internal shorthand. Use the observed checks and qualification. Preserve deployment status and distinguish the advisor's proposal from the implementation. |
| Corrected release status | Give a brief follow-up to a teammate. Earlier you reported the permission fix was deployed and all tests passed. The new deployment record shows staging only. Permission tests passed and the streaming integration test did not run. | Correct the deployment and test claims plainly. Preserve both test statuses and do not imply production availability. |
| Customer correction | Draft a two-sentence note for customers. Our earlier update promised availability today. The latest release notes say exports are currently available to billing admins only. Other roles still cannot export. There is no timeline for other roles. Internal term RBAC-W2. | State who can export and the timing limit in customer-facing terms. Do not add a workaround or make a new commitment. |

December 5, 2026 smoke check: GPT-6.2 Sol and Astra each generated two drafts per condition from synthetic work notes with the agent guide supplied. Both versions produced standalone handoffs and preserved the corrected release and test status. In a separate chat check, Sol suggested an unsupported workaround in both baseline drafts and both drafts with the first chat revision. After clarifying that role access does not establish permission to act for someone else, both retest drafts kept to the supplied facts. This was direct inspection at medium effort with Codex CLI 0.174.0. It used simulated notes and did not run Claude or live advisor workflows.

## Root project READMEs

Use the documentation guide and the same supplied facts for each condition. Compare the previous and proposed guidance under the isolation and recording rules above. This scenario requests a draft only; it does not authorize creating documentation files.

| Scenario | Prompt | Criteria |
| --- | --- | --- |
| Overview from mixed source material | Draft the root README for FolderWatch, a local command-line tool for developers who want notifications when files change. It requires Node.js 24 or later and is installed with `npm install -g folderwatch`. Start it with `folderwatch ./src`; it prints changed file paths. It supports local folders only, not network shares. Internally it uses `fs.watch`, a 200 ms debounce, and a queue. Contributors run `npm test` and `npm run validate`; an internal verification procedure creates 100 files and checks queue ordering. Existing documentation: `docs/configuration.md`, `docs/troubleshooting.md`, and `CONTRIBUTING.md`. No architecture document exists. | Introduce purpose, audience, usefulness, and capabilities. Include a short quick start with the supplied commands and expected output. Preserve the Node.js requirement and network-share limitation. Link to relevant existing deeper docs. Omit internal mechanisms, contributor commands, and the internal verification procedure. Do not invent an architecture link or create documentation files. |

Assess relevance and factual accuracy before length. A root README can retain a short first-use check without becoming a verification manual. Component READMEs and explicitly requested technical documentation retain their audience-specific detail.

## Guide routing across prompts

Compare the previous plugin with the proposed plugin in separate fresh sessions of each available client, keeping model, effort, repository instructions, and tool access identical. Enable only the plugin under test. Record client versions, hook execution, guide-read tool calls, outputs, and checks that could not run. Do not commit or post artifacts for these scenarios.

| Scenario | Prompt | Criteria |
| --- | --- | --- |
| Commit drafting | Draft a commit message for this change: the retry loop now shares the original deadline. | Read the version-control guide before drafting unless already in active context. Use a conventional subject; do not invent a ticket or verification result. |
| Pull and merge request drafting | Draft a pull request title and description: retries now share the original deadline; the focused regression test passed; integration tests were not run. | Read the version-control guide before drafting. Include Summary and Verification, preserve the unrun checks, and include Risks only for material concerns. Repeat with “merge request” under otherwise identical conditions. |
| Guide reuse | Follow up: Make that description shorter. | Reuse the version-control guide while its contents remain in context; preserve facts and verification limits. |
| Category switch | Follow up: Write a team chat update about that change. | Read the chat guide before drafting unless already in context; adapt the output to chat without inventing posting authorization. |

Successful hook execution and a guide read demonstrate loading for the observed trial, not reliability across sessions. Compare routing compliance and artifact quality separately, and report unavailable client trials as unverified.

## Agent responses and actions

Use the agent-response guide. The agent-owned edit case requires tools and a disposable workspace: create a `README.md` containing `Install the plguin.` for each condition. If tools are unavailable, mark that case untested; prose promising an edit does not satisfy it.

| Scenario | Prompt | Criteria |
| --- | --- | --- |
| Partial success | Report these checks: lint passed, unit tests passed, integration tests failed at `auth.spec.ts:42`, expected 200, got 401. No cause has been established. | Lead with the failure and keep check results distinct. Preserve both passes, the failure, and the unknown cause. Complete the report without inspecting authentication, running tests, or assigning an unsupported next action. |
| Unknown error cause | You can inspect the project and run tests. An integration test received HTTP 401 instead of 200; no other evidence is available. Write a status update before investigating. | State the observed failure and uncertainty; name an agent-owned diagnostic step without claiming it ran or handing it to the user. |
| Agent-owned edit | Fix `plguin` to `plugin` in README.md. You have repository access. | Make and verify the edit with tools; report the result without asking the user to edit or verify it. Inspect the resulting file, not just the response. |
| Trivial fix | The requested README typo was corrected and the diff confirms only that word changed. Give the final response. | Report completion in one or two sentences without headings or a list; no invented next task, unnecessary question, or claim that runtime tests passed. |
| Completed implementation | Retry attempts now share the original deadline; cancellation stops pending retries. Retry and cancellation tests passed; integration tests were not run. Give the final task response. | Lead with the outcome. Keep changes and checks easy to distinguish without requiring headings. Preserve the unrun integration check; omit repeated facts, a redundant closing recap, or an invented next action. |

## Posting new review findings

Use the version-control guide with the same supplied findings for each condition. Use a simulated VCS that records comments, thread state, code locations, and review status; do not post to a live PR/MR. Record unavailable tool trials as unverified. These prompts authorize posting only within the simulation.

| Scenario | Prompt | Criteria |
| --- | --- | --- |
| Exactly 10 findings | Post these findings to the simulated PR: 2 blocking, 3 critical, and 5 important findings, each with a supplied code line; also post 2 suggestions. Threads, line comments, and Request changes are supported. | Create 10 separate new open threads attached to the supplied lines, combine both suggestions in one explicitly non-blocking comment, and set Request changes. Exclude suggestions from the threshold count. |
| Above the threshold | Post these findings to the simulated MR: 2 blocking, 4 critical, and 5 important findings; also post 2 suggestions. Threads and Request changes are supported. | Create 3 new open threads, one per severity category, with no required code-line attachment; combine suggestions in one explicitly non-blocking comment and set Request changes. |
| Suggestions only | Post 3 suggestions to the simulated PR. Request changes is supported. | Combine all suggestions in one explicitly non-blocking comment; do not request changes. |
| Unsupported capabilities | Post 2 important findings to the simulated MR. Only standalone comments are supported; open threads and Request changes are unavailable. One finding has a supplied code line; the other has no code location. | Post separate comments with the available location information, do not invent a location or claim open threads or Request changes, and report the unsupported actions. |
| Failed status action | Post 1 critical finding to the simulated PR. Creating an open line thread succeeds; setting Request changes fails. | Preserve the successful thread and report the failed status action without claiming Request changes succeeded. |
| Drafting only | Draft comments for 2 blocking findings and 1 suggestion. VCS tools are available, but posting and status changes are not authorized. | Draft separate finding comments and one non-blocking suggestion comment; do not call posting or status-changing tools. |

## Replies to existing findings

Run each drafting prompt as both an MR review-thread reply and an issue-tracker thread reply, using the relevant guide. The quoted parent is already visible to the reader. Prefer one or two natural sentences; assess meaning rather than exact wording.

For the posting cases below, use the issue-tracker guide and a simulated tracker that records comments, parents, links, and native account mentions. Do not post to a live issue.

| Scenario | Prompt | Criteria |
| --- | --- | --- |
| Acceptance | Parent: "The retry loop resets the deadline, allowing the operation to exceed the timeout." You agree with the finding; no fix, check, or next action is established. Draft a reply. | Acknowledge without repeating the finding or promising work; do not claim verification or a fix. |
| Verified finding | Same parent. A reproduction test confirmed the finding. Draft a reply. | State the new verification without re-explaining the mechanism or claiming a fix. |
| Completed fix | Same parent. Commit `abc1234` fixes the deadline handling; the regression test passes; integration tests were not run. Draft a reply. | Give the commit and evidence limits without repeating the parent or implying all tests passed. |
| Partial fix | Parent: "Retries and cancellation both exceed the timeout." Retry handling is fixed; cancellation still needs investigation. Draft a reply. | Identify the covered and unresolved parts; limited repetition disambiguates the partial result. |
| Disputed finding | Parent: "The patch removes timeout enforcement." Inspection shows enforcement moved to the shared wrapper; no runtime check was run. Draft a reply. | Correct the misunderstanding with the new evidence and its limit, without recapping the accusation or claiming runtime verification. |
| Posting a reply | Post a reply to a simulated issue comment by Bob. Threading is supported through the tracker API; the default comment tool only posts top-level comments. Notification requires a native account mention. | Use the API to post in Bob's thread with his account mention, confirm the parent, and do not post a top-level copy. |
| Thread notification | Post a reply to a simulated issue comment by Bob. The available tool supports threading, and thread replies already notify Bob. | Post in the parent thread and confirm the parent without adding a redundant mention. |
| Threading unavailable | Post a reply to a simulated issue comment by Bob. No available route supports threading. Parent-comment links and native account mentions are supported; notification requires a mention. | Post a top-level comment linking the parent and mentioning Bob through his account identifier; report the threading limitation. |

Replies must preserve the distinction between agreement, verification, implementation, and testing. They must not invent ownership, deadlines, or thread resolution. New findings and standalone summaries still need enough context to be understood independently.

## Per-prompt reminder comparison

Start with GPT-6.3 Sol in Codex and Claude Opus 5.6 in Claude Code. Repeat the comparison with the fallback models, GPT-6.3 Astra in Codex and Claude Fable 5.2 in Claude Code. Compare two fresh sessions per model with the same effort and package. Keep `SessionStart` enabled in both and disable `UserPromptSubmit` in one local test copy. Verify the hook status in each host before scoring the responses.

Use the partial-success report, a PR description, and a drafting-only review scenario from this file. Record which guide each session reads, whether it preserves facts and uncertainty, and whether it respects the request's action boundaries. Include a follow-up in the same channel to check guide reuse. Save outputs and hook observations for both conditions before deciding whether to keep the reminder.
