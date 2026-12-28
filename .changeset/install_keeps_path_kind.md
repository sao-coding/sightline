---
default: patch
---

#### install.ps1 keeps the user PATH as REG_EXPAND_SZ

- The installer and `-Uninstall` now read and write the raw `HKCU\Environment\Path` value and keep its kind, so entries such as `%PNPM_HOME%\bin` keep working. Running programs are told about the change with `WM_SETTINGCHANGE`. (#14)
- The README no longer suggests a PowerShell command for a manual PATH change; it points to the Windows environment variable settings instead.
- The skill's `license` field now says AGPL-3.0-only, the same as the project (it said MIT by mistake).
