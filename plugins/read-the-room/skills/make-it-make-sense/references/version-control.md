# Version control

Use the contract for the requested artifact:

- **Commit:** Use a conventional single-line subject. Apply a required ticket prefix when repository instructions or the branch establish one. Add a body only for context a future maintainer cannot recover from the diff.
- **Pull or merge request title:** State the delivered outcome in the repository's established form. Keep required ticket prefixes exact.
- **Pull or merge request description:** Require Summary and Verification sections with concise bullets unless a repository template specifies otherwise. Include delivered behavior and necessary rationale in Summary; include checks, results, and verification limits in Verification. If no checks ran, say so. Add Risks only for material reviewer concerns; omit other unnecessary sections. Keep the description as short as possible without compromising clarity, precision, or necessary reviewer context.
- **New review finding:** State the defect, its impact, and the requested correction; make blocking status explicit. A short finding can be a paragraph. Use bullets when separate evidence or actions are easier to scan. Give the correction once. Use a plain approval when there is no finding.
- **Discussion reply:** Follow the thread-reply guidance below.

## Posting new findings

Apply these rules when posting review findings is authorized. Drafting does not authorize posting or changing review status. Use the supplied severity classifications.

- Count blocking, critical, and important findings together; exclude suggestions.
- For 1–10 findings, post each as a separate comment in a new open thread when the VCS supports threads. Attach each to the relevant code line when possible.
- For 11 or more findings, post one new open thread per populated severity category: blocking, critical, and important. Code-line attachment is optional.
- Combine all suggestions into one explicitly non-blocking comment.
- When any blocking, critical, or important findings exist, attempt to set the PR/MR review status to **Request changes** when the VCS supports it. Report unsupported or failed thread or status actions without claiming success.

## Thread replies

Treat the parent comment as shared context. Add acknowledgment and only new information, usually in one or two natural sentences. Do not quote or paraphrase the finding merely to confirm it. Repeat only the fragment needed to distinguish multiple findings, correct a misunderstanding, or explain a partial fix.

- **Accepting:** Confirm agreement; add a decision or next action only when established. "Agreed." can be enough.
- **Verifying a finding:** State verification and useful new evidence without repeating the reported mechanism or impact.
- **Confirming a fix:** State what changed; include a supplied commit reference, relevant check result, or limitation when useful.
- **Disagreeing or blocked:** Identify the unresolved point and supporting evidence. Make partial completion explicit.

Keep accepted, verified, fixed, and tested distinct. Use brief prose without mandatory labels, headings, bullets, praise, or sign-offs. Given a committed fix and passing regression test, "Fixed in `<commit>`. The regression test passes." is sufficient; replace the placeholder with the supplied reference. A reply does not authorize posting or resolving the thread.

## Structure

- Use the required sections and bullets for PR/MR descriptions. For new review findings, choose prose or bullets according to the explanation. Keep one point per bullet; avoid turning paragraphs into long bullet items.
- Use tables when comparing alternatives, before/after behavior, or several checks with the same fields. Do not force narrative explanations or a single finding into a table.
- Group multiple findings under descriptive headings. Keep a simple comment or reply to one or two sentences when extra structure would add noise.
- Use brief prose only where connected reasoning makes the point clearer. Do not repeat the same information in prose, bullets, and tables.

Before drafting a pull or merge request description, read the diff when available. Otherwise, use the supplied evidence and make verification limits explicit. Do not inventory changed files or methods, repeat rationale already documented in code, recount commit history, or assess the work's quality. Include rationale only when it affects review or is not recoverable from the diff.

Describe delivered work. Mention a rejected option only when it explains a material constraint a reviewer would otherwise encounter.

Scope verification claims to their evidence: a focused test proves its covered path, not every related behavior.

Commit subjects and pull or merge request titles may use conventional fragments instead of sentence-form prose.
