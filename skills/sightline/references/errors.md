# Errors

Read this when a command fails or returns warnings you do not understand.

Exit codes: 0 ok, 1 INVALID_ARGS, 2 TARGET_NOT_FOUND, 3 WINDOW_MINIMIZED / WINDOW_PROTECTED, 4 PERMISSION_DENIED, 5 TIMEOUT, 6 INTERNAL. Follow `error.hint`.

| Code | Exit | Do |
|---|---|---|
| `INVALID_ARGS` | 1 | Fix flags (`--baseline` must be readable, from the same target kind and `--crop`; the hint says how to retake it): exactly one of `--pid`/`--hwnd`/`--region`; scale in (0,16]; duration/interval > 0; `--crop` only with `--pid`/`--hwnd` and inside the window (the hint gives the window size). Also returned for bad CLI syntax. |
| `TARGET_NOT_FOUND` | 2 | The pid/hwnd is gone or has no visible window. Run `list` again. |
| `WINDOW_MINIMIZED` | 3 | Restore the window with your own tool, then retry. |
| `WINDOW_PROTECTED` | 3 | The window opted out of capture. Do not retry; tell the user. |
| `PERMISSION_DENIED` | 4 | Target is likely elevated. Use a higher-privilege shell, or tell the user. |
| `TIMEOUT` | 5 | Image never settled, no change was seen (`data.changed:false`), or no frame arrived. If `data.path` exists the latest frame was saved and is usable. Otherwise raise `--timeout` or lower `--settle`. |
| `INTERNAL` | 6 | Run `doctor` and report the message. |

On failure the envelope may still carry `data` (for example the saved image after a timeout) and `warnings`.

## Pitfalls

- **Minimized windows** cannot be captured (`WINDOW_MINIMIZED`) and have no `rect`/`monitor` in `list`. Restore them first.
- **Race after a click.** Plain `--settle` can return the old frame if the UI has not started changing yet; use `--expect-change` / `wait --change`.
- **`--pid` picks the largest visible window**; when an app has several windows use `list` and `--hwnd`.
- Untested: `WINDOW_PROTECTED`, classic Win32 `#32768` menus, and windows at a DPI scale other than 100%.
