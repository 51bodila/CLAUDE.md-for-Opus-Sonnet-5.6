# 12 Prompts for Opus 5.6 and Sonnet 5.6

Every prompt from the article, saved as a Claude Code skill. You type a command, Claude asks for the details it needs, and then it does the job.

There are 13 skills: the 12 prompts, plus `/pick-my-3` for when you don't know where to start.

## Install with one message

Paste this into Claude Code:

```
Install every skill from github.com/51bodila/opus-5.6-prompts into
~/.claude/skills so I can use them in all my projects.
Read each file before you copy it, and tell me if anything looks unsafe.
Then show me the list of commands with one line on what each one does.
```

If the commands don't show up, close Claude Code and open it again.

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
git clone https://github.com/51bodila/opus-5.6-prompts.git
mkdir -p ~/.claude/skills
cp -r opus-5.6-prompts/skills/* ~/.claude/skills/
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
