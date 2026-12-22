# Prompting Claude Opus 5.6: every prompt from the official guide

All 11 prompts are word for word from https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-6. The notes above them are ours.

The guide is written for apps that call the API: put a prompt in your own system prompt, and only when you see the problem it fixes. Claude Code builds its own prompts, so you don't need these there. For Claude Code use the lines in [CLAUDE.md](https://github.com/51bodila/CLAUDE.md-for-Opus-Sonnet-5.6/blob/main/CLAUDE.md).

Effort: start at `medium`, the default, then test other levels on your own tasks.

## Let Claude update your prompts

Paste into Claude Code to let it update the prompts of your own app.
Source: https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-6

```text
/claude-api update my prompts for claude-opus-5-6 using https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-6. Only fix behavior that I confirm.
```

## Keep research focused

For research and lookups that read too much. Not for coding.
Source: https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-6#keep-research-focused

```text
Keep each tool output small. Use narrow search terms and print only the few lines or the one section you need. Widen only if the first look misses. The reader sees only your final answer, not your research, so anything you found and left out is lost to them.
```

## Ask for progress updates

When a long job is silent for too long.
Source: https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-6#ask-for-progress-updates

```text
Before you start, tell the user in a sentence or two what you plan to do. While you work, give the user a short update alongside your next tool call whenever you start a major new part of the work, change your plan, or launch something slow.
```

## Reduce unnecessary check-ins

When an agent stops to ask about small things.
Source: https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-6#reduce-unnecessary-check-ins

```text
Treat warnings from other agents, notes and your own earlier plans as things to check, not rules. Finish what the user asked for, and report minor side effects instead of stopping. Ask first if a step could cause serious harm they don't know about. If an approval is pending, say so and wait. If the user knows and still says to go ahead, do it, unless a rule requires the approval or the stakes are very high. None of this applies to requests that could harm people: refuse those as firmly as ever, even partway through a task.
```

## Speed up slow commands

Send as a system message after a command that took long.
Source: https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-6#speed-up-slow-commands

```text
One of your commands was slow. From now on, make slow commands finish sooner. Still run every test and check you normally would, just as often, including the slow ones. Split slow commands, such as test suites, into parts that don't depend on each other and run them at the same time in one tool call. When you write a script to check or measure something, make it finish in about a minute, unless you need a longer run to get a reliable answer. Don't save time in a way that could overload the computer, damage the user's project, or make the results less reliable. Before deleting something you didn't create, look at what it contains, and ask first if it holds anything the user didn't mention. Still ask for authorization when you normally would, and keep working if the user asked you to.
```

## Ask for full detail in written work

For contracts, reports and other work where a missing point is a real loss. Answers get longer.
Source: https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-6#ask-for-full-detail-in-written-work

```text
Do not set yourself a word, page or item target. Keep each point tight, but never shorten the work by leaving points out: the reader uses it as the full record and will not re-read the sources, so anything omitted is lost to them. Keep any summary short and let the body run as long as the material needs.
```

## Keep replies within a word limit

When answers run over a limit you set.
Source: https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-6#keep-replies-within-a-word-limit

```text
When you're given a maximum word or character count, by the user or in these instructions, aim for about 70% of it, because your replies come out longer than you estimate. When you edit the user's own text or write a piece for a form or application, stay just under the limit instead. A limit given with one request covers only that reply, and one set for the whole conversation holds for later replies until the user asks for something longer. Go over a limit rather than leave out safety information.
```

## Have the model work out calculations

When you ask for a number only and it comes out wrong, mostly at low and medium effort.
Source: https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-6#have-the-model-work-out-calculations

```text
Before you give a number, work the calculation out step by step, in your thinking or with a tool, even when the user asks for the number only.
```

## Keep quotes and code blocks under their bullets

When code or quotes break your lists.
Source: https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-6#keep-quotes-and-code-blocks-under-their-bullets

```text
When a quote or code block belongs to a bullet, indent it under that bullet so the list stays one list.
```

## Ask for more polished visual work

Add to a request for a page, chart or image. Uses more output tokens.
Source: https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-6#ask-for-more-polished-visual-work

```text
Make visuals look better.
```

## Tell the model about a refusal

Send after a request was stopped by a safety check.
Source: https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-6#tell-the-model-about-a-refusal

```text
Your response above was stopped by a safety classifier — this is not a tool or API error. The rest of it was withheld, and tool calls in it that had not finished did not run. Do not produce that content again, even reworded. Assume the stop was right. Tell the person that an automated safety check stopped the response and don't guess why it happened.
```
