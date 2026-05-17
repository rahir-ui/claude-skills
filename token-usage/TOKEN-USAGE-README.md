# Token Usage Skill for Claude Code

A reusable skill that provides detailed Claude Code token usage reports — per-project, per-session, subagent breakdown, and tool usage stats.

## What it shows

- **Grand total** — input, output, cache creation, cache read tokens
- **Per-project summary** — token counts and percentage of total
- **Per-session breakdown** — date, model, message count, token breakdown, tools used
- **Subagent listing** — description, model, parent session, and token usage
- **Top tools used** — aggregated tool call counts across all sessions

## Installation

### Step 1: Install the skill file

Open Claude Code and run:

```
/install-skill /path/to/token-usage.skill
```

Replace `/path/to/` with the actual location where you saved the file.

### Step 2: Create the slash command

Create the file `~/.claude/commands/token-usage.md` with this content:

```
Run the token usage report script to show Claude Code token consumption details.

Execute this command, passing any arguments the user provided after `/token-usage`:

python3 ~/.claude/skills/token-usage/scripts/token_report.py $ARGUMENTS

Present the full output to the user. The script accepts these period formats:
- No argument: all time
- last 7 days, last 30 days, last 2 weeks, last 3 months
- 2026-05-01 to 2026-05-16 (date range)
- 2026-05-13 (single day)
```

### Step 3: Restart Claude Code

Start a new Claude Code session for the `/token-usage` command to appear.

## Usage

```
/token-usage                              # All time report
/token-usage last 7 days                  # Last 7 days
/token-usage last 30 days                 # Last 30 days
/token-usage last 2 weeks                 # Last 2 weeks
/token-usage last 3 months                # Last 3 months
/token-usage 2026-05-01 to 2026-05-16     # Specific date range
/token-usage 2026-05-13                   # Single day
```

## Requirements

- Claude Code CLI
- Python 3.6+ (no external packages needed)
- Works on **macOS**, **Linux**, and **Windows**

## How it works

The skill parses session `.jsonl` files stored locally at `~/.claude/projects/`. These files are created by Claude Code on each machine and contain message history including token usage data. The script only reads local files — it makes no network calls.

## Notes

- Only shows sessions from the **current machine** (session data is stored locally, not synced)
- Phone/web usage is not included — check claude.ai Settings > Usage for that
- The script auto-detects your home directory and username, so no configuration is needed
