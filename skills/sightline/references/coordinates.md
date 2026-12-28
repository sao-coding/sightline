# Coordinates, popups and DPI

Read this when you map image pixels to clicks, use a popup/menu, or get a DPI warning.

`px, py` are pixels in the saved image. `scale` is often not 1.0 (large windows are downscaled by `--max-edge`), so never assume it; always use the formula from the same `shot` result. Results are physical pixels, and screen coordinates can be negative on multi-monitor setups. Formulas are only valid for that image: re-run `shot` after any move or resize.

Every formula has the same shape: `screen_x = <x0> + px / <scale>; screen_y = <y0> + py / <scale>`, with `win_x` / `client_x` in the other two.

Three formulas, three origins. **Pick the one that matches the origin your input tool uses.**

| Field | Origin | Example |
|---|---|---|
| `formula` | the screen (virtual desktop) | `screen_x = 307 + px / 1.0; screen_y = 270 + py / 1.0` |
| `formula_window` | top-left of the window's DWM frame (the visible window, title bar included) | `win_x = 100 + px / 1.0; win_y = 120 + py / 1.0` |
| `formula_client` | top-left of the client area (below the title bar and borders) | `client_x = 99 + px / 1.0; client_y = 89 + py / 1.0` |

- Use `formula` for a tool that clicks at absolute screen coordinates.
- Use `formula_window` for a tool relative to the window, and for `--crop`, which uses the same origin.
- Use `formula_client` for a tool relative to the client area, for example a mouse message sent to the window.
- `data.window` has `frame {x,y,w,h}` (DWM extended frame bounds, screen px), `client {x,y,w,h}` (screen px) and `client_offset {x,y}` (client top-left minus frame top-left, so `client = frame + client_offset`). It and the two window formulas appear for `--hwnd`/`--pid` only, not `--region`.
- Example: with the output above, image point (50,40) is screen (357,310), window (150,160) and client (149,129).

## Related pitfalls

- **DPI-unaware windows.** Warning `window_dpi_unaware_or_virtualized`: `dpi_scale` differs from `monitor_dpi_scale`. Coordinates are still physical pixels, but check that your input tool also uses physical pixels.
- **Mixed DPI regions.** Warning `region_spans_mixed_dpi`: the `--region` crosses monitors with different DPI scales.
- **Popups and menus.** A window with a popup (menu, dropdown) makes `shot` fall back to screen capture (warning `popups_included_via_screen_capture`); `maps_to` is the union rect (with `--crop`, just the cropped rect) and all formulas already account for it. To capture a popup yourself, use `--region` (screen capture).
- **Stale formula.** Moving or resizing the window invalidates all three formulas; shoot again. `--crop` is window-relative, so it keeps selecting the same part of the window after a move.
- **Large images.** The long edge is capped at 1024 px by default; use `--max-edge 0` (no downscaling) or `--scale` when you need full resolution, and remember the formulas divide by the reported `scale`.

Do not add fixed sleeps after actions, and do not move the window to a fixed place before each shot: `--crop` and the window formulas work wherever the window is.
