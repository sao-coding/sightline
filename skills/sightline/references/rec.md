# rec: record a GIF

Read this when you need an animated GIF or keyframe stills (README demos, test evidence).

`sight rec (--hwnd N | --pid N | --region x,y,w,h) [--crop x,y,w,h] [--source auto|screen|window] [--pad N] [--cursor] --duration ms [--fps N] [--max-edge N] [--until-settled ms] [--keyframes N] [--out path.gif]`

Records an animated GIF for README demos or test evidence. It **blocks** until `--duration` ms have passed (counted from the first captured frame, so wall time is about 0.7 s longer), or, with `--until-settled ms`, until the image has changed and then stayed unchanged for that long (never longer than `--duration`).

| Flag | Default | Meaning |
|---|---|---|
| `--duration ms` | required | recording length |
| `--source auto\|screen\|window` | auto | capture source, chosen once at the start (see below); `--hwnd`/`--pid` only (`--region` is always screen) |
| `--pad N` | 0 | screen source: also record N px around the window (clamped to the desktop), so a dropdown that sticks out is included. `--hwnd`/`--pid` only |
| `--cursor` | off | include the mouse cursor |
| `--fps N` | 10 | sampling rate, 1 to 30 |
| `--max-edge N` | 800 | downscale so the long edge is at most N px; `0` = full size |
| `--until-settled ms` | off | stop early once the image changed and then stayed unchanged this long. It arms at the first change, so a static window at the start does not end the recording; if nothing ever changes, the full `--duration` is recorded |
| `--keyframes N` | 0 | also save N PNG stills: first, last and the biggest changes in between |
| `--crop`, target flags | | same meaning as for `shot`; with the screen source `--crop` is relative to the frame and may reach into the `--pad` area |
| `--out path` | temp dir `sightline/` | GIF path (stills go next to it as `<name>-keyN.png`) |

**One source, chosen at the start, never switched.** Leave `--source auto` unless you know better.

- `screen` records the screen rect of the window (frame plus `--pad`): what the user sees, so menus, tooltips and popups are included, and so is anything covering the window.
- `window` records the window itself with window capture: unaffected by covering windows, but separate popup windows are not recorded.
- `auto` (default) checks at the start whether another visible, non-cloaked top-level window above the target in z-order overlaps its frame (plus `--pad`). The target's own popups and owned windows, same-process popup windows (menus, tooltips) and fully transparent layered windows do not count. Not covered: `screen`. Covered: `window`, with the warning `rec_window_source_no_popups`.

`source` and `source_reason` (`auto_not_occluded`, `auto_occluded`, `forced`) say what happened. If the window moves while the screen source records, the captured rect follows it every frame and the canvas keeps its start size; if it resizes, the canvas size is kept and the warning `rec_window_resized` is added once. The formulas are valid for the start position, and `moved:true` is added if the window moved. Windows covering or uncovering the target mid-recording never change the source: each change is in `occlusion_events:[{t_ms, occluded}]` and adds the warning `rec_occlusion_changed`.

Identical frames are merged by extending the previous frame's delay, so a mostly static window gives few frames. `data`: `path`, `frames`, `fps`, `duration_ms` (length of the GIF), `image`, `size_bytes`, `source`, `source_reason`, `stopped` (`duration` or `settled`), `elapsed_ms`, the same `maps_to`, `scale`, `formula`, `window`, `formula_window`, `formula_client` as `shot` (they map GIF pixels, and keyframe pixels, to coordinates as of the start of recording), `occlusion_events` (window targets), `moved` and `keyframes:[{t_ms,path,est_tokens}]` when applicable (`t_ms` counts from the start of the GIF). Warnings: `gif_large` (over about 10 MB), `rec_window_source_no_popups`, `rec_window_resized`, `rec_occlusion_changed`, `rec_pad_ignored`.

```json
{"v":1,"ok":true,"data":{"path":"...\\demo.gif","frames":2,"fps":10,"duration_ms":3000,"image":{"w":682,"h":492},"size_bytes":63545,"maps_to":{"space":"screen_physical","x":187,"y":130,"w":682,"h":492},"scale":1.0,"dpi_scale":1.0,"monitor_dpi_scale":1.0,"formula":"screen_x = 187 + px / 1.0; screen_y = 130 + py / 1.0","window":{"frame":{"x":207,"y":150,"w":642,"h":452},"client":{"x":208,"y":181,"w":640,"h":420},"client_offset":{"x":1,"y":31}},"formula_window":"win_x = -20 + px / 1.0; win_y = -20 + py / 1.0","formula_client":"client_x = -21 + px / 1.0; client_y = -51 + py / 1.0","source":"screen","source_reason":"auto_not_occluded","occlusion_events":[],"stopped":"duration","elapsed_ms":3378,"keyframes":[{"t_ms":1,"path":"...\\demo-key1.png","est_tokens":448},{"t_ms":800,"path":"...\\demo-key2.png","est_tokens":448}]},"warnings":[]}
```

Run it in the background while you act, because it blocks:

```powershell
$job = Start-Job { sight rec --hwnd 123456 --duration 10000 --until-settled 500 --keyframes 3 --out C:\tmp\demo.gif }
Start-Sleep -Milliseconds 700      # capture needs ~0.3 s per monitor session to start
# ... act with your own tool (click, type) ...
$rec = Receive-Job $job -Wait -AutoRemoveJob | ConvertFrom-Json   # data.path, data.keyframes[].path
```

Or `Start-Process sight -ArgumentList 'rec','--hwnd','123456','--duration','10000','--out','C:\tmp\demo.gif' -NoNewWindow -RedirectStandardOutput C:\tmp\rec.json`, then read `rec.json` once the process has exited. Use `--keyframes` to check the recording without decoding the GIF.

A covered window that opens a menu: real menus are topmost windows and are drawn above the covering window, but ordinary owned popup windows stay right above their owner, below the covering window. So a `screen` recording of a covered window shows the covering window and catches menus but may miss plain popups, and the `window` source never has popups. Uncover the window if you need its popups.


Image tokens: each `keyframes` entry also has `est_tokens` (ceil(w*h/750) of that PNG still); the GIF itself has none. Pass `--keyframes` and look at the stills instead of decoding the GIF.

`rec` blocks: start it in the background (see above) before you act and wait ~0.7 s (one capture session per monitor is started, in parallel).
