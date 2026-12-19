# Codex prompting review

Shared by agent-configuration and plugin-configuration audits. Read when reviewing Codex instructions or prompts, not for settings or package structure alone. Follow the invoking skill's scope and source-retrieval rules.

## Official sources

- [Prompting Codex](https://learn.chatgpt.com/docs/prompting#prompting-codex) for prompting in the Codex client.
- [Current model guidance](https://developers.openai.com/api/docs/guides/latest-model) for API prompting and migration. Open the guide for the model under review from the model tabs when available. For GPT-6.2 Sol or Astra in Codex, see [Prompting GPT-6.2 in Codex](https://learn.chatgpt.com/guides/prompting-gpt-6-2-astra). Preserve the requested model.
- [Build plugin skills](https://developers.openai.com/plugins/build/skills): fetch when reviewing skill descriptions, instruction design, or supporting references.
- [Rethinking skills and prompts for GPT-6 Astra](https://developers.openai.com/blog/rethinking-skills-and-prompts-for-gpt-6-astra): supplemental model-specific skill design discussion. Fetch only when applicable; check whether newer official guidance supersedes it.

For prompting only, search if the listed pages lack applicable guidance or the audit needs to check for newer advice. Use public model names and generic topics. Restrict search, retrieval, and redirects to `developers.openai.com`, `learn.chatgpt.com`, and `platform.openai.com`. Open official OpenAI guidance before relying on it. Reuse retrieved pages and record retrieval dates. If applicable sources are unavailable, report the freshness gap.

## Review guidance

- Identify conflicting, redundant, vague universal, or outdated model-specific instructions and unnecessary forced workflows. Preserve durable project constraints and the intended task; suggest concrete changes rather than treating length alone as a defect without an applicable limit or consequence.
- For skills, review whether descriptions select the intended task, conditional guidance stays conditional, and references load when needed. A reference split does not reduce context when every file remains a mandatory read.
- Distinguish discovery metadata, default prompts, always-loaded instructions, and on-demand guidance. Evaluate interactions only among instructions that can load together; a skill declaration does not prove invocation.
- Apply advice to the models it addresses. If no model is established, use general guidance and label model-specific recommendations as conditional. API guidance does not establish Codex feature support, account access, or the model used in a future invocation.

Use the invoking skill's configuration or plugin setup references to establish instruction loading and review scope.
