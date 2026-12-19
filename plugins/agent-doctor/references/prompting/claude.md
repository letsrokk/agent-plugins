# Claude prompting review

Shared by agent-configuration and plugin-configuration audits. Read when reviewing Claude instructions or prompts, not for settings or package structure alone. Follow the invoking skill's scope and source-retrieval rules.

## Official sources

- [Prompting best practices](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices) for current prompting advice. When the model under review has a guide in the model-specific table, open that guide for behavior specific to that model.
- [Prompt-engineering overview](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview): fetch only when deciding whether prompting addresses the reported problem.
- [Skill authoring best practices](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices): fetch when reviewing skill descriptions, instruction design, or supporting references.

For prompting only, search if the listed pages lack applicable guidance or the audit needs to check for newer advice. Use public model names and generic topics. Restrict search, retrieval, and redirects to `code.claude.com`, `platform.claude.com`, and `docs.anthropic.com`. Open official Anthropic guidance before relying on it. Reuse retrieved pages and record retrieval dates. If applicable sources are unavailable, report the freshness gap.

## Review guidance

For model-specific prompting or context-engineering advice, also use the [Claude blog guidance](../claude-blog.md). It permits scoped `claude.dev/blog/` searches and filters mixed articles for prompt review; it does not expand package-structure sources.

- Prefer concise, task-specific instructions. Identify concrete conflicts, duplication, vague universal rules, misplaced one-off workflows, and outdated model-specific guidance while preserving deliberate constraints.
- Use current size guidance in its intended context. Recommend scoped instructions when they need not load for every task. Imports can improve organization without reducing startup context; splitting a file alone does not establish a token saving.
- For skills, evaluate meaningful descriptions, reference depth, and the amount of context loaded for the task. Treat authoring recommendations as guidance unless the host defines a hard requirement; do not insist on examples, XML tags, or a fixed template for every prompt.
- Preserve explicit model choices. If no model is established, use general guidance and label model-specific recommendations as conditional. API guidance does not establish Claude Code feature support, account access, or runtime effectiveness.

Use the invoking skill's configuration or plugin setup references to establish instruction loading and review scope.
