# Grill Me for Claude Code and Codex

Stress-test a plan, idea, or design **one question at a time**. Grill Me reads the relevant files,
asks about the decision that matters most, and waits for your answer before choosing the next question.

When there are clear choices, the question card puts a recommended answer first, explains the
trade-offs, and lets you write your own answer. If Codex has no card UI available, it asks one
question in chat and waits for your reply.

## Install

Clone the repository once.

```sh
git clone https://github.com/robbiemueller/grill-me.git
cd grill-me
```

Run the commands for your assistant from the repository root. You can install both.

### Claude Code

Use [the Claude Code skill](skills/grill-me/SKILL.md) for Claude's `AskUserQuestion` cards.

**macOS or Linux**

```sh
mkdir -p ~/.claude/skills
cp -R skills/grill-me ~/.claude/skills/
```

**Windows PowerShell**

```powershell
New-Item -ItemType Directory -Force "$HOME\.claude\skills" | Out-Null
Copy-Item -Recurse -Force skills\grill-me "$HOME\.claude\skills\"
```

For a single project, copy the folder to `.claude/skills/grill-me/` in that project.

### Codex

Use [the Codex skill](codex/skills/grill-me/SKILL.md) for Codex question cards in regular chat and Plan mode.
Copy the whole folder to include its display metadata.

**macOS or Linux**

```sh
mkdir -p "${CODEX_HOME:-$HOME/.codex}/skills"
cp -R codex/skills/grill-me "${CODEX_HOME:-$HOME/.codex}/skills/"
```

**Windows PowerShell**

```powershell
$codexHome = if ($env:CODEX_HOME) { $env:CODEX_HOME } else { "$HOME\.codex" }
New-Item -ItemType Directory -Force "$codexHome\skills" | Out-Null
Copy-Item -Recurse -Force codex\skills\grill-me "$codexHome\skills\"
```

For a single project, copy the folder to `.agents/skills/grill-me/` in that project.

## Use

Start a new session after installation. Try the same request in either assistant.

**Claude Code**

```text
/grill-me I want to add per-user rate limits to the bookmarks API. Write a plan first.
```

**Codex**

```text
$grill-me I want to add per-user rate limits to the bookmarks API. Write a plan first.
```

You can also say "grill me on this idea" in either assistant.

- About every eight questions, choose whether to wrap up, keep going, or dig deeper.
- Say "wrap up" at any time to see the decisions, remaining risks, and proposed defaults.
- Ask for a plan first to review it before any changes. If you requested implementation after
  the interview, the assistant uses your answers to proceed within its current permissions.
- If you only wanted to test an idea, the interview ends with a recap and one suggested next step.

## Credits

The grill-me idea comes from [Matt Pocock's skills](https://github.com/mattpocock/skills).
Google Antigravity's built-in `/grill-me` command inspired the one-question-at-a-time flow.
These independent adaptations for Claude Code and Codex are unaffiliated with either source.

## License

[MIT](LICENSE)
