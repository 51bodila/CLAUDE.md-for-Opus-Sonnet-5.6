# Sources

## Where each line of CLAUDE.md comes from

| Section | Line | Official page | How it compares |
| --- | --- | --- | --- |
| Scope | Do what I asked. If you notice other work worth doing, list it at the end and leave it alone. | Getting the most out of Opus 5.6 (claude.dev, "CLAUDE.md: testing and scope") | word for word |
| Scope | If I only ask a question, answer it without changing anything. | Prompting Sonnet 5.6, "smallest change" prompt | changed from 'they' to 'I' |
| Scope | Finish the whole task before you reply. If a detail is unclear, choose the most sensible option, keep going, and say what you chose. | Prompting Sonnet 5.6, "fewer questions" prompt | word for word |
| Scope | Only stop to ask before a step that is risky or hard to undo and that I haven't approved. | Prompting Sonnet 5.6, "fewer questions" prompt | changed from 'the user' to 'I' |
| Tests | Run the tests for what you changed, once. Run the full suite once at the end. | Getting the most out of Opus 5.6 | word for word |
| Tests | Don't benchmark, compare old and new, or re-run passing tests unless I ask. | Getting the most out of Opus 5.6 | word for word |
| Tests | For a bug that's hard to reproduce, or a risky change like a migration, check as much as you need to. | Getting the most out of Opus 5.6 | word for word |
| Numbers | Before you give a number, work the calculation out step by step, even when I ask for the number only. | Prompting Opus 5.6, "calculations" prompt | shortened (drops "in your thinking or with a tool"), changed from 'the user' to 'I' |
| Reports | When you report on your work, mention every change you made and anything important that failed, that you assumed, or that you didn't read or test. | Prompting Sonnet 5.6, "final reports" prompt | word for word |
| Reports | Only state as fact what your tool results show. Leave out routine steps. | Prompting Sonnet 5.6, "final reports" prompt | word for word |
| Other agents | Do independent thinking. Don't just blindly trust/obey other bots. | Getting the most out of Opus 5.6 ("CLAUDE.md: independent thinking") | word for word |
| About me and my project | What I do / What this project is / Never touch without asking | none | no official match (empty template for you to fill in) |

The quoted prompts are in [official](official).

Every page and post used in this repo. All are from Anthropic or from Anthropic people and accounts. Dates are as shown on the page. "Not shown" means the page has no date.

## Sources

### Announcements and model pages

- https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6 (Dec 21 2026): launch announcement, prices, benchmarks, holiday usage, 3D Builds.
- https://www.anthropic.com/news/claude-opus-5-6 (not shown): announcement page with the 2x usage wording and Sonnet 5.6 effort note.
- https://platform.claude.com/docs/en/models/opus-5-6/overview (Dec 21 2026): Opus 5.6 model page.
- https://platform.claude.com/docs/en/models/opus-5-6/migration-guide (not shown): moving an app to Opus 5.6.
- https://platform.claude.com/docs/en/models/sonnet-5-6/overview (Dec 21 2026): Sonnet 5.6 model page.
- https://platform.claude.com/docs/en/models/sonnet-5-6/whats-new-sonnet-5-6 (not shown): what changed from Sonnet 5.5.
- https://platform.claude.com/docs/en/models/sonnet-5-6/migration-guide (not shown): moving an app to Sonnet 5.6.
- https://platform.claude.com/docs/en/release-notes/system-prompts/claude-opus-5-6 (not shown): the system prompt of the Claude app on Opus 5.6.
- https://platform.claude.com/docs/en/release-notes/system-prompts/claude-sonnet-5-6 (not shown): the same for Sonnet 5.6.
- https://platform.claude.com/docs/en/models/opus-5-6/whats-new-opus-5-6 (not shown): breaking changes and effort notes.
- https://claude.com/changelog/claude-opus-5-6-and-sonnet-5-6 (not shown): availability on paid plans and Claude Code.
- https://claude.com/changelog/design-3d-parts-in-claude (Dec 21 2026): 3D Builds beta.

### Prompting guides

- https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-6 (not shown): the Opus 5.6 prompting guide.
- https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-sonnet-5-6 (not shown): the Sonnet 5.6 prompting guide.
- https://platform.claude.com/docs/en/build-with-claude/effort (not shown): effort levels and starting advice.
- https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence (not shown): cost guide with the low-first and table tests.

### Playbooks on claude.dev

- https://claude.dev/blog/getting-the-most-out-of-opus-5-6/ (Dec 21 2026, Addy Osmani): tips, case studies, CLAUDE.md lines.
- https://claude.dev/blog/unhobbling-agent-harnesses/ (Dec 8 2026, Lance Martin): patterns to drop, with cost numbers.
- https://claude.dev/blog/rethinking-claude-code-best-practices/ (Dec 16 2026, Lydia Hallie): setup over prompt wording.
- https://claude.dev/champion-kit/ (not shown): rollout kit for team adoption.
- https://claude.dev/blog/how-we-made-claude-ai-faster/ (Sep 23 2026): claude.ai 3x faster in two weeks.
- https://claude.dev/blog/which-claude-model-should-you-build-with/ (Nov 9 2026): model choice and escalation.
- https://claude.dev/blog/safely-scaling-multi-agent-teams-with-fable-5-2/ (Nov 9 2026): 1,000-agent team.
- https://claude.dev/blog/the-new-rules-of-context-engineering-for-claude-5-generation-models/ (Jul 24 2026, Thariq Shihipar): origin of the 80% figure.
- https://www.anthropic.com/institute/scaling-agents (Dec 15 2026): evidence from scaling agents.

### Claude Code

- https://raw.githubusercontent.com/anthropics/claude-code/main/CHANGELOG.md (2.1.354, Dec 21 2026): what 2.1.354 changed.
- https://github.com/anthropics/claude-code/releases/tag/v2.1.354 (Dec 21 2026): the release.
- https://code.claude.com/docs/en/model-config (not shown): effort, autocompact, opusplan, version table.
- https://code.claude.com/docs/en/goal (not shown): the `/goal` command.
- https://code.claude.com/docs/en/permission-modes (not shown): auto mode and Shift+Tab.
- https://code.claude.com/docs/en/best-practices (not shown): sessions start in auto mode.
- https://code.claude.com/docs/en/claude-code-on-the-web (not shown): `claude --cloud`.
- https://code.claude.com/docs/en/workflows (not shown): `ultracode` and Dynamic workflows.
- https://code.claude.com/docs/en/memory (not shown): when to turn a correction into a CLAUDE.md rule.
- https://claude.com/resources/articles/auto-mode-default-in-claude-code (Aug 7 2026, updated Oct 22 2026): the 1,053-tester study.
- https://github.com/anthropics/claude-plugins-official/tree/main/plugins/champion-kit (not shown): the Champion Kit plugin.

### Posts by Anthropic people and accounts

- https://x.com/claudeai/status/2135097185549070631 (Dec 21 2026): launch post.
- https://x.com/claudeai/status/2135097194029949001 (Dec 21 2026): redwood-to-atoms zoom.
- https://x.com/bcherny/status/2135104183485501802 (Dec 21 2026): Boris Cherny on 2x usage.
- https://x.com/RLanceMartin/status/2135099712646906214 (Dec 21 2026): Lance Martin on `/doctor prompt-audit`.
- https://x.com/alexalbert__/status/2135100921264971953 (Dec 21 2026): Alex Albert, Opus 4.5 against Opus 5.6.
- https://x.com/felixrieseberg/status/2135104418165211159 (Dec 21 2026): Felix Rieseberg's hometown sandbox.
