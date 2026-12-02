# HostsMan

## Mandatory project skill

Use `hostsman-hosts-client` for development, reviews, fixes, refactoring, tests, documentation and releases of HostsMan. Read its SKILL.md and all applicable references before work. Apply its Definition of Done.

### Agent-specific skill resolution

- Codex: `.agents/skills/hostsman-hosts-client/SKILL.md`.
- Claude Code: `.claude/skills/hostsman-hosts-client/SKILL.md`.
- Other agents: use native discovery or the `.agents/skills/` copy.

Use only one technical copy of the same skill. If the preferred copy is unavailable, use the counterpart if accessible. Resolve references relative to the selected skill directory. If no copy is accessible, report this limitation; never claim compliance with an unread skill. When editing technical skill files, synchronize both copies byte for byte; exclude local NOTES.md from synchronization. Never stage, publish or copy private notes into shared technical documents.

## Repository requirements

- Explicit user instructions take precedence over skill defaults; repository-specific conventions take precedence over generic coding guidance.
- Work on the actual supplied source, preserve existing uncommitted changes, and keep net48 compatibility and the current project/package configuration.
- Never use the real Windows HOSTS file, live settings or external process launches in automated tests. Use isolated temporary files. Do not change ACLs, elevate or alter network configuration as a verification shortcut.
- Preserve full mapping data, file integrity, pending changes and light/dark UI behavior. Do not claim lossless round-trips from the current normalized writer. Avoid unrelated refactoring.
- Respect static-only requests. Report actual static checks, compilation, test execution and limitations separately. Never treat zero executed, skipped or inconclusive tests as passing.
- Never commit, push or release without explicit authorization. Deliver only requested changes and provide English commit drafts when applicable.
