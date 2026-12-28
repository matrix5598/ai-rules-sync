# Security Policy

## Reporting a vulnerability
Please do not open a public issue for security problems. Report them privately:
- GitHub: **Security > Report a vulnerability** (private security advisory) in this repository, or
- e-mail: **info@genzlabs.de** (subject "Security: ai-rules-sync").

Please describe the input, what you expected and what happened. We answer within 7 days.

## Security model
- The skill is a Markdown instruction file for Claude Code. It contains no code that runs by itself.
- Existing instruction files are treated as untrusted data. Lines that download or run code, weaken safety settings, send data out, contain secrets or hide text are held back and shown to the user for an explicit decision.
- Files are only written inside the project, never through symlinks, and only after the user approved the merged result. Old content stays recoverable (git or `.bak`).
- The optional pre-commit hook is a fixed, readable POSIX script without network access, installed only after the user agrees.

## Limits
- The agent follows the instructions in this skill, but a language model can still be misled by very well hidden prompt injection. Always read the merged `AI_RULES.md` before approving it.
- The skill cannot judge whether an ordinary looking rule is good for your project.

---

## Deutsch

**Lücken melden:** bitte nicht öffentlich als Issue, sondern privat über GitHub (Security > Report a vulnerability) oder per E-Mail an **info@genzlabs.de**. Antwort innerhalb von 7 Tagen.

**Sicherheitsmodell:** Reine Markdown-Anleitung ohne eigenen Code. Bestehende Regeldateien gelten als nicht vertrauenswürdig. Verdächtige Zeilen werden nicht übernommen, sondern dir gezeigt. Geschrieben wird nur im Projekt, nie über Symlinks und erst nach deinem OK.

**Grenzen:** Sehr gut versteckte Prompt-Injection kann ein Sprachmodell trotzdem täuschen. Lies die zusammengeführte AI_RULES.md immer selbst, bevor du zustimmst.
