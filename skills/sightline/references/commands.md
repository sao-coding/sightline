# Commands in full

Read this for every flag, the full `data` fields and example outputs of `list`, `shot` and `wait`, and for getting the binary.

## Get the binary

`sight.exe` is not part of the skill; install it separately (no admin needed for any of these):

- Install script: `irm https://raw.githubusercontent.com/sao-coding/sightline/main/install.ps1 | iex`. It installs to `%LOCALAPPDATA%\Programs\sight` and adds that folder to the user PATH. Pin a version with `$env:SIGHT_VERSION = "0.3.1"` first.
- Scoop: `scoop bucket add sightline https://github.com/sao-coding/sightline`, then `scoop install sightline/sight`.
- Cargo: `cargo install --git https://github.com/sao-coding/sightline --locked`.
- By hand: download `sight.exe` (or `sight-windows-x64.zip`, which also holds the READMEs, the reference docs and this skill) from the GitHub Releases page and put it on PATH.
- From source (Rust, Windows): `cargo build --release`; the binary is `target/release/sight.exe`.

Open a new terminal so PATH is reloaded, then check it works with `sight doctor`.

## `list`, `shot`, `wait`

### `list`: find windows

`sight list [--pid N] [--exe TEXT] [--title TEXT] [--all] [--full-title] [--limit N]`

- `--exe` and `--title` are case-insensitive substring filters.
- By default invisible, untitled, cloaked, desktop (`Progman`/`WorkerW`) and tiny (<10 px) windows are hidden; `--all` disables all filters. Results are z-ordered, topmost first.
- Titles are cut to 40 chars + `…` with `title_truncated:true`; `--full-title` disables this. `--title` matches the full title.
- `--limit N` (default 50, also with `--all`): when cut, `total`, `limit`, `truncated:true` and warning `list_truncated` appear. Narrow with `--exe`, `--title` or `--pid`.
- Minimized windows omit `rect` and `monitor`.
- `data`: `count` and `windows[]`, each with `hwnd`, `pid`, `exe`, `title`, `rect` (`x,y,w,h`, physical px), `monitor`, `dpi_scale`, `monitor_dpi_scale`, `minimized`.
- Use it first to get a `pid` or `hwnd`.

### `shot`: screenshot

`sight shot (--pid N | --hwnd N | --region x,y,w,h) [--expect-change] [--settle ms] [--min-change-px N] [--crop x,y,w,h] [--baseline image] [--scale F] [--max-edge N] [--timeout ms] [--out path]`

Exactly one target:

| Flag | Meaning |
|---|---|
| `--pid N` | largest visible window of that process |
| `--hwnd N` | that window (decimal, as printed by `list`) |
| `--region x,y,w,h` | screen rectangle in physical pixels; plain screen capture, so popups and menus are included |

Options:

| Flag | Default | Meaning |
|---|---|---|
| `--settle ms` | off | wait until the image has not changed for this many ms (bounded by `--timeout`). Use ~300 after an action so animations finish |
| `--expect-change` | off | take the first frame as a baseline and wait until pixels differ from it, **then** apply `--settle`. Use right after an external click or keypress: plain `--settle` can return the old frame because the UI has not started changing yet. Both phases share `--timeout` |
| `--min-change-px N` | 16 with `--expect-change`, else 1 (exact) | how many pixels must differ to count as a change; ignores a blinking caret. With N > 1 a smaller difference can be missing from the saved image |
| `--baseline image` | none | compare against this earlier shot (its `data.path`) instead of the first frame, so a change that finished before `sight` started still counts. Implies `--expect-change`. See [baseline.md](baseline.md) |
| `--crop x,y,w,h` | none | keep only this rect, relative to the window's DWM frame top-left, in physical px. `--hwnd`/`--pid` only (`INVALID_ARGS` with `--region`, or when it falls outside the window; the hint gives the window size). Applied before `--scale`/`--max-edge`, so `--crop ... --max-edge 0` gives exactly w×h pixels. Works wherever the window is |
| `--timeout ms` | 5000 | overall timeout, shared by the change and settle phases |
| `--scale F` | 1 | resize factor, must be in (0,16]; nearest neighbour when > 1; a scale > 1 writes PNG |
| `--max-edge N` | 1024 | downscale so the long edge is at most N px; **`0` disables downscaling** (1:1 pixels) |
| `--out path` | temp dir `sightline/` | output path; `.png` / `.jpg` picks the format |

`data`: `path`, `image` (`w`,`h`), `est_tokens` (ceil(w*h/750) of the saved image), `maps_to` (`space`, `x`,`y`,`w`,`h`: the screen rect covered, crop included), `scale`, `dpi_scale`, `monitor_dpi_scale`, `formula`, then for windows `window`, `formula_window`, `formula_client`, and `settled`, `changed`, `change_ms`, `elapsed_ms`, and `popups[]` when popups were detected.

```json
{"v":1,"ok":true,"data":{"path":"...\\shot-20261124-142440-362.png","image":{"w":300,"h":200},"est_tokens":80,"maps_to":{"space":"screen_physical","x":307,"y":270,"w":300,"h":200},"scale":1.0,"dpi_scale":1.0,"monitor_dpi_scale":1.0,"formula":"screen_x = 307 + px / 1.0; screen_y = 270 + py / 1.0","window":{"frame":{"x":207,"y":150,"w":642,"h":452},"client":{"x":208,"y":181,"w":640,"h":420},"client_offset":{"x":1,"y":31}},"formula_window":"win_x = 100 + px / 1.0; win_y = 120 + py / 1.0","formula_client":"client_x = 99 + px / 1.0; client_y = 89 + py / 1.0","settled":true,"changed":true,"change_ms":307,"elapsed_ms":562,"popups":[]},"warnings":[]}
```

`changed` / `change_ms` are always present: whether a frame differing from the first one was seen, and ms from command start to it (`null` when none). `settled:false` means the wait did not finish before the timeout; with `--expect-change` and no change the command fails with `TIMEOUT` (exit 5), still saves the latest frame, and `data.changed` is `false`.

### `wait`: UI ready, no image

`sight wait (--hwnd N | --pid N | --region x,y,w,h) [--change] [--settle ms] [--timeout ms] [--min-change-px N] [--crop x,y,w,h] [--baseline image]`

Same logic and flags as `shot` (`--change` is `--expect-change`), but nothing is saved. Use it when you need the UI ready before your next click, not a picture. Output: `changed`, `change_ms`, `settled`, `elapsed_ms`.

```json
{"v":1,"ok":true,"data":{"changed":true,"change_ms":326,"settled":true,"elapsed_ms":492},"warnings":[]}
{"v":1,"ok":false,"error":{"code":"TIMEOUT","message":"no change detected within --timeout 1000ms (no image saved)","hint":"..."},"data":{"changed":false,"change_ms":null,"settled":false,"elapsed_ms":1020}}
```

Use `--crop` on `wait` to watch only the part of the window that should change.

**Limit of `--expect-change` / `--change`.** The baseline is the first captured frame, which arrives about 0.3 s after `sight` starts. A change that finished before then is not seen, so `TIMEOUT` with `changed:false` can mean "already updated": take a plain `shot` and look, or use `--baseline`.


All commands accept `--pretty`. Check `ok` and read `warnings` every time; add `--pretty` only for human reading.
