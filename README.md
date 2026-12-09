# grill-me (one question at a time) for Claude Code

A Claude Code skill that stress-tests your plan, idea or design by asking you questions **one at a
time**, each as its own clickable card instead of a wall of text.

Each question comes with:

- a **recommended** answer, listed first,
- 2–3 real alternatives, each with a one-line trade-off,
- an **Other** box for writing your own answer.

Each answer shapes the next question. When nothing important is left open, Claude posts a short
recap of what you decided and goes straight into the task using your answers.

## Why

The popular `grill-me` skill dumps its questions in chat, so you have to scroll up and answer them
all at once. Google Antigravity's built-in `/grill-me` command asks one question at a time with a
recommended answer and a write-in box, which is much nicer to use. This skill brings that experience
to Claude Code by using Claude Code's built-in `AskUserQuestion` tool.

## Install

Copy the skill folder into your personal Claude Code skills folder:

```bash
git clone https://github.com/robbiemueller/grill-me.git
mkdir -p ~/.claude/skills
cp -r grill-me/skills/grill-me ~/.claude/skills/
```

On Windows (PowerShell):

```powershell
git clone https://github.com/robbiemueller/grill-me.git
New-Item -ItemType Directory -Force "$HOME\.claude\skills" | Out-Null
Copy-Item -Recurse grill-me\skills\grill-me "$HOME\.claude\skills\"
```

To use it in a single project only, copy it to `.claude/skills/grill-me/` inside that project.

Start a new Claude Code session afterwards, since skills load when a session starts.

## Use

```
/grill-me add per-user rate limiting to the bookmarks API
```

or just say "grill me on …", "stress-test this plan" or "poke holes in this".

- It reads your code and files first, and doesn't ask what it can find out itself.
- About every 8 questions it checks whether to wrap up, keep going, or go deeper on one area.
- Say "stop" or "wrap up" at any time. It uses the recommended answer for anything left open.
- Ask for a plan first ("plan this", "/plan") and it writes a plan and waits for your approval
  before changing anything.
- If there's nothing to build (you only wanted to stress-test an idea), it ends with the recap and a
  suggested next step.

## Credits

The grill-me idea comes from [Matt Pocock's skills](https://github.com/mattpocock/skills). The
one-question-at-a-time flow is modelled on Google Antigravity's built-in `/grill-me` command. This
skill is an independent rewrite for Claude Code and isn't affiliated with either.

## License

MIT
