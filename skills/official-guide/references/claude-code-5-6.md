# Claude Code and Opus 5.6 / Sonnet 5.6

Checked against Anthropic's docs and changelog on 2026-12-21. Syntax is as documented. Short quotes are exact.

## Version

- Claude Code 2.1.354 added Opus 5.6 (`claude-opus-5-6`) and Sonnet 5.6 (`claude-sonnet-5-6`). The changelog says Opus 5.6 is "now the default Opus model on most plans and providers".
- The model docs table: from v2.1.354, `opus` resolves to Opus 5.6 and `sonnet` to Sonnet 5.6.
- Update with:

```text
claude update
```

- On Enterprise plans, 5.6 is off until an admin allows it. The default stays Opus 5.5 there.

## Effort

- Levels for these models: `low`, `medium`, `high`, `xhigh`, `max`.

```text
/effort
/effort <level>
/effort auto
```

- `/effort` opens a slider, `/effort <level>` sets a level, `/effort auto` clears the saved level. Version 2.1.354 also added Shift+Up and Shift+Down to set effort.
- The changelog: "Changed effort to start at medium on Opus 5.6 and Sonnet 5.6: a level or auto-compact window you saved for Opus 5.5 or Sonnet 5.5 doesn't carry over." Set them again with `/effort` and `/autocompact`.

## Auto-compact window

- The docs: "On current models with a native 1M context window, `auto` is 400K, so your session compacts near 400K tokens". Compaction actually fires at about 367K on `auto`.
- To use almost the full window, the docs say to run `/autocompact 1M`. Compaction then runs at about 967K tokens.

```text
/autocompact 1M
/autocompact 500k
/autocompact auto
/autocompact
claude --autocompact 500k
```

- `/autocompact` alone shows the current setting. The value must be 100K or more. Use `k` or `M` suffixes.

## /goal

- The docs: "The `/goal` command sets a completion condition and Claude keeps working toward it without you prompting each step."
- The evaluator "doesn't run commands or read files independently". It judges only what is in the conversation, and uses the configured small fast model (Haiku by default).

```text
/goal <condition>
/goal
/goal clear
claude -p "/goal <condition>" --permission-mode auto
```

- The docs page says 4,000 characters at most. The 2.1.354 changelog says "Improved `/goal`: it takes up to 8,000 characters, up from 4,000". The docs page lags the changelog.
- A goal does not change the permission mode. Run it in auto mode to go unattended.

## Auto mode

- The best-practices docs: "Interactive terminal and VS Code sessions start in auto mode".
- The permission-modes docs: "From `auto`, the first press switches to `default`". Shift+Tab cycles modes, so one press from auto leaves auto. Read the mode indicator before you press it.
- Anthropic's study: human review caught 13.6% of dangerous commands, auto mode caught 89%. 1,053 paid testers took part, in a test environment, not their own code.

## Cloud sessions

```text
claude --cloud "Fix the authentication bug in src/auth/login.ts"
```

- The docs: "The cloud VM clones your current directory's GitHub remote at your current branch, so push first if you have local commits."
- It "counts toward your plan's usage limits alongside the rest of your Claude and Claude Code usage". Available on Pro, Max, Ultra, Team and Enterprise seats with Claude Code.

## ultracode and Dynamic workflows

- Put the keyword `ultracode` in a prompt to start a workflow. Docs example: `ultracode: audit every API endpoint under src/routes/ for missing auth checks`.
- Session-wide: `/effort ultracode`, off with `/effort ultracode off`. Launch with `claude --effort ultracode`, which also sets xhigh.
- "On Pro, turn them on from the Dynamic workflows row in `/config`."
- The keyword does nothing with `-p`, scheduled tasks or webhooks. The default size guideline on Pro is `small`. The docs say a single run can use meaningfully more tokens, so start on a small slice.

## /model opusplan

```text
/model opusplan
/model opusplan[1m]
```

- In plan mode it uses `opus`. In execution mode it switches to `sonnet`. On most Bedrock regions, `opusplan` now uses Sonnet 5.6.

## Prompt and harness audits

```text
/doctor prompt-audit
/checkup prompt-audit
/claude-api prompt-audit
/claude-api harness-audit
/claude-api cost-optimize
```

- 2.1.354 changelog: "Improved `/doctor prompt-audit` to check saved memories and find writing-style rules, such as "sacrifice grammar", that make Claude's writing worse".
- The claude.dev guide: "In the latest version of Claude Code, `/doctor prompt-audit` can find rules like that for you." It changes nothing until you approve.
- `/claude-api prompt-audit` and `/claude-api harness-audit` are for apps and agents you build on the API. `/claude-api cost-optimize` appears in the cost guide.
- The 2.1.354 changelog: "Updated the `/claude-api` skill for Opus 5.6 and Sonnet 5.6, with migration and prompting guidance".

## Champion Kit plugin

```text
claude plugin install champion-kit@claude-plugins-official
```

- Plugin source: https://github.com/anthropics/claude-plugins-official/tree/main/plugins/champion-kit
- The kit is a rollout kit for engineers who lead team adoption. It is not specific to 5.6.

## Sources

- https://raw.githubusercontent.com/anthropics/claude-code/main/CHANGELOG.md
- https://github.com/anthropics/claude-code/releases/tag/v2.1.354
- https://code.claude.com/docs/en/model-config
- https://code.claude.com/docs/en/goal
- https://code.claude.com/docs/en/permission-modes
- https://code.claude.com/docs/en/best-practices
- https://code.claude.com/docs/en/claude-code-on-the-web
- https://code.claude.com/docs/en/workflows
- https://claude.com/resources/articles/auto-mode-default-in-claude-code
- https://claude.dev/blog/getting-the-most-out-of-opus-5-6/
- https://claude.dev/champion-kit/
- https://github.com/anthropics/claude-plugins-official/tree/main/plugins/champion-kit
