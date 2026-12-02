---
name: hostsman-hosts-client
description: >-
  Develop, review, fix, test, document and release HostsMan, the VB.NET Windows HOSTS file manager. Use for HostsTools, mapping validation and search, file integrity, IPv4/IPv6, WinForms controls, themes, native interop and CI. También para revisar código, corregir errores, crear tests, mejorar la interfaz, el guardado y preparar entregas de HostsMan.
---
# HostsMan development workflow

Maintain a lightweight Windows HOSTS editor. Protect system configuration and user data before optimizing or changing presentation. Treat the current supplied checkout as authoritative; historical commits and these references explain intent, not necessarily current behavior.

## Required workflow
1. Inspect the actual worktree, project files, tests, current diff and applicable instructions. Read [repository-and-standards.md](references/repository-and-standards.md) and [lessons-and-regressions.md](references/lessons-and-regressions.md) before changes. Identify all affected callers, file-writing paths, UI states, native resources and tests. Do not overwrite local changes with a remote snapshot.
2. Select the relevant references below and read them in full. Follow explicit user scope; a review-only or static-only request does not authorize edits, restore, build or execution.
3. For bug fixes, isolate the reproduction and expected behavior; add targeted regression tests when authorized. Preserve existing behavior outside the task. Do not change tests merely to conceal a failure.
4. Review the diff, validate project registration and execute only permitted verification using the actual toolchain. Never operate on the real system HOSTS file during automated tests or verification. Report limitations and actual outcomes.
5. Follow the delivery reference; report in Spanish, keep repository artifacts and commit drafts in English. Synchronize technical skill copies if this skill is changed; never include private notes in shared files or staging.

## Reference map
| Task | Required reference |
| --- | --- |
| Project structure, VB.NET, dependencies | [repository-and-standards.md](references/repository-and-standards.md) |
| Parsing, identity, validation, search and sorting | [hosts-format-and-mappings.md](references/hosts-format-and-mappings.md) |
| Writes, encodings, atomic replacement and system safety | [file-integrity-and-security.md](references/file-integrity-and-security.md) |
| Forms, edit workflow, filtering and dirty state | [gui-and-editing-workflow.md](references/gui-and-editing-workflow.md) |
| Theme manager, custom controls, DWM and GDI | [theming-and-native-interop.md](references/theming-and-native-interop.md) |
| Tests and builds | [testing-and-verification.md](references/testing-and-verification.md) |
| Known regressions and audit leads | [lessons-and-regressions.md](references/lessons-and-regressions.md) |
| Any delivery, documentation, release or CI | [delivery-and-release.md](references/delivery-and-release.md) |

## Definition of done
- Preserve unrelated mappings, enabled/disabled states, IPv6, meaningful comments and pending edits within the operation's documented scope; explicitly identify any whole-file normalization or loss of non-mapping content.
- No unintended writes to system files, no unauthorized elevation or process execution, no regressions in light/dark mode or native control behavior.
- Review validation, exceptional paths, ownership and compatibility with net48. Maintain the actual project format and package configuration.
- Tests use isolated files and settings; native verification is identified separately from static review or alternative runtime checks.
- Deliver only requested changes, with correct paths and honest verification details; do not commit or push without authorization.
