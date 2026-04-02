# 🛡️ Exec Guard — Semantic Command Safety

An OpenClaw Skill that classifies shell commands by intent before execution.

Inspired by Claude Code's bash command semantic classifier.

## The Problem

Agents need `exec` permission to be useful, but `full` access is scary. 
Current options: `full` (too loose) or `allowlist` (too rigid, breaks on new commands).

**Exec Guard adds semantic-level security** — it understands what commands *do*, not just what they look like.

## Classification Levels

| Level | Type | Action | Example |
|-------|------|--------|---------|
| 0 | READ | ✅ Auto-allow | `cat`, `ls`, `grep`, `git status` |
| 1 | WRITE (workspace) | ✅ Auto-allow | `echo > ./file`, `git commit`, `mkdir` |
| 2 | WRITE (system) | ⚠️ Confirm | `sudo apt install`, `crontab -e` |
| 3 | NETWORK | ⚠️ Confirm (POST/PUT/DELETE) | `curl -X POST`, `ssh`, `docker pull` |
| 4 | DESTRUCTIVE | 🚫 Always confirm | `rm -rf`, `dd`, `mkfs`, `DROP TABLE` |

## How It Works

The Agent runs every command through a decision tree before execution:

```
Command → Modifies anything?
  ├─ No → Level 0 (READ) ✅
  └─ Yes → What does it modify?
      ├─ Workspace/tmp files → Level 1 (WRITE) ✅
      ├─ System files/config → Level 2 (WRITE_SYSTEM) ⚠️
      ├─ Network request → Level 3 (NETWORK)
      │   ├─ GET + safe domain → ✅
      │   └─ Other → ⚠️
      └─ Irreversible deletion → Level 4 (DESTRUCTIVE) 🚫
```

## Features

- **Compound command handling**: `find . -exec rm {} \;` → classified by highest risk component (Level 4)
- **Preference learning**: User says "npm install is fine" → remembered across sessions
- **Safer alternatives**: Suggests `trash` instead of `rm`, `git stash` instead of `git reset --hard`
- **Unbreakable safety floor**: `rm -rf /`, fork bombs, disk formatting ALWAYS require confirmation

## Install

```bash
# ClawHub
clawhub install wavmson/exec-guard

# Or clone directly
git clone https://github.com/wavmson/openclaw-skill-exec-guard.git ~/.openclaw/skills/exec-guard
```

## Always Active

This Skill has `alwaysLoad: true` — it's always running in the background, like a seatbelt.

## License

MIT
