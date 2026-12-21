# Sonnet 5.6: prompting guide

Snippets in code blocks are quoted exactly from Anthropic's page. They belong to Anthropic. Everything around them is a plain summary.

Page: https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-sonnet-5-6

## What it says, in short

- Start at effort medium. Sonnet 5.5 defaulted to high, so moving to 5.6 drops you to medium.
- Low often beats Sonnet 5.5. Save max for last. The effort page adds: try high or xhigh before max.
- Thinking cannot be turned off (the API returns a 400). Thinking counts toward max_tokens.
- The page also covers minimal thinking, a web research limit, webpage edits, memory, compaction and system-prompt rules. Each is quoted as a block on the page.

## Final reports
Heading: final reports.

```text
When you report on your work, mention every change you made and anything important that failed, that you assumed, or that you didn't read or test. Only state as fact what your tool results show. Leave out routine steps.
```

## Fewer questions
Heading: fewer questions.

```text
Finish the whole task before you reply. If a detail is unclear, choose the most sensible option, keep going, and say what you chose. Only stop to ask before a step that is risky or hard to undo and that the user hasn't approved.
```

## Smallest change
Heading: smallest change.

```text
Make the smallest change that fully does what the user asked. If they only ask a question, answer it without changing anything. If you think another change or a message to someone else would help, suggest it instead of doing it.
```

## Effort page
Page: https://platform.claude.com/docs/en/build-with-claude/effort

- For Opus 5.6 and Sonnet 5.6: "Start with medium, the default. Set it explicitly, and then test other levels."
- For Opus 5.6: "Use low where quality holds."
- Levels: low, medium, high, xhigh, max. xhigh is for long-running work (over 30 minutes).

## Sources

- https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-sonnet-5-6
- https://platform.claude.com/docs/en/build-with-claude/effort
