# CLAUDE.md for Opus 5.6 and Sonnet 5.6

![The new CLAUDE.md: agent rules by Anthropic engineers for Opus 5.6 and Sonnet 5.6](assets/cover.png)

Most CLAUDE.md files were written for older models. This one is short, and almost every line comes from Anthropic's own guides for the 5.6 models.

You get three things:

- **[CLAUDE.md](CLAUDE.md)**: a short set of rules to use in place of your old ones
- **[skills](skills)**: 12 prompts saved as Claude Code skills, plus `/pick-my-3` for when you don't know where to start
- **[official](official)**: the exact lines, prompts and commands from Anthropic's own pages, each with a link

With a skill, you type a command, Claude asks for the details it needs, and then it does the job.

## Install with one message

Paste this into Claude Code:

```
Install every skill from github.com/51bodila/CLAUDE.md-for-Opus-Sonnet-5.6 into
~/.claude/skills so I can use them in all my projects.
Read each file before you copy it, and tell me if anything looks unsafe.
Show me the CLAUDE.md from that repo next to mine, and change mine only
after I say yes.
Then show me the list of commands with one line on what each one does.
```

If the commands don't show up, close Claude Code and open it again.

## The CLAUDE.md

Don't paste it on top of your old file. Clean the old one first with `/clean-my-rules`, keep your facts and your safety rules, then add these lines.

| Section | What it fixes |
| --- | --- |
| Scope | Extra work you didn't ask for, and stopping halfway to ask |
| Tests | Running the same tests again and again after a small fix |
| Numbers | Wrong numbers when you ask only for the answer |
| Reports | "Done" with the failures left out |
| Other agents | Agents that believe everything another agent says |
| About me and my project | Empty. Fill it in, because Claude can't guess it |

Put it in `~/.claude/CLAUDE.md` to use it everywhere, or in a project folder to use it only there.

Sources: [Getting the most out of Opus 5.6](https://claude.dev/blog/getting-the-most-out-of-opus-5-6/), [Prompting Opus 5.6](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-6), [Prompting Sonnet 5.6](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-sonnet-5-6). The full list is in [SOURCES.md](SOURCES.md).

## The commands

| Command | What it does |
| --- | --- |
| `/clean-my-rules` | Sorts your old custom instructions into keep, cut or rewrite |
| `/one-mistake` | Fixes a mistake, finds every copy of it and writes a rule against it |
| `/result-and-check` | Does a real task from four lines and shows you the proof |
| `/low-first` | Does a coding task once on low effort, then checks it |
| `/count-it` | Answers questions about a table with code for every number |
| `/night-job` | Writes a finished /goal text for you to paste before bed |
| `/search-until-dry` | Writes a finished prompt that hunts one kind of problem in a big folder or site |
| `/confess-the-gaps` | Lists what changed, what failed, what was assumed and what was never opened |
| `/as-far-as-it-goes` | Builds a site, game or page and clicks through it as a first-time visitor |
| `/fit-my-space` | Writes a 3D Builds prompt for the Claude app, for things that must fit your home |
| `/red-pen` | Makes only the changes you marked in red |
| `/planted-errors` | Audits a file where you hid errors on purpose |
| `/pick-my-3` | Asks 5 questions and picks the 3 skills that fit you |

You can add the details right after the command:

```
/count-it sales.csv, which month had the most refunds?
```

Or type only the command, and Claude will ask.

## Three skills that give you text to paste

A skill can't run a slash command for you, and it can't open the Claude app.

- `/night-job` writes the `/goal` text. You paste it into Claude Code.
- `/search-until-dry` writes the prompt. You paste it into Claude Code as a new message.
- `/fit-my-space` writes the prompt. You paste it into the Claude app, where 3D Builds works.

`/low-first` will also ask you to set `/effort low` yourself.

## Install by hand

```
git clone https://github.com/51bodila/CLAUDE.md-for-Opus-Sonnet-5.6.git
mkdir -p ~/.claude/skills
cp -r CLAUDE.md-for-Opus-Sonnet-5.6/skills/* ~/.claude/skills/
```

If you already have a skill with the same name, this will overwrite it. Look in `~/.claude/skills` first.

## Remove

Delete the folder of any skill you don't want:

```
rm -r ~/.claude/skills/night-job
```

To remove all 13:

```
cd ~/.claude/skills
rm -r clean-my-rules one-mistake result-and-check low-first count-it \
  night-job search-until-dry confess-the-gaps as-far-as-it-goes \
  fit-my-space red-pen planted-errors pick-my-3
```

## Licence

MIT. Use it, change it, share it. See [LICENSE](LICENSE).
