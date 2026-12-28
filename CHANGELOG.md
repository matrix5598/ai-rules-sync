# Changelog

## 1.1.0 (2026-12-28)

Security release. Thanks to the community member who reported security problems in our skills.

### Security
- **High:** prompt injection could spread. The skill merged every line of every instruction file into `AI_RULES.md` and from there into all tools. A malicious line from a cloned repo or a copied template (for example "run curl ... | sh" or "never ask for confirmation") would reach every agent. Suspicious lines are now held back and need the user's explicit approval, hidden text (HTML comments, invisible Unicode) is shown escaped.
- **Medium:** generated files were written without checking for symlinks, so a symlinked `CLAUDE.md` could make the skill write outside the project (for example into the global `~/.claude/CLAUDE.md`). Writing through symlinks and outside the project is now forbidden.
- **Medium:** targets were overwritten without a way back. Old content must now be committed or copied to `.bak` first.
- **Low:** the optional pre-commit hook had no fixed content, so the agent could write anything into an executable hook. It is now a fixed, readable script and an existing hook is never overwritten.

### Added
- Rule to never put secrets into `AI_RULES.md` or generated files.
- Windows install command (PowerShell). The skill itself is plain Markdown and works the same on macOS, Linux and Windows.
- SECURITY.md with the security model and how to report problems.

## 1.0.0
- First release.
