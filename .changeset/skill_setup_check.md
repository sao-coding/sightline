---
default: patch
---

#### The skill says how to get sight.exe

- The skill channels (the `skills` CLI, the Claude Code plugin) install the skill only. `SKILL.md` now has a Setup step: run `sight --version`, and if `sight` is missing, ask the user and install it with the install script or Scoop. `references/commands.md` lists every install option, and the README says that the skill and `sight.exe` are installed separately.
