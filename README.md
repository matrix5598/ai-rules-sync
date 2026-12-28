<div align="center">

# AI Rules Sync

**One rules file for every AI coding tool. No more drifting CLAUDE.md, AGENTS.md and .cursor/rules.**

A free skill for Claude Code (also usable as instructions in Codex, Cursor and other agents).

[![Claude Code skill](https://img.shields.io/badge/Claude%20Code-skill-ff6b00)](#install)
[![License: MIT](https://img.shields.io/badge/license-MIT-black)](LICENSE)

</div>

Write your project rules once in `AI_RULES.md`. The skill generates `CLAUDE.md`, `AGENTS.md` (Codex), `GEMINI.md`, `.cursor/rules/project.mdc` and `.github/copilot-instructions.md`, and warns you when someone edited a generated file by hand.

## Install
macOS / Linux:
```bash
mkdir -p ~/.claude/skills && git clone https://github.com/matrix5598/ai-rules-sync ~/.claude/skills/agents-sync
```
Windows (PowerShell):
```powershell
git clone https://github.com/matrix5598/ai-rules-sync "$env:USERPROFILE\.claude\skills\agents-sync"
```
Or per project: clone it into `.claude/skills/agents-sync`. Then just say: "set up AGENTS.md" · "my rules are out of sync" · "sync my agent rules"

## How it works
1. **First run:** finds every existing instruction file, merges them into `AI_RULES.md` and asks you about every contradiction instead of picking silently.
2. **Every run:** regenerates only the targets your project uses, each with a "generated, edit AI_RULES.md" header.
3. **Drift check:** a hand-edited target is shown as a diff, and you decide whether to pull the change back.
4. **Optional:** a small, readable pre-commit hook that fails when the rules changed but the targets were not regenerated (works with Git for Windows too).

## Security (new in 1.1.0)
Instruction files are read by every agent as trusted instructions. If one tool's file contains a malicious line (prompt injection from a cloned repo, a pull request or a copied template), syncing would spread it to all tools. The skill now treats existing files as untrusted data, holds back lines that download or run code, weaken safety, send data out, contain secrets or hide text (HTML comments, invisible Unicode), and asks you about each one. It never writes through symlinks or outside the project and keeps the old content recoverable. Details: [SECURITY.md](SECURITY.md), [CHANGELOG.md](CHANGELOG.md).

## Deutsch
Eine Regeldatei für alle KI-Coding-Tools: Du pflegst `AI_RULES.md`, der Skill erzeugt daraus `CLAUDE.md`, `AGENTS.md`, `GEMINI.md`, Cursor- und Copilot-Regeln. Neu in 1.1.0: Verdächtige Zeilen (Code herunterladen und ausführen, Sicherheitsabfragen abschalten, Daten verschicken, versteckter Text) werden nicht mehr einfach übernommen, sondern dir zur Entscheidung gezeigt. Läuft unter macOS, Linux und Windows.

## More free skills
This skill is part of [claude-code-skills-free](https://github.com/matrix5598/claude-code-skills-free) (10 skills) · see also [Terminal Bridge](https://github.com/matrix5598/terminal-bridge): your Claude Code never waits on you again.

Pro skills and templates: [genzlabs.de/en/skills](https://genzlabs.de/en/skills/)

---
MIT · made by [Genzlabs](https://genzlabs.de/en/)
