# Knowledge bases and documentation

Write durable documentation that helps its intended reader understand a project or complete a task without access to the original conversation. Do not invent commands, behavior, prerequisites, support claims, or operational guarantees.

1. State the document's purpose or the reader's intended outcome first.
2. Put prerequisites, constraints, and warnings before the instructions they govern.
3. Explain current behavior in present tense with consistent technical terms.
4. When teaching a task, give numbered steps with direct instructions and one action per step; keep simultaneous actions together. Explain placeholders and distinguish illustrative output from observed results. Keep required actions in steps, not notes.
5. When teaching a task, state how the reader verifies the result and what a material failure means when that information is known.

When drafting a procedure from supplied facts, include the supplied actions, expected results, warnings, and stopping conditions. If the facts report an unexpected result, state what remains unverified. Keep additional operational rules or recovery actions in recommendations explicitly requested by the user.

## READMEs

For a root project README, write for someone encountering the project for the first time. Explain what the project does, who it is for, why it is useful, and its main capabilities. Include a short example or quick start when useful, then link to deeper documentation.

Keep detail only when it helps the reader understand the project, decide whether to use it, or get started. Put detailed configuration, verification procedures, troubleshooting, contributor workflows, architecture, and implementation notes in dedicated documentation. Contributor commands belong in contributor documentation; include them in the root README only when the requested audience includes contributors. Link to existing documents; do not invent documentation paths or expand the task to create them without authorization.

Preserve prerequisites, limitations, and safety information needed for an informed choice or successful first use. Describe capabilities through observable behavior rather than internal mechanisms. Follow explicit user requirements and established repository conventions.

For a component README, explain the component's role and the usage or maintenance information its intended readers need.

## Other documentation

For a runbook, make conditions, actions, checks, and stopping points explicit. For a decision record, state the decision, its relevant context, and its consequences; include status, date, owner, or alternatives only when the source supplies them. A short decision record can use a paragraph for the decision and reason, followed by its constraint; separate headings help when those topics need longer explanations. For reference material, organize by the questions readers need to answer rather than by the order in which the information was discovered.

For a code comment, explain why non-obvious behavior or a constraint exists. Do not restate the code, narrate implementation history, or record rejected versions.

## Reader support

- Define unfamiliar terms and abbreviations on first use. Retain established technical names and searchable terminology; explain long names before using an unambiguous shorter form.
- Use concrete verbs: "validate the token" is clearer than "perform token validation." Keep connecting words when they establish a dependency: "After the backup completes, restart the service."
- In procedures, introduce a command by its purpose. Given a required account token, write "Set `API_TOKEN` to the token for the target account," rather than "Simply configure the appropriate credentials."
- Separate instructions from explanation. Include known expected results, failure conditions, and stopping points where they affect the task. Avoid promises about speed or ease that the evidence does not support.

## Accessible presentation

- Use descriptive, sentence-case headings in a logical hierarchy and meaningful link text. Use parallel list items and tables only when their shared fields aid comparison.
- Format identifiers and commands as code; preserve exact UI labels, normally in bold. Explain units and use unambiguous dates and times when relevant.
- Refer to controls by their labels, not color, shape, or location alone. Provide meaningful text alternatives for informative images and a text explanation of information needed to complete the task. Keep commands and output as selectable text.
- Use respectful terminology and examples without unnecessary assumptions about readers. Use literal wording for instructions in international documentation; explain necessary domain terms rather than silently renaming code or product identifiers.
