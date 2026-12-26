<div align="center">

# AI Rules Sync

**One rules file for every AI coding tool. No more drifting CLAUDE.md, AGENTS.md and .cursor/rules.**

A free skill for Claude Code (also usable as instructions in Codex, Cursor and other agents).

[![Claude Code skill](https://img.shields.io/badge/Claude%20Code-skill-ff6b00)](#install)
[![License: MIT](https://img.shields.io/badge/license-MIT-black)](LICENSE)

</div>

Write your project rules once in `AI_RULES.md`. The skill generates `CLAUDE.md`, `AGENTS.md` (Codex), `GEMINI.md`, `.cursor/rules/project.mdc` and `.github/copilot-instructions.md`, and warns you when someone edited a generated file by hand.

## Install
```bash
mkdir -p ~/.claude/skills && git clone https://github.com/matrix5598/ai-rules-sync ~/.claude/skills/agents-sync
```
Or per project: clone it into `.claude/skills/agents-sync`. Then just say: "set up AGENTS.md" · "my rules are out of sync" · "sync my agent rules"

## How it works
1. **First run:** finds every existing instruction file, merges them into `AI_RULES.md` and asks you about every contradiction instead of picking silently.
2. **Every run:** regenerates only the targets your project uses, each with a "generated, edit AI_RULES.md" header.
3. **Drift check:** a hand-edited target is shown as a diff, and you decide whether to pull the change back.
4. **Optional:** a pre-commit hook that fails when the rules changed but the targets were not regenerated.

## More free skills
This skill is part of [claude-code-skills-free](https://github.com/matrix5598/claude-code-skills-free) (10 skills) · see also [Terminal Bridge](https://github.com/matrix5598/terminal-bridge): your Claude Code never waits on you again.

Pro skills and templates: [genzlabs.de/en/skills](https://genzlabs.de/en/skills/)

---
MIT · made by [Genzlabs](https://genzlabs.de/en/)
