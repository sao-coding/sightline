---
name: sightline
description: Windows-only CLI that observes and measures apps. Use it to take a screenshot of a Windows app window, a screen region or an open popup/menu, wait for the UI to settle, check whether the UI changed after an action, map screenshot pixels to screen coordinates, list windows (hwnd, pid, exe, title), record a GIF, or measure CPU and RAM of a process tree over time. The command is `sight`. It never clicks, types or moves the mouse; use a separate input tool to act, then sightline to look. Output is JSON plus an image file path, never base64.
license: AGPL-3.0-only
compatibility: Windows 10/11 only. Needs sight.exe on PATH, installed separately from this skill (see Setup). Cannot capture elevated or capture-protected windows.
---

# sightline

`sight` looks at Windows apps and measures them. It **never clicks, types or moves the mouse**: act with your own input tool, then look with `sight`. Every command prints one JSON line: `{"v":1,"ok":true,"data":{...},"warnings":[...]}` or `{"v":1,"ok":false,"error":{"code","message","hint"}}`. Check `ok`, read `warnings`; `--pretty` is for humans. Screenshots go to a file: open `data.path` with your image tool.

## Setup

This skill does not include `sight.exe`. Before the first use, run `sight --version`. If the command is not found, tell the user that sight.exe is missing and, with their OK, install it with one of:

- `irm https://raw.githubusercontent.com/sao-coding/sightline/main/install.ps1 | iex` (no admin; adds it to the user PATH)
- `scoop bucket add sightline https://github.com/sao-coding/sightline` then `scoop install sightline/sight`

A new terminal (or restarting the agent) may be needed before `sight` is on PATH; until then use the full path the installer printed. Then run `sight doctor`.

## Observe loop

1. `sight list --exe myapp` -> note `pid` / `hwnd`.
2. Act with your own tool (click/type).
3. `sight wait --hwnd H --change --settle 300` (UI ready?) or `sight shot --hwnd H --expect-change --settle 300`, then look at `data.path`.
4. Compare, then act again. No fixed sleeps; no need to move the window first.

Instant UI reactions finish before `sight` starts, so take a shot first and compare to it:

```
sight shot --hwnd H --out before.png
# act
sight wait --hwnd H --baseline before.png --settle 300
```

## Common flags

- `list [--pid N] [--exe TEXT] [--title TEXT] [--all] [--full-title] [--limit N]`: windows, topmost first (`hwnd`, `pid`, `exe`, `title`, `rect`, `minimized`). Hides invisible/untitled/tiny windows unless `--all`.
- `shot (--pid N | --hwnd N | --region x,y,w,h)`: exactly one target. `--region` is physical screen px and includes popups; `--pid` picks the largest visible window.
  - `--settle ms`: wait until the image stops changing (~300).
  - `--expect-change`: first frame is a baseline; wait for a change, then settle. Use right after an external click.
  - `--baseline image`: compare to an earlier shot instead (implies `--expect-change`).
  - `--crop x,y,w,h`: window-relative rect (`--hwnd`/`--pid` only).
  - `--max-edge N` (default 1024; `0` = no downscaling), `--scale F`, `--timeout ms` (5000), `--out path`.
  - Output: `path`, `image {w,h}`, `est_tokens`, `scale`, `formula*`, `settled`, `changed`, `change_ms`, `elapsed_ms`.
- `wait (--hwnd N | --pid N | --region x,y,w,h) [--change] [--settle ms] [--timeout ms] [--crop ...] [--baseline image]`: same waiting as `shot`, no image. Output: `changed`, `change_ms`, `settled`, `elapsed_ms`.
- `rec`, `stat`, `doctor`: see the references below.

## Saving tokens

Image tokens are about width*height/750 and depend only on pixel count. `shot` gives `est_tokens`.

- Use `--crop` to the area you care about.
- Use `--max-edge 0` or a larger value only when you need to read small text.
- Use `wait` (no image, 0 image tokens) to check that the UI is ready.
- File format and JPEG do not change token cost.

## Image pixels to coordinates

`px, py` are pixels in the saved image. `scale` is often not 1.0, so use the formula from the same `shot` result, and re-run `shot` after any move or resize. Pick the origin your input tool uses:

| Field | Origin | Use for |
|---|---|---|
| `formula` | screen (virtual desktop), physical px, can be negative | absolute screen coords |
| `formula_window` | top-left of the window's DWM frame | window-relative coords, `--crop` |
| `formula_client` | top-left of the client area | client coords (e.g. mouse messages) |

The window formulas exist for `--hwnd`/`--pid` only.

## Errors

Follow `error.hint`. Exit codes:

| Code | Exit | Meaning |
|---|---|---|
| `INVALID_ARGS` | 1 | fix the flags (one target; `--crop` inside the window) |
| `TARGET_NOT_FOUND` | 2 | pid/hwnd gone; `list` again |
| `WINDOW_MINIMIZED` | 3 | restore the window, retry |
| `WINDOW_PROTECTED` | 3 | window opted out of capture; do not retry, tell the user |
| `PERMISSION_DENIED` | 4 | target is likely elevated; need a higher-privilege shell |
| `TIMEOUT` | 5 | no change / never settled; `data.path`, if present, is usable |
| `INTERNAL` | 6 | run `sight doctor`, report the message |

## When to read more

- [references/commands.md](references/commands.md): every flag, fields and examples of `list`, `shot`, `wait`; getting the binary.
- [references/baseline.md](references/baseline.md): `--baseline` rules, sidecar files, `baseline_*` warnings, false `TIMEOUT`.
- [references/coordinates.md](references/coordinates.md): origins in detail, popups, DPI warnings.
- [references/rec.md](references/rec.md): GIF recording, sources, background job pattern, occlusion.
- [references/errors.md](references/errors.md): full error/hint table and pitfalls.
- [references/stat.md](references/stat.md): CPU/memory sampling and `doctor`.
