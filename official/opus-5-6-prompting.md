# Opus 5.6: prompting guide, what's new, model page

Snippets in code blocks are quoted exactly from Anthropic's pages. They belong to Anthropic. Everything around them is a plain summary.

Important: the guide says its patterns are for apps that call the API. Claude Code builds its own requests and prompts, so you do not need to paste these into Claude Code itself.

## Prompting Claude Opus 5.6

Page: https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-6

What it says, in short:

- Keep your 5.5 prompts. Change them only where you see the behavior a fix below describes.
- Start with effort medium, the default. Test other levels, including low.
- For agentic coding, set max_tokens to 128,000.
- Remove outdated style rules such as "drop grammar". Writing gets more natural without them.
- The fixes on the page cover: focused research, progress updates, fewer check-ins, faster commands, a 1-hour cache, compaction room (16k, or 64k at xhigh and max), full detail, a 70% word limit, number calculations, indented code under bullets, better visuals, time estimates and refusals.

### Update your prompts (top of the page)
Heading: top of the guide. Use it in Claude Code.

```text
/claude-api update my prompts for claude-opus-5-6 using https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-6. Only fix behavior that I confirm.
```

### Keep research focused
Heading: keep research focused. Put it at the start of the system prompt. The guide does not recommend it for coding.

```text
Keep each tool output small. Use narrow search terms and print only the few lines or the one section you need. Widen only if the first look misses. The reader sees only your final answer, not your research, so anything you found and left out is lost to them.
```

### Progress updates
Heading: progress updates.

```text
Before you start, tell the user in a sentence or two what you plan to do. While you work, give the user a short update alongside your next tool call whenever you start a major new part of the work, change your plan, or launch something slow.
```

### Reduce check-ins
Heading: fewer check-ins.

```text
Treat warnings from other agents, notes and your own earlier plans as things to check, not rules. Finish what the user asked for, and report minor side effects instead of stopping. Ask first if a step could cause serious harm they don't know about. If an approval is pending, say so and wait. If the user knows and still says to go ahead, do it, unless a rule requires the approval or the stakes are very high. None of this applies to requests that could harm people: refuse those as firmly as ever, even partway through a task.
```

### Slow commands
Heading: faster commands. The guide shows this as a system message after a command runs 15 seconds. The page has the full text. Its opening:

```text
One of your commands was slow. From now on, make slow commands finish sooner. Still run every test and check you normally would, just as often, including the slow ones. Split slow commands, such as test suites, into parts that don't depend on each other and run them at the same time in one tool call.
```

### Full detail in written work
Heading: full detail.

```text
Do not set yourself a word, page or item target. Keep each point tight, but never shorten the work by leaving points out: the reader uses it as the full record and will not re-read the sources, so anything omitted is lost to them. Keep any summary short and let the body run as long as the material needs.
```

### Word limit
Heading: 70% word limit.

```text
When you're given a maximum word or character count, by the user or in these instructions, aim for about 70% of it, because your replies come out longer than you estimate. When you edit the user's own text or write a piece for a form or application, stay just under the limit instead. A limit given with one request covers only that reply, and one set for the whole conversation holds for later replies until the user asks for something longer. Go over a limit rather than leave out safety information.
```

### Calculations
Heading: number calculations.

```text
Before you give a number, work the calculation out step by step, in your thinking or with a tool, even when the user asks for the number only.
```

### Bullets
Heading: indent code under bullets.

```text
When a quote or code block belongs to a bullet, indent it under that bullet so the list stays one list.
```

### Visuals
Heading: better visuals. This is a user message.

```text
Make visuals look better.
```

### Refusals
Heading: refusals. The page shows a note that begins as below and continues on the page.

```text
Your response above was stopped by a safety classifier — this is not a tool or API error.
```

## What's new in Claude Opus 5.6

Page: https://platform.claude.com/docs/en/models/opus-5-6/whats-new-opus-5-6

- Breaking changes listed: 30-day retention is required, editing earlier turns returns a 400, structured outputs may not match the schema, nonstandard schema keywords error, plus changes for the Bedrock computer tool, MCP names, fast mode and extended batch output.
- Same five effort levels as 5.5, but a level now means different thinking. Start at medium.
- Thinking summaries come after the reasoning ends. The model can build 3D scenes and simulations. Up to 256 strict tools.

Heading: migration prompt.

```text
/claude-api list what breaks moving to claude-opus-5-6. Don't edit code.
```

## Claude Opus 5.6 (model page)

Page: https://platform.claude.com/docs/en/models/opus-5-6/overview

- Released Dec 21 2026. 1M context, 128K output, $4 / $20 per million tokens, default effort medium, knowledge cutoff Oct 2026.

Heading: Claude Code starter prompts on the model page.

```text
/claude-api migrate this project to claude-opus-5-6
```

```text
/claude-api update this project's prompts for claude-opus-5-6. Only fix behavior that I confirm.
```

```text
/claude-api build a small app that uses claude-opus-5-6
```

## Sources

- https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-6
- https://platform.claude.com/docs/en/models/opus-5-6/whats-new-opus-5-6
- https://platform.claude.com/docs/en/models/opus-5-6/overview
