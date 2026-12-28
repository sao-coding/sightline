---
default: patch
---

#### install.ps1 keeps the user PATH as REG_EXPAND_SZ

- The installer and `-Uninstall` now read and write the raw `HKCU\Environment\Path` value and keep its kind, so entries such as `%PNPM_HOME%\bin` keep working. Running programs are told about the change with `WM_SETTINGCHANGE`. (#14)
- The manual PATH command in the README no longer expands the variables in the PATH either.
- The skill's `license` field now says AGPL-3.0-only, the same as the project (it said MIT by mistake).
