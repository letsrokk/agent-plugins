# Sources and adaptations

Read for policy maintenance or attribution, not routine drafting. These are original adaptations, not a reproduction of the source guides. Sources were consulted on September 8, 2026.

## Zinsser: the foundation

William Zinsser names Clarity, Simplicity, Brevity, and Humanity in *On Writing Well*, sixth edition (2001), pp. 172–173. The discussions of simplicity (pp. 7–12) and revision (pp. 84–85) also inform the policy: preserve logical connections and revise for meaning and flow, not merely length. See the [book hosted by CUNY](https://openlab.citytech.cuny.edu/noonan1121summer2021/files/2021/01/On-Writing-Well-Bryn-Mawr-College-PDFDrive-.pdf).

His essays [Writing English as a Second Language](https://theamericanscholar.org/writing-english-as-a-second-language/) (2009) and [Looking for a Model](https://theamericanscholar.org/looking-for-a-model/) (2011) reinforce plain expression, direct address, and an individual voice. For an agent, humanity means considerate, candid communication; it does not authorize invented identity, feelings, experience, or evidence.

## Google: practical techniques

Google's Developer Documentation Style Guide provides techniques within the four principles:

| Principle | Guidance used |
| --- | --- |
| Clarity | [Conditions before instructions](https://developers.google.com/style/sentence-structure), [actor visibility and passive-voice exceptions](https://developers.google.com/style/voice), and [ordered procedures with explained commands and results](https://developers.google.com/style/procedures). |
| Simplicity | [Familiar language, consistent terms, explicit pronouns, and helper words](https://developers.google.com/style/translation); [necessary jargon with definitions](https://developers.google.com/style/jargon); [present tense for current behavior](https://developers.google.com/style/tense). |
| Brevity | [Concise, useful content without choppy prose](https://developers.google.com/style/tone); retain repetition and connecting words when the global-audience guidance makes comprehension clearer. |
| Humanity | [Common contractions](https://developers.google.com/style/contractions), [respectful and inclusive language](https://developers.google.com/style/inclusive-documentation), and [accessible headings, links, instructions, and images](https://developers.google.com/style/accessibility). |

Adaptations: user locale and document conventions take precedence over Google's US English house style. Literal wording is the default for technical procedures; accurate analogies remain available for explanations. Passive voice is acceptable when responsibility is immaterial, unknown, or secondary to the result. Channel contracts govern presentation, including conventional commit subjects and structured reviews. Do not turn documentation conventions into universal bans for chat or other requested writing.

## ASD-STE100: selected ambiguity checks

[Issue 9, January 15, 2025](https://www.asd-ste100.org/assets/files/ASD-STE100_ISSUE9.pdf) supplies these complementary concepts:

- Consistent technical names and comprehensible multi-word nouns: rules 1.11 and 2.1–2.2.
- Connections between sentences and retained articles: rules 4.4–4.5.
- Direct instructions, simultaneous-action exceptions, conditions first, and separation of notes from actions: rules 5.2–5.5.
- Gradual explanation and paragraphs organized around one topic: rules 6.1–6.5.

The plugin does not enforce the controlled dictionary, restricted verb forms, 20-word procedural or 25-word descriptive sentence limits, or six-sentence paragraph limit. These constraints would be too rigid across its channels. Treat crowded noun phrases as a reason to clarify, not to alter an exact technical name. Do not claim STE compliance.

## Natural wording and presentation

[Wikipedia's Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing), read on December 5, 2026, informed the concrete-wording and presentation guidance. It is an advisory field guide for Wikipedia, not an authorship test or a universal style standard. The adaptation targets reader effort: supported facts, precise relationships, proportionate structure, and specific uncertainty. Ordinary punctuation, useful contrasts, and lists remain available. Evaluate the resulting writing with the [comparison scenarios](../../../tests/writing-scenarios.md), not detector scores or counts of forbidden words.

## Model prompting guides

The primary models are GPT-6.3 Sol for Codex and Claude Opus 5.6 for Claude Code. GPT-6.3 Astra and Claude Fable 5.2 serve as fallbacks or advisors. These roles guide policy review and evaluation. The recorded writing comparison used GPT-6.2 Sol and GPT-6.2 Astra with the guides supplied directly. The current lineup still needs live evaluation. [Recorded comparison](../../../tests/writing-quality/MAIN-COMPARISON.md)

- For general Codex guidance, OpenAI recommends stating the desired outcome, relevant context, constraints, and how to verify the result. [Prompting Codex](https://learn.chatgpt.com/docs/prompting#prompting-codex)
- For GPT-6.3 Astra, OpenAI recommends testing the removal of broad formatting instructions one at a time on the same tasks at the same reasoning settings. Preserve required formats, and give outward-facing drafts an audience and purpose. [GPT-6.3 Astra prompting guide](https://developers.openai.com/api/docs/guides/latest-model?model=gpt-6.3-astra#prompting-best-practices)
- For Claude Opus 5.6, use Anthropic's model-specific guidance on progress updates and the level of detail in written work when reviewing those parts of the policy. [Claude Opus 5.6 prompting guide](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-6)
- For Claude Fable 5.2 handoffs, Anthropic recommends giving readers enough context to understand the report on its own. [Claude Fable 5.2 prompting guide](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-fable-5-2#make-reports-easy-to-follow)

### December 5, 2026 review

The earlier review used GPT-6.2 Sol and Claude Opus 5.5 as primary models, with GPT-6.2 Astra and Claude Fable 5.2 as advisors for complex work.

- OpenAI describes Astra as more concise by default and recommends reconsidering inherited brevity prompts. Its GPT-6.2 guide calls for audience-specific drafts and final answers that make sense without progress updates or agent shorthand. [GPT-6.2 writing guidance](https://developers.openai.com/api/docs/guides/latest-model?model=gpt-6.2-astra#writing-style)
- Anthropic describes Opus 5.5 updates as plain reports of actions, findings, and needs. It cautions that telling the model to treat earlier answers as settled can make it less likely to notice mistakes. [Opus 5.5 prompting guide](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-5#thinking-instructions-in-chat-system-prompts)
- Anthropic recommends self-contained Fable 5.2 handoffs for readers who have not seen the work. It warns that hard sentence limits can make its prose choppy and that the Opus follow-up shortcut can suppress corrections. [Fable 5.2 prompting guide](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-fable-5-2#make-reports-easy-to-follow)

Use these guides to refine reader context, preserve corrections, and limit work-session shorthand. A primary model should check advisor claims against available evidence before reporting them as findings. Vendor observations inform the policy. Claude behavior was not tested locally for this update.

## Preservation during edits

Keep universal decisions in `SKILL.md`, artifact-specific instructions in channel guides, and source detail here. Preserve factual and authorization boundaries, connecting words, natural voice, honest uncertainty, and necessary detail. Reduce duplicated instructions before shortening meaningful distinctions. Use the README-linked writing scenarios to check a proposed reduction; file size alone does not demonstrate equivalent guidance.
